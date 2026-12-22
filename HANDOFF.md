# HANDOFF — xhci-nostd correctness audit

**Branch:** `fix/correctness-audit` (2 commits: `71e3114` fix + this HANDOFF)
**Base:** `main` @ `c574aab` (mirror tip)
**Scope:** survey + correctness audit of the `no_std` bare-metal xHCI host
controller driver (USB 3.0, HID boot-protocol keyboard), 5 files fixed,
+18 regression tests. No hardware available; everything verified against
the xHCI spec transcriptions (`xhci-ds.md`, `xhci-prog.md`) and the Linux
`xhci` driver sources (`drivers/usb/host/xhci*.c/h`).

## What was audited

Every MMIO register write path, TRB/ring construction, context-entry field
packing, and the enumeration sequence (reset port → enable slot → address
device → SET_CONFIGURATION → configure endpoints → poll keyboard), checked
field-by-field against xHCI 1.2 spec tables and the Linux driver's
equivalents.

## Defects fixed (commit 71e3114)

### 1. PORTSC read-modify-write could disable the port (critical)
`reset_port` wrote `(portsc & !CHANGE_BITS) | PR` and later
`(portsc & !CHANGE_BITS) | PRC`, replaying whatever else was set in the
read-back — including `PED`. Per spec Table 5-27 `PED` is **RW1C: writing 1
disables the port**; `PR`/`WPR` are RW1S. A port that came out of reset with
PED set would be silently disabled by the PRC acknowledge.
**Fix:** `xhci_portsc_neutral()` + `PORTSC_UNSAFE_MASK` /
`PORTSC_RSVDZ_MASK` in `registers.rs`; both writes are now
`neutral | PR` / `neutral | PRC`. Matches the Linux "preserve-mask" pattern.

### 2. ERDP EHB mishandled during event-ring drains
Every dequeue wrote `dequeue_phys() | (1<<3)`, clearing `EHB` (RW1C) after
*each* event. The xHC sets EHB=1 when it sets IP and shall not set IP again
while EHB=1, so mid-drain writes must keep bit 3 = 0; only the final write
after the ring is empty clears it. Clearing it early can cause interrupt
storms / silenced interrupter. Also: spec 4.9.4 says a software ERDP write
shall always advance the pointer (no-op writes skipped), and `DESI` (2:0)
must be preserved — the old code clobbered DESI on every write.
**Fix:** `XhciController::update_erdp(clear_ehb)` in `driver.rs`; all three
drain loops call it with `false`, `poll_keyboard` clears EHB with `true`
after the ring empties, and `poll_keyboard` now acknowledges `IMAN.IP`
*before* draining (Linux order) so mid-drain events re-arm the interrupter.

### 3. EP Interval off-by-one (wrong polling rate)
The crate wrote raw `bInterval` into the endpoint-context Interval field,
but that field encodes `2^Interval * 125 µs` (spec 6.4.2) while `bInterval`
means different things per speed/transfer type. Result: HS interrupt
endpoints polled at 2× the requested period, FS isoc endpoints wildly
off. **Fix:** `EndpointDescriptor::xhci_interval(speed)` in `device.rs`
implementing the spec table: HS/SS int+isoc → `clamp(bInterval,1,16)-1`;
FS isoc → `bInterval+2` (cap 18); FS/LS int → `floor(log2(bInterval))+3`
(clamp 3–10); bulk/control → 0; unknown speed → 0. Wired into
`set_configuration`.

### 4. Max Packet Size field corruption
`set_max_packet_size` wrote all 16 bits of `wMaxPacketSize`; spec 6.4.2
takes only bits 10:0. Bits 12:11 (HS isoc high-bandwidth transaction
count) belong in Max Burst Size and would corrupt the MPS the controller
reads back. **Fix:** mask `& 0x7FF` in `context.rs`.

