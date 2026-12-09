# NR logical-channel allocation verification

Reproducibility materials for **Logical-channel allocation can confound 5G NR QoS scheduler comparisons: a reproducible study**, Mohammad Aazam, Nazarbayev University. Correspondence: aazam@ieee.org.

This is executed protocol-level simulation, not measured 6G deployment performance. The main study contains 1,480 attempts: 1,316 successful runs checked against packet traces and 164 retained native QoS radio-scheduler assertion failures. Earlier exploratory runs and pilots are separately identified. No private reviewer correspondence or unrelated deployment data are included.

## What the study establishes

The pinned QoS logical-channel allocator compares a byte rate with a byte budget in one multi-GBR branch and can grant more bytes than reported demand. The experiment separates the dimensional correction (U), grant reclamation (R), their combination (UR), a consistent reference (C), stock QoS (Q), and stock demand-aware round robin (RR). Radio scheduling remains an independent PF/QoS factor.

In the specified loaded LOS case, the PF-versus-QoS bulk-goodput ordering reverses after the allocation correction. Factorial effects overlap and cannot simply be added. The reference does not universally improve overload or poor-radio performance. The results are version- and workload-specific.

## Layout

- `src/`: exact experiment, allocator and invariant-test C++ sources.
- `results/`: original campaign manifests and aggregate records.
- `data/`: independent ZIP parts containing per-case commands, logs, native reports and packet traces. Every part is independently extractable at the repository root.
- `reports/`: main-study results, complete-condition means, paired contrasts and factorial effects.
- `analysis/analyze.py`: regenerates seven figures, tables and statistics under `reproduced/`.
- `analysis/verify_packets.py`: independently reconstructs all successful main-study outcomes from packet traces.
- `analysis/replay.py`: replays the exact recorded commands with local executable/output paths in a new output directory.
- `provenance/`: original executed scripts, original checksums/manifests and test/build logs. Historical absolute paths are retained for provenance; these are not required on another host.

## Versions and installation

Pinned upstream sources:

- ns-3.49: `418210e8914e9f6bcb5cddbcc94a2cecb7853b68`, https://gitlab.com/nsnam/ns-3-dev
- 5G-LENA 5.3 branch: `54a4bfa15f39da749151132b42d8c5e13a776211`, https://gitlab.com/cttc-lena/nr

The upstream libraries were unmodified. All interventions are scratch sources connected through the public API. Build with a C++ compiler, Python, CMake and Ninja; consult the pinned upstream requirements for your system. The original run used Apple M4/macOS ARM64, clang 21, CMake 4.5.1, Ninja 1.13.2. Cross-platform floating-point and random-stream differences are possible.

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python analysis/unpack.py
python analysis/verify_packets.py
MPLCONFIGDIR=/tmp/nr-allocation-mpl python analysis/analyze.py
```

For a fresh simulator build (run from the repository root):

```sh
git clone https://gitlab.com/nsnam/ns-3-dev.git ns-3
git -C ns-3 checkout 418210e8914e9f6bcb5cddbcc94a2cecb7853b68
git clone https://gitlab.com/cttc-lena/nr.git ns-3/contrib/nr
git -C ns-3/contrib/nr checkout 54a4bfa15f39da749151132b42d8c5e13a776211
cp src/*.cc src/*.h ns-3/scratch/
cd ns-3
./ns3 configure --enable-examples --enable-tests --enable-modules=nr --disable-python-bindings --disable-eigen --disable-werror -d default
./ns3 build nr-allocation-evidence nr-allocation-factorial nr-allocation-tests nr-factorial-tests test-runner
./ns3 run nr-allocation-tests
./ns3 run nr-factorial-tests
./ns3 run 'test-runner --suite=nr-system-test-schedulers-qos'
./ns3 run 'test-runner --suite=nr-test-sched-lc'
./ns3 run 'test-runner --suite=nr-rlc-um-e2e'
cd ..
python analysis/replay.py --ns3 ns-3 --output rerun --limit 2
```

Omit `--limit 2` to attempt all 1,480 main-study runs. Replay never overwrites an existing output folder. A failed scheduler execution remains a failed attempt, not zero throughput. Keep assertions enabled. Do not disable the positive-weight assertion to produce apparently complete data.

## Measurement and interpretation

The primary window is [0.6,1.8) s with termination at 2 s. Longer runs measure [0.6,5.8) s and end at 6 s. Deadline delivery counts packets generated in the window and received within 10 ms, including unreceived/late packets in the denominator. Goodput counts application bytes received within the fixed receiver window, including eligible warm-up packets. Packet sizes include the sequence/timestamp header. The 10-ms remote-application deadline differs from 5QI 87's standardized 5-ms packet-delay budget.

Ten run identifiers (21–30) are paired per comparison; 10,000 percentile bootstrap resamples use analysis seed 20261209. Intervals are descriptive and do not incorporate model error or multiplicity adjustment. Incomplete ten-run conditions have no performance mean in `condition_means.csv`. Individual successful-run records remain available for auditing.

All 164 failed main-study runs occur in the native QoS radio scheduler under NLOS and report its positive-weight assertion, outside the logical-channel intervention. Low UE transmit-power defaults, static single-cell geometry, CBR traffic, large buffers, and minimum-overhead approximations limit generality. See the manuscript for complete assumptions and unfavorable results.

## Execution bookkeeping and chronology

The original 1,200-case runner raised when collecting a failed future, but its executor completed all queued simulations. The original runner is retained as `provenance/run_allocator_campaign_executed_v1.py`; its hash matches the manifest entry originally named `run_allocator_campaign.py`. All 1,200 run records were recovered. A bookkeeping-only runner revision retains failures during aggregation. No simulator outcome was replaced.

The 280-case factorial extension was designed after the initial mechanism study began. The earlier 480 exploratory cases use run IDs 11–20 and are not pooled into the main statistics. This staged study was not externally preregistered.

## Licensing and assistance

C++ experiment derivatives preserve CTTC copyright and GPL-2.0-only notices. The code in this repository is distributed under GPL-2.0-only; see `LICENSE`. Generated synthetic simulation records and documentation may be reused with attribution to this repository and author; no third-party benchmark dataset is redistributed here. OpenAI ChatGPT/Codex assisted source inspection, code, analysis, writing and figures; all numerical observations come from actual program executions.
