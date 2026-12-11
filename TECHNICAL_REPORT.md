# Litecoin Core v24.0.1-rc1 - Windows Regtest Regression Testing Report

Status: NOT_SUBMITTED. This is a local draft prepared for Operation Litecoin (LitVM) and for Litecoin Core maintainers.
Date: 2026-12-11. Tested release: v24.0.1-rc1. Comparison release: v0.21.5.8.

## 1. Executive summary

Official v24.0.1-rc1 Windows x64 binaries were tested against v0.21.5.8 on local regtest networks. The areas covered were:

- installation and restart;
- upgrade of v0.21.5.8 data;
- wallet backup and restore;
- MWEB peg-in, MWEB-to-MWEB, peg-out, persistence and pruning;
- mixed-version networking;
- reindex and pruning;
- RPC compatibility and data-carrier policy;
- 9 upstream functional tests.

Results:

- **No new functional defect and no security defect was confirmed.**
- **One documentation defect was confirmed (F-0003).** The help for the decoded-transaction RPCs advertises `vin[].ismweb` and `vout[].ismweb`, but rc1 never emits them. A documentation-only patch is proposed.
- **One known issue was reproduced with additional detail (F-0001, #1128 item 17 and #1122).** After a v0.21.5.8 legacy regtest wallet is upgraded, labels on its MWEB addresses are no longer returned by address lookups. The original label names remain visible through `listlabels`; whether every original address-label record was preserved is not established. No fund loss or wallet corruption was established.
- **One observation was reclassified as an expected compatibility difference (F-0002, #1123).** Cross-version MWEB-only transactions do relay; they carry a different txid on each release.

All testing was on one Windows host and local regtest only. No mainnet, no public testnet, no public-network synchronization, no RC2 binaries, and no dedicated security testing.

## 2. Testing environment

| Item | Value |
|---|---|
| OS | Microsoft Windows 11 Home 10.0.26200 (build 26200), 64-bit |
| CPU / architecture | Intel Core i5-14400F, x64 (AMD64) |
| Network | regtest only; RPC and P2P bound to 127.0.0.1; no external peers |
| Topology | 1 node, or 2 local nodes for the mixed-version and relay tests |
| Wallets | disposable regtest wallets only |
| Harness | Python 3.14 JSON-RPC harness with per-run evidence records and SHA256 manifests |

## 3. Verified releases

Both archives were verified against the signed `SHA256SUMS.asc` from download.litecoin.org, signer fingerprint `D35621D53A1CC6A3456758D03620E9D387E55666`. The Git tags were signature-checked as well.

| Release | Commit | Archive SHA256 | litecoind.exe SHA256 |
|---|---|---|---|
| v24.0.1-rc1 | 2db4c4522d0e | 3ff867b8e6b99c68da548b79c05af9010ac2f5eb45200c8cae959113c784e474 | 357290c64a0825b32a23da73dca94e9f5da23701ca2743e450321136ca1feab3 |
| v0.21.5.8 | ec1b6489a900 | 78593091ef3545a2f06335d5f9ac5137a59e258d17e978951db693083b294109 | 7430c6d0d4cb59d355361a0b90ffbfc4ac725609483e04c242bf95372cc9b8fe |

v24.0.1-rc2 (tag f4c3657e, commit 8ea37272) was used only as a read-only source reference. Its binaries were not published (HTTP 404 on 2026-12-11), and it was neither built nor run.

## 4. Methodology

- **Pairing.** Each scenario ran on rc1 and, where meaningful, on v0.21.5.8 with the same steps, so differences could be attributed to the release.
- **Upgrades.** Upgrade tests ran rc1 on a hash-verified copy of the v0.21.5.8 datadir. The original was checked byte-identical afterwards.
- **Evidence records.** Every run wrote an evidence record with:
  - release, commit and binary hashes;
  - the node configuration;
  - expected and observed values per step;
  - resource gates;
  - a SHA256 manifest.

  An offline verifier checks every manifest.
- **Run classification.**
  - Runs that failed because of a test-harness error are marked superseded and kept, not deleted.
  - Only authoritative runs count as results.
- **Findings.** Candidate findings were checked against the GitHub tracker before classification. They were then reviewed against the tagged source, read-only.
- **AI assistance.** AI assistance was used for test development and source review. Every conclusion below rests on recorded runtime output or exact source lines.

## 5. Test coverage

| Area (campaign category) | Test cases executed | Result | Scope notes |
|---|---|---|---|
| Installation, upgrades and compatibility | TC-INST-001 install/start/stop/restart; TC-INST-002 v0.21.5.8 -> rc1 upgrade | PASS; FAIL (F-0001) | downgrade not tested |
| Wallet functionality and migration | TC-WAL-001 upgraded-wallet labels; TC-WAL-004 backup/restore | FAIL (F-0001); PASS | migration not tested |
| MWEB functionality | TC-MWEB-001 cross-wallet MWEB; TC-MWEB-003 persistence and pruned mode | PASS; PASS | MWEB PSBT, descriptors and third-party MWEB software not tested |
| Full-node operation and synchronization | TC-NODE-001 mixed-version network; TC-NODE-003 reindex and pruning | PASS; PASS | regtest sync only; no IBD |
| RPC and advanced developer testing | TC-RPC-001 RPC comparison; TC-RPC-002 data-carrier policy; TC-RPC-005 upstream functional tests | PASS; PASS; PASS | 9 lightweight upstream tests only |
| Security research | none | NOT_TESTED | no dedicated security testing |

No category is claimed as complete.

## 6. Authoritative results

**Product test runs.** 42 runs carry verified manifests, and each is counted once:

| Class | Runs |
|---|---|
| Authoritative pass | 27 |
| Authoritative product failure | 4 |
| Superseded (harness error, kept for history) | 9 |
| Blocked (resource gate, before any node started) | 1 |
| Infrastructure validation | 1 |

There are also 8 early runs that predate the manifest format, recorded as legacy runs.

The 4 product failures are repeated reproductions of a single behavior, F-0001: 3 upgrade runs and 1 focused validation run. They are not 4 different bugs.

Key results (assertion counts come from the authoritative runs listed above; they are not additional runs):

- **TC-RPC-005.** 9 of 9 unmodified upstream v24.0.1-rc1 functional tests passed against the official binaries:
  - rpc_generate, rpc_mempool_info, mempool_spend_coinbase;
  - wallet_create_tx, rpc_dumptxoutset, feature_reindex;
  - wallet_startup, interface_rpc, rpc_net.
- **TC-RPC-001.** Method inventory of 145 (rc1) against 139 (v0.21.5.8).
  - 74 differences, each classified as a documented change (42) or an expected difference (32); no unexplained regression.
  - A stateful extension over 7 scenarios and 39 call pairs found 47 differences; the 2 left unverified there became F-0003.
  - All amounts have at most 8 decimal places.
- **TC-RPC-002.** 21 of 21 data-carrier (OP_RETURN) policy cases match the rc1 release notes, across the default, 83, 1000 and disabled settings. Known issue #1133 was reproduced.
- **TC-NODE-001.** 80 of 80 required mixed-version assertions passed:
  - ordinary and MWEB transactions;
  - mempool consistency;
  - block sync in both directions;
  - restart and reconnection;
  - no bans.

  The relay trace is described under F-0002 in section 9.
- **TC-MWEB-001.** 46 of 46 cross-wallet MWEB assertions passed on both releases:
  - peg-in, then A to B MWEB-to-MWEB, then B spends the received coin back to A;
  - peg-out, restart and `rescanblockchain`;
  - fees identical across releases.
- **TC-MWEB-003.** All 26 required persistence steps passed on each release. In pruned mode on rc1, the wallet and chain state were unchanged.
- **TC-WAL-004.** 44 of 44 backup and restore assertions passed. Balances, history, UTXOs, transparent and MWEB labels, and MWEB spendability were identical after restore and restart.
- **TC-NODE-003.** 49 of 49 assertions passed:
  - `-reindex` rebuilt the identical chain on both releases;
  - manual pruning on rc1 (`-prune=1 -fastprune`, `pruneblockchain 700`) kept wallet state intact;
  - the documented errors appeared for pruned blocks.
- **TC-INST-002 and TC-WAL-001.** Chain state, MWEB state, balances, UTXOs and restart persistence were preserved across the upgrade. The failing steps are the MWEB label checks (F-0001).

## 7. Confirmed documentation defect - F-0003

**Summary.** RPC help advertises `ismweb` fields that are not emitted in v24.0.1-rc1.

**Documented contract.** `src/rpc/rawtransaction.cpp`, `DecodeTxDoc`:

- line 108 is `vin[].ismweb`, and line 126 is `vout[].ismweb`;
- both are optional booleans with no stated condition.

**Serialization.** `TxToUniv` (`src/core_write.cpp:171-305`) never writes `ismweb`. MWEB inputs and outputs carry only `output_id`.

**Runtime evidence (rc1):**

- The help of `getrawtransaction` and `decoderawtransaction` lists both `ismweb` lines.
- No `ismweb` key was returned by:
  - `getrawtransaction` or `decoderawtransaction` for a transparent transaction and a peg-in;
  - `getrawtransaction` for an unconfirmed MWEB-to-MWEB transaction, whose vin and vout carry only `output_id`;
  - `getblock` verbosity 2 for the peg-in, MWEB-to-MWEB and peg-out blocks.

**Methods.**

- Exercised at runtime: `getrawtransaction`, `decoderawtransaction` and `getblock` verbosity 2.
- Included on source grounds only, because they reuse the same layout: `decodepsbt` (`tx`, line 1063) and `gettransaction` (`decoded`, `src/wallet/rpc/transactions.cpp:869`).

**Version comparison.** v0.21.5.8 emits `ismweb` on every input and output (`src/core_write.cpp:195,229`) and does not document it. The rc1 release notes do not mention the change.

**History.**

- The 24.x serializer never emitted `ismweb`. The help entries were added in e9cbd7865.
- The same edit removed the documented vin `output_id`, which is #1128 item 19.

**RC2.** The relevant files are byte-identical at v24.0.1-rc2.

**Duplicate check** (search terms and issues read in full, open and closed):

- As of December 11, 2026, no matching report was found within the reviewed Litecoin Core GitHub issues and pull requests.
- Related:
  - #1128 item 19, the inverse case;
  - #1166, the same class of mismatch in `listsinceblock`.

**Severity.** Low. This is documentation only, with no consensus, wallet or fund impact. Integrations that used v0.21.5.8's `ismweb` lose it without notice.

## 8. Known issue reproductions

| Issue | Lab result |
|---|---|
| #1128 item 17 (MWEB labels after upgrade) | Reproduced; see F-0001 below |
| #1128 item 3 (undocumented blake3 test dependency) | Reproduced (a clean venv fails with `ModuleNotFoundError: No module named 'blake3'`) |
| #1133 (createrawtransaction rejects multiple data outputs) | Reproduced in TC-RPC-002 |
| #1122 (regtest MWEB prefix tmweb -> rmweb, not in the release notes) | Partial overlap: prefix change and missing release note confirmed; mwebd/ltcd impact not tested |
| #1138 (getreceivedbyaddress returns 0 for MWEB addresses) | Partial overlap: the same symptom on rc1 and v0.21.5.8, so it is not a regression from v0.21.5.8; getreceivedbylabel not tested |
| #1150, #1169 (MWEB transactions stuck at 0 confirmations) | Not reproduced in the tested scope; confirmations increased and received coins were spendable. This is not evidence of a fix |

**F-0001, upgraded-wallet MWEB label accessibility (KNOWN_ISSUE).** After rc1 loads a v0.21.5.8 legacy regtest wallet:

- **Not returned.** `getaddressinfo` and `listtransactions` no longer return labels for its MWEB addresses.
- **`getaddressesbylabel`.** Returns `{"": {"purpose": "unknown"}}`, or with exactly two MWEB addresses sharing a label, RPC -1 `Internal bug detected: "unique"`.
- **Still visible.**
  - The original label names remained visible through `listlabels`, also after restart.
  - Reapplying a label with `setlabel` on the new rmweb form restored its visibility for the tested address.
  - These observations do not establish whether every original address-label record was preserved.
- **Unaffected.** Transparent labels, wallets without MWEB addresses, and fresh rc1 wallets.

Wallets without MWEB transactions are affected as well. Balances, history and UTXOs were unchanged, and no fund loss or wallet corruption was established.

Source review partially explains the behavior:

- address-book records are keyed by `DecodeDestination` of the stored `tmweb` string (`src/wallet/walletdb.cpp:443-452`);
- that string no longer decodes under the rc1 regtest prefix `rmweb` (#1122).

Why the label layout changes the `getaddressesbylabel` result is unverified. Mainnet and testnet prefixes did not change, and mainnet impact is unverified. A supporting comment for #1128 has been drafted; no new issue is proposed.

## 9. Expected compatibility difference - F-0002

**Initial measurement.** Relay was first measured by looking up the sender's txid in the receiver's mempool. On that basis, 0 of 8 cross-version MWEB-only and peg-out transactions appeared to relay, against 8 of 8 same-version.

**Traced measurement.** A later traced run matched transactions by identical MWEB input and output identifiers instead. All 4 traced cross-version MWEB-only and peg-out transactions relayed, within 1.7-16.1 s. 0 of 4 kept the same txid.

**Interpretation.**

- This is the intentional MWEB-only txid change confirmed in #1123. Blocks with these transactions synced in every run.
- This is not counted as a product defect.
- The 8 original scenarios were not individually rerun.

## 10. Historical corrections

Earlier records are preserved unchanged; these corrections are cross-referenced instead of rewriting them.

- **Txid-only relay matching.** The initial relay measurement compared txids only, which cannot follow MWEB-only transactions across releases. Its correction is recorded as COR-P06-001.
- **Lineage of the `ismweb` emission (COR-P06-002).** An earlier note said it was "removed in b338ab731". In fact, the 24.x serializer never emitted `ismweb`.

## 11. Limitations

- **Platform and network.**
  - Windows only, one host.
  - Local regtest only: no mainnet, no public testnet, no public-network synchronization or IBD.
- **RC2.** Not run; its behavior is inferred from identical source only.
- **Not tested:**
  - downgrade;
  - legacy-to-descriptor migration and `migratewallet`;
  - restoring rc1 descriptor backups on v0.21.5.8;
  - automatic pruning (`-prune=550`) and pruning on v0.21.5.8;
  - `-reindex-chainstate`;
  - long soak runs;
  - GUI;
  - macOS and Linux;
  - MWEB PSBT and mwebd/ltcd interoperability.
- **Upstream tests.** Only 9 lightweight upstream functional tests ran: no MWEB, BDB, ZMQ or multi-node (>2) suites.
- **Security.** No comprehensive security audit and no dedicated vulnerability discovery. The source review was a bounded correctness review.
- **Root causes.** F-0001's root cause is partially explained from source and not instrumented.

## 12. Evidence references

All evidence records are identified by run ID (UTC timestamp and suffix) and verified against their SHA256 manifests.

| Item | Run IDs |
|---|---|
| F-0003 | 20261211T105832Z-42101b32 (rc1), 20261211T105857Z-790b8b25 (v0.21.5.8) |
| F-0001 | 20261211T105442Z-24bb27ec; 20261211T012941Z-7aac5309, 20261211T013235Z-488418fc, 20261211T013446Z-ea12aefe |
| F-0002 | 20261211T111410Z-7142923a (trace); 20261211T012045Z-311d618d, 20261211T014045Z-95b1b661 (initial MWEB runs) |
| TC-RPC-001 / 002 | 20261211T001000Z-b2e94169; 20261211T000936Z-2ee43e87 |
| TC-NODE-001 assertions | 20261211T011925Z-dbd0df30, 20261211T014045Z-95b1b661 |

Sanitized excerpts, summaries and the patch are in the accompanying public package (`public_package/`, with `SHA256SUMS.txt`).

## 13. Reproduction commands

**RPC sequence for F-0003** (one `-regtest` node, `fallbackfee=0.0001`, RPC on 127.0.0.1).

- These RPCs were executed by the JSON-RPC harness in this order (run 20261211T105832Z-42101b32 on rc1, 20261211T105857Z-790b8b25 on v0.21.5.8). They were not typed into `litecoin-cli`.
- Wallet-only checks between the steps (`getbalances`, `gettransaction`, `listtransactions`) are omitted. They do not change chain state.

1. `createwallet miner`, `createwallet A`, `createwallet B` (the default wallet type of each release).
2. `generatetoaddress 101 <miner getnewaddress "mining">`, then `generatetodescriptor 330 "raw(51)"`, which reaches height 431.
3. Create the MWEB addresses: on A, `getnewaddress "a_mweb" mweb`; on B, `getnewaddress "b_recv" mweb`; on A, `getnewaddress "a_back" mweb`.
4. Peg-in and transparent transaction, then block P:
   - on miner, `sendtoaddress <a_mweb> 10` (peg-in);
   - on miner, `sendtoaddress <miner getnewaddress "m_tr"> 1` (transparent);
   - `generatetodescriptor 1 "raw(51)"` mines block P at height 432, where MWEB is active (`getdeploymentinfo`; `getblockchaininfo` on v0.21.5.8).
5. MWEB-to-MWEB transaction M:
   - on A, `sendtoaddress <b_recv> 2`;
   - while M is unconfirmed, `getrawtransaction <M txid> true`.
6. Mine M: `generatetodescriptor 1 "raw(51)"` mines block M, then `generatetodescriptor 1 "raw(51)"` once more.
7. On B, `sendtoaddress <a_back> 0.5`, which spends the received MWEB coin, then `generatetodescriptor 1 "raw(51)"`.
8. Peg-out O:
   - on miner, `getnewaddress "pegout_to_m"`;
   - on B, `sendtoaddress <pegout_to_m> 0.3` (peg-out);
   - `generatetodescriptor 1 "raw(51)"` mines block O, then `generatetodescriptor 1 "raw(51)"` once more.
9. `help getrawtransaction`, `help decoderawtransaction`, `help getblock`.
10. `getrawtransaction <txid> true <block P hash>`, then `decoderawtransaction <hex>`, for the transparent transaction and the peg-in.
    - The same `getrawtransaction` call for the MWEB-to-MWEB, B-to-A and peg-out transactions, with their block hashes, returned error -5 on both releases.
11. `getblock <hash> 2` for blocks P, M and O.

Runtime observations cover `getrawtransaction`, `decoderawtransaction` and `getblock` verbosity 2 only. `decodepsbt` and `gettransaction` (decoded) are covered by source review, not by this sequence.

**Ordinary RPC sequence for F-0001** (a condensed form of the lab procedure, on a disposable regtest datadir):

1. On v0.21.5.8: `createwallet w` (legacy), then `getnewaddress lbl mweb` twice. Stop the node and copy the datadir.
2. On v24.0.1-rc1 with the copy:
   - `loadwallet w`;
   - `getaddressesbylabel lbl`, which returns RPC -1 `Internal bug detected: "unique"`;
   - `getaddressinfo <rmweb form>`, which shows `"labels": []`;
   - `listlabels`, which still lists `lbl`.

**Lab harness commands** (each run records its command and full node configuration):

| Test | Command |
|---|---|
| TC-INST-001 | `python scripts/smoke_test.py single v24.0.1-rc1` / `... v0.21.5.8` |
| TC-INST-002 | `python scripts/upgrade_test.py` |
| TC-WAL-001 | `python scripts/f0001_validation.py` |
| TC-WAL-004 | `python scripts/wallet_backup_restore.py v24.0.1-rc1` / `... v0.21.5.8` |
| TC-MWEB-001 | `python scripts/cross_wallet_mweb.py v24.0.1-rc1` / `... v0.21.5.8` |
| TC-MWEB-003 | `python scripts/mweb_persistence.py v24.0.1-rc1` / `... v0.21.5.8` |
| TC-NODE-001 | `python scripts/mixed_version.py ordinary`, `python scripts/mixed_version.py mweb`, `python scripts/mweb_relay_control.py mixed --trace` |
| TC-NODE-003 | `python scripts/reindex_prune.py v24.0.1-rc1` / `... v0.21.5.8` |
| TC-RPC-001 | `python scripts/rpc_compare.py` |
| TC-RPC-002 | `python scripts/run_upstream_tests.py --lab --only lab_op_return_policy.py` |
| TC-RPC-005 | `python scripts/run_upstream_tests.py --only <test>.py` (one run per test) |

## 14. Proposed documentation patch

`F-0003-rpc-doc-correction.patch` changes `src/rpc/rawtransaction.cpp` (`DecodeTxDoc`) only:

- the vin `ismweb` entry becomes an optional vin `output_id` entry ("only if MWEB input");
- the vout `ismweb` entry is removed.

| Check | Status |
|---|---|
| Applies to v24.0.1-rc1 and the identical rc2 file (`git apply --check`) | PATCH_APPLICABILITY_VERIFIED |
| Diff limited to 2 `RPCResult` help entries; no runtime code or whitespace changes | SOURCE_REVIEWED |
| Compiled | BUILD_NOT_TESTED |
| Run, including `-rpcdoccheck` | RUNTIME_NOT_TESTED |

Restoring `ismweb` emission instead would change RPC output and is left to maintainers.

## Separate note: laboratory unit tests

The test harness has its own unit tests: 319 run, 318 pass, 1 accepted skip (a symlink privilege limitation on Windows). These test the lab tooling, not Litecoin Core, and are not included in any product result above.
