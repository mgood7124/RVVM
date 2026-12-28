# RVJIT code-generation extensions

## Scope and compatibility

RVJIT remains a runtime tracing JIT. Guest instructions are still observed through
the existing interpreter/JIT integration, blocks are still compiled on demand, and
the existing block cache, dispatch, invalidation, and backend selection remain in
place. This work extends the existing emitters; it does not introduce an offline
compiler, whole-program translation, a persistent IR, or a replacement compilation
lifecycle.

The interpreter remains the architectural fallback. Until a particular generated
slow path is implemented and validated, its existing fallback must remain intact.

## Existing memory fast path

For ordinary guest RAM accesses with `native_ptrs == false`, `rvjit_emit.c`
already emits native code which:

1. Computes the effective guest virtual address.
2. Indexes the hart's software TLB using the VPN.
3. Checks the relevant read or write VPN tag.
4. Computes the host address from the cached TLB pointer and guest virtual address.
5. Emits the host load or store directly.

A failed tag check exits the generated block. The interpreter then completes the
MMU operation, including page-table walking, permission checking, A/D-bit updates,
MMIO handling, and architectural exception delivery. This fallback is important
for correctness and is not removed by this extension.

## Implemented extension: in-page unaligned accesses

The TLB emitter previously rejected every misaligned multi-byte access. This meant
even an unaligned access wholly contained in a translated RAM page exited the JIT
block and went through the interpreter's MMU path.

On x86 and AArch64 hosts, ordinary scalar loads and stores support unaligned
addresses. The generated TLB check now rejects only accesses that cross a guest
4 KiB page boundary:

- The VPN tag must still match the TLB entry.
- For widths greater than one byte, generated code checks whether
  `page_offset + access_width > 4096`.
- If the access remains within the page, the generated host load/store executes
  directly, even when the address is not naturally aligned.
- If it crosses a page boundary, the existing block-exit fallback is retained.
- Other host backends retain the previous natural-alignment check.

This does not weaken page permission checks: the TLB entry still has to match the
access-specific read or write VPN tag. It also does not attempt to combine two
independently translated pages into one host access.

## MMU state and generated-code coherence

The hart remains the owner of architectural MMU state. The existing TLB remains
the fast-path translation cache consumed by generated code. MMU changes and TLB
invalidation continue to use the existing RVVM mechanisms.

Any future generated page-walk or slow-path implementation must account for at
least:

- Bare mode and supported Sv32/Sv39/Sv48/Sv57 modes.
- Canonical virtual-address checks and superpage alignment.
- Effective privilege, MPRV/MPP, SUM, and MXR.
- Read, write, and execute permissions.
- Atomic accessed/dirty PTE updates and retry on failed compare/exchange.
- Physical RAM bounds and MMIO region dispatch.
- Page-crossing accesses and precise guest fault causes/tval.
- SFENCE.VMA, SATP changes, privilege/status changes, and mapping invalidation.
- JIT code invalidation when stores modify executable guest memory.

Do not cache host pointers in generated code beyond the lifetime and invalidation
guarantees of the backing mapping. Do not expose a raw guest PTE as a host pointer.

## Remaining work

The extension above is deliberately incremental. It does **not** yet generate
native page-table walks, page-fault delivery, MMIO device callbacks, cross-page
emulation, or atomic/RMW slow paths. Those still use the existing interpreter/MMU
fallback when the TLB fast path cannot complete an operation.

The next stages should add generated slow paths behind the existing memory-emitter
interface, keeping the current interpreter path as a correctness fallback:

1. Generate a TLB-miss/page-walk path for the active translation mode, including
   permission checks and A/D-bit updates.
2. Generate architectural page-fault and access-fault state updates and transfer
   to the existing guest trap/dispatch boundary.
3. Generate cross-page access handling with independent translation of each page.
4. Add specialized MMIO paths while retaining host device callbacks where the
   device implementation necessarily lives in host code.
5. Add LR/SC and AMO generation with the required reservation, atomicity, and
   memory-ordering semantics.
6. Add tests comparing JIT and interpreter outcomes for each path and host backend.

These stages should be implemented in the existing tracing/code-generation
pipeline. They must not require whole-program knowledge or change how guest code
is discovered, compiled, invalidated, or executed.
