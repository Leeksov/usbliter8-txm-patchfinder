# usbliter8-txm-patchfinder

TXM (Trust eXecution Monitor) patchfinder for iOS 27 A13+ devices.

TXM is a separate firmware component introduced in iOS 27 for A13+ and iOS 26 for A15+. It handles code signing, trustcache validation, entitlement enforcement, and page-level security policy. This patchfinder automatically locates and patches all security-critical targets with zero hardcoded offsets.

## Usage

```
$ python3 txm_patchfinder.py txm.raw patched.raw

=== TXM Patchfinder: TrustedExecutionMonitor_Guarded-215 ===

[1] device_type → 0
    STRB WZR → device_type=0 (txm_cs_disable)
[2] Policy flags → all enabled
    6 policy flag stores patched
[3] Function stubs:
    cdhash_loader: MOV X0, #0; RET
    get_task_allow: MOV X0, #0; RET
    dynamic_codesign: MOV X0, #0; RET
    pmap_trust: MOV X0, #0; RET

  15 total patches
```

## Patches

### Security policy configuration (from IDA RE + Duy Tran's research)

| # | Target | What it does |
|---|--------|-------------|
| 1 | `device_type → 0` | Sets device type to 0, triggers `txm_cs_disable` path |
| 2-7 | Policy flag stores | NOPs zero-stores to policy struct fields: `skipTrustEvaluation_allowAnySignature`, `allowUnrestrictedLocalSigning`, `relaxProfileTrust`, `allowModifiedCodeAndUnrestrictDebug` |

### Function stubs

| # | Target | What it does |
|---|--------|-------------|
| 8-9 | `cdhash_loader` | Bypass `com.apple.private.amfi.can-load-cdhash` entitlement check |
| 10-11 | `get_task_allow` | Force get-task-allow entitlement grant |
| 12-13 | `dynamic_codesign` | Bypass dynamic codesigning restriction |
| 14-15 | `pmap_trust_cache` | Bypass `com.apple.private.pmap.load-trust-cache` entitlement |

## TXM presence across iOS versions

```
Chip     iOS 17-18   iOS 26.5   iOS 27.0 beta
───────  ─────────   ────────   ─────────────
A12X     no TXM      no TXM     no TXM
A13      no TXM      no TXM     TXM + SPTM ✅
A14      no TXM      no TXM     TXM + SPTM ✅
A15      TXM+SPTM    TXM+SPTM  TXM + SPTM ✅
A16      TXM+SPTM    TXM+SPTM  TXM + SPTM ✅
A17 Pro  TXM+SPTM    TXM+SPTM  TXM + SPTM ✅
M1       no TXM      no TXM     TXM + SPTM ✅
```

TXM and SPTM always come together — SPTM handles page table management (replaces PPL pmap), TXM handles code signing (replaces PPL codesigning).

## Tested devices

| Chip | Device | iOS | Patches | Size |
|------|--------|-----|---------|------|
| A13 | iPhone 11 | 27.0 | 15 | 528 KB |
| A13 | iPhone 11 Pro | 27.0 | 15 | 528 KB |
| A13 | iPhone SE 2 | 27.0 | 15 | 528 KB |
| A13 | iPad 9th gen | 27.0 | 15 | 528 KB |
| A14 | iPhone 12 mini | 27.0 | 15 | 528 KB |
| A14 | iPhone 12 Pro Max | 27.0 | 15 | 528 KB |
| A14 | iPad Air 4 | 27.0 | 15 | 528 KB |
| A15 | iPhone 13 Pro | 26.5 | 15 | 432 KB |
| A15 | iPhone 13 Pro | 27.0 | 15 | 528 KB |
| A15 | iPhone SE 3 | 27.0 | 15 | 528 KB |
| A16 | iPhone 14 Pro | 26.5 | 15 | 432 KB |
| A16 | iPhone 14 Pro | 27.0 | 15 | 528 KB |
| A16 | iPhone 14 | 27.0 | 15 | 528 KB |
| A17 Pro | iPhone 15 Pro | 26.5 | 15 | 432 KB |
| A17 Pro | iPhone 15 Pro | 27.0 | 15 | 528 KB |

15/15 devices, 100% success rate.

## How it works

1. Finds TXM init function via `"resolved system platform identity"` string xref
2. Traces `device_type` global store — patches to always write 0 (enables `txm_cs_disable`)
3. Finds policy init via `"platform code only policy"` string xref
4. Scans for `STRH WZR` / `STRB WZR` stores to policy struct — NOPs them (leaves flags enabled)
5. Finds security functions via entitlement string xrefs — stubs with `MOV X0, #0; RET`

No capstone dependency, no hardcoded offsets. Pure ARM64 instruction pattern matching.

## Files

- `txm_patchfinder.py` — automatic patchfinder (recommended)
- `txm_patcher.py` — alternative patcher using string-anchored function stubs

## Requirements

```
pip install pyimg4  # for extracting TXM from IM4P
```

No other dependencies.

## Extracting TXM from IPSW

```bash
# Using ipsw tool (blacktop)
ipsw extract --remote --pattern "txm\." -o output/ <IPSW_URL>

# Or from local IPSW
unzip -j firmware.ipsw "Firmware/txm.iphoneos.release.im4p" -d output/

# Decompress IM4P to raw Mach-O
python3 -c "
import pyimg4
im4p = pyimg4.IM4P(open('txm.iphoneos.release.im4p','rb').read())
im4p.payload.decompress()
open('txm.raw','wb').write(im4p.payload.output().data)
"
```

## Credits

- [Duy Tran](https://github.com/duytranx) — TXM policy field research and patch offsets (device_type, skipTrustEvaluation, allowAnySignature, relaxProfileTrust, allowModifiedCodeAndUnrestrictDebug)
- [vphone-cli](https://github.com/MatthewPierson/vphone-cli) — TXMPatcher architecture reference (trustcache bypass, selector bypass, get-task-allow)
- [usbliter8](https://github.com/prdgmshift/usbliter8) by Paradigm Shift — A12/A13 BootROM exploit that makes this research possible

## Related

- [usbliter8](https://github.com/prdgmshift/usbliter8) — A12/A13 SecureROM exploit
- [usbliter8-kernel-patchfinder](https://github.com/Leeksov/usbliter8-kernel-patchfinder) — Kernelcache patchfinder (20 targets)
- [usbliter8-iboot-patchfinder](https://github.com/Leeksov/usbliter8-iboot-patchfinder) — iBoot patchfinder (image4 + CTRR)
- [usbliter8-sptm-patchfinder](https://github.com/Leeksov/usbliter8-sptm-patchfinder) — SPTM patchfinder (CTRR lockdown bypass)

For research purposes only.

## License

MIT