### 5. Ring segments could span a 64 KiB boundary
Command/event/transfer ring segments (4 KiB DMA structures) were allocated
with 64-byte alignment; spec section 6 intro: "no structure <= 64 KB may
span a 64 KB boundary". Strict controllers fault or corrupt on straddling
segments. **Fix:** `RING_SEGMENT_ALIGN = RING_SEGMENT_SIZE` (4096, power of
two dividing 64 KiB) for all three ring allocations. ERST stays 64-aligned
(its boundary requirement is "none").

## Verified correct (suspicions retracted after spec check)

- Doorbell value `((ep+1)&0xff)|(stream<<16)` with 0-based ep index — correct (Linux `DB_VALUE`).
- ERST entry layout: DW0/1 base (64-B aligned), DW2 size **in TRBs** 15:0
  (16–4096), DW3 RsvdZ — correct.
- Event-ring init order ERSTSZ → ERDP → ERSTBA — correct (spec 4.9.4).
- Context Entries = highest DCI in use — correct.
- Add-flags bit0 = slot, bit(n) = DCI n — correct.
- `dci() = ep_num*2 + dir`, EP0 ring DCS=1 fresh — correct.
- TRB Transfer Length for Normal/Data TRBs is DW2 bits 16:0 (max 64 KiB):
  the crate's `& 0x1FFFF` mask is **correct** (an earlier suspicion of
  truncation was retracted — the 24-bit field is the Transfer *Event*
  residual, and the read-side mask is right).
- Status-stage direction logic, completion-code constants — correct.

## Observations NOT fixed (deliberate scope limits)

1. **Configure-Endpoint sent after USB SET_CONFIGURATION.** Functional on
   real controllers (the command just needs the slot addressed), but
   non-standard ordering; Linux configures endpoints before the device
   driver binds. Low risk, larger refactor.
2. **FS EP0 MPS mismatch is only logged.** If the device reports a
   non-standard EP0 max packet size the crate logs and proceeds; Linux
   issues Configure Endpoint with EP0_FLAG + MAX_PACKET. Crate has its own
   TODO here.
3. **No TRB chaining for >64 KiB transfers** — transfers larger than 64 KiB
   would need a Link TRB chain; current keyboard use (8-byte reports) never
   hits it.
4. **Scratchpad buffer restore assumes 4 KiB pages** without checking the
   SCRATCHBUFF_BUFS bit / PAGESIZE cap.
5. **No ISR exists** despite INTE/IE being enabled during enumeration —
   everything is polled. Fine for the intended bare-metal keyboard use, but
   an interrupt-driven path would want one.

## Verification status

- `cargo build` (host) — **green**.
- `cargo build --target thumbv7em-none-eabihf` — **green**.
- `cargo test` — **18 unit tests + 1 doc-test pass** (new; crate had none).
  Tests cover `xhci_portsc_neutral`, `xhci_interval` conversion table,
  `set_max_packet_size` masking, TRB field extraction/builders, and the
  64 KiB-boundary alignment property.
- `cargo clippy` — **8 warnings, all pre-existing** (empty line after doc
  comment ×4, `new_without_default` KeyboardState, `contains()` vs
  `iter().any()`, missing `# Safety`, indexing loops ×2). No new warnings.
- `cargo fmt --check` — **fails at baseline** (~75 diff hunks across all
  files; the crate was never rustfmt'd). This PR adds **zero** new fmt
  violations and incidentally fixes 4 pre-existing ones (71 remain).
  Whole-tree reformat deliberately avoided to keep the diff reviewable.

## Suggested next steps

1. Hardware bring-up pass on a real xHCI controller (QEMU `-device
   nec-usb-xhci` + `usb-kbd` is a cheap first stop; the EHB/PORTSC fixes
   are exactly the kind QEMU tolerates but some real controllers do not).
2. Decide on the Configure-Endpoint ordering (observation 1) — needs an
   enumeration-flow refactor.
3. If interrupt-driven operation is wanted, add an ISR that acks IMAN and
   drains the event ring (observation 5).
4. Optionally run `cargo fmt` as a separate, mechanical commit if Matt
   wants the tree rustfmt-clean.