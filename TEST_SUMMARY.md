# Test Summary - Litecoin Core v24.0.1-rc1 (Windows x64, regtest)

Status: NOT_SUBMITTED. Date: 2026-12-11. Comparison release: v0.21.5.8. Platform: Windows 11 Home 10.0.26200, x64. Local regtest only.

## Product test runs (each run counted once)

| Class | Runs |
|---|---|
| Authoritative pass | 27 |
| Authoritative product failure | 4 (one behavior: F-0001) |
| Superseded (test-harness error, preserved) | 9 |
| Blocked (resource gate, no node started) | 1 |
| Infrastructure validation | 1 |
| Total with verified SHA256 manifests | 42 |
| Legacy runs without a manifest (preserved) | 8 |

Manifest verification shows that the recorded files are unchanged. It does not mean that every run passed.

## Results by test case

| Test case | Category | Result | Measured in the authoritative runs |
|---|---|---|---|
| TC-INST-001 install, start, stop, restart | Installation | PASS | rc1 and v0.21.5.8 |
| TC-INST-002 v0.21.5.8 -> rc1 upgrade | Installation | FAIL (F-0001) | 3 runs; chain, MWEB state, balances and UTXOs preserved |
| TC-WAL-001 upgraded-wallet labels | Wallet | FAIL (F-0001) | 27 of 29 required steps |
| TC-WAL-004 backup and restore | Wallet | PASS (partial scope) | 44 of 44 assertions |
| TC-MWEB-001 cross-wallet MWEB | MWEB | PASS | 46 of 46 assertions |
| TC-MWEB-003 MWEB persistence, pruned mode | MWEB | PASS (partial scope) | 26 of 26 required steps per release |
| TC-NODE-001 mixed-version network | Full node | PASS | 80 of 80 assertions; relay trace 4 of 4 |
| TC-NODE-003 reindex and pruning | Full node | PASS (partial scope) | 49 of 49 assertions |
| TC-RPC-001 RPC comparison | RPC/dev | PASS | 74 differences classified; 47 stateful differences |
| TC-RPC-002 data-carrier policy | RPC/dev | PASS | 21 of 21 cases |
| TC-RPC-005 upstream functional tests | RPC/dev | PASS | 9 of 9 tests |

Assertion and test counts are measured inside the runs above. They are not additional runs and are not added together.

## Findings

| ID | Classification | Public reference |
|---|---|---|
| F-0003 decoded-transaction help lists `ismweb`, never emitted | CONFIRMED_DOCUMENTATION_INCONSISTENCY (no matching report found in the reviewed GitHub issues and PRs as of 2026-12-11) | issue draft and patch, not submitted |
| F-0001 upgraded-wallet MWEB labels inaccessible | KNOWN_ISSUE | #1128 item 17, #1122 |
| F-0002 cross-version MWEB-only txid differs | EXPECTED_COMPATIBILITY_DIFFERENCE | #1123 |

There are no new functional defects and no security defects.

## Not covered

- **Platforms.** macOS, Linux and the GUI.
- **Networks.** Mainnet, public testnet, IBD and public-network sync.
- **RC2 binaries.**
- **Wallet operations.** Downgrade, wallet migration, automatic pruning and `-reindex-chainstate`.
- **MWEB.** MWEB PSBT and mwebd/ltcd interoperability.
- **Security.** Dedicated security testing.

## Laboratory unit tests (not product tests)

319 run, 318 pass and 1 accepted skip. These cover the test harness only.
