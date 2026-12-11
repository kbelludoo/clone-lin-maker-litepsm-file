# clone-lin-maker-litepsm-file

Experimental **LIN** clone of Sky `DssLitePsm.file` governance math
(`tin`/`tout` WAD range + `HALTED` + `buf` uncapped; uint64-scale WAD'=1e9).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [sky-ecosystem/dss-lite-psm](https://github.com/sky-ecosystem/dss-lite-psm) `dbf0022225f645f5697e5517d0cf00810471bccf`
  - `src/DssLitePsm.sol` sha256 `502eed38778ac29758959cadbb3d2f36aa3af21144e7374483795581a6279ce8` blob `8e18705eed287cfdf7f6b6e0a74b398b792cc243`
  - License AGPL-3.0-or-later. This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_maker_litepsm_file.lin`](src/lin_maker_litepsm_file.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/maker_litepsm_file_c11.c`](test/oracles/maker_litepsm_file_c11.c)
- **Transpilable kernel:** [`test/oracles/maker_litepsm_file_kernel.c`](test/oracles/maker_litepsm_file_kernel.c)
- **Proofs (lin-open only):** `examples/maker_litepsm_file/` and `make maker-litepsm-file-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256. Not a production LitePSM replacement.

Named goldens (uint64-scale):

| id | inputs | result |
|---|---|---|
| tin 0.1% | auth=1 what=tin data=1e6 | **1000000** |
| tin 0% | data=0 | **0** (ok=1) |
| tin 100% | data=WAD' | **1000000000** |
| tin over | data=WAD'+1 | **ok=0** |
| tin HALTED | data=-1 | **-1** |
| tout HALTED | what=tout data=-1 | **-1** |
| buf | what=buf data=50e9 | **50000000000** |
| buf HALTED | data=-1 | **ok=0** |
| no auth | auth=0 | **ok=0** |
| unknown what | what=99 | **ok=0** |

`auth` / `what` (1=tin, 2=tout, 3=buf) / `data` are arguments
(Solidity uses `wards[msg.sender]`, `bytes32 what`, `type(uint256).max` HALTED, and `emit File`).
`7e18+3e18` fail-closes while naive i64 wraps. Distinct from LitePSM sellGem/buyGem and rush/gush/cut.

## Reproduce proofs (in lin-open)

```
make maker-litepsm-file-proof
```

## Not claimed

Uint256 / mainnet WAD=1e18 / actual `wards`, `emit File`, or `type(uint256).max`.
LIN replacing Maker, Sky, or the EVM. TVL or dollar savings. zk soundness.
sellGem/buyGem quotes or fill/trim/chug bookkeeping.
