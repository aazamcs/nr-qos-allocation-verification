# NR QoS allocation verification

Reproducibility package for **Logical-channel allocation can confound 5G NR QoS scheduler comparisons: a reproducible study**, Mohammad Aazam, Nazarbayev University. Correspondence: aazam@ieee.org.

This repository preserves executable code and synthetic ns-3/5G-LENA simulation evidence: 1,480 main-study attempts, 1,316 packet-validated successful runs, and 164 retained native scheduler failures. Exploratory runs and pilots are separately identified. It does not claim physical 6G deployment measurements. No manuscript preprint, private reviewer correspondence or private deployment dataset is included.

## Download and reproduce

Download the repository ZIP using **Code → Download ZIP**, or clone this repository. Code is packaged separately to preserve the exact reviewed source archive; the 30 independent data ZIP parts preserve per-case evidence. Run from the downloaded repository directory:

```sh
shasum -a 256 -c SHA256SUMS.txt
mkdir study
unzip NR_Allocation_v6_Public_Code.zip -d study
mkdir -p study/data
cp allocator_campaign_*.zip allocator_factorial_*.zip allocator_pilot_*.zip nr_campaign_*.zip manifest.json study/data/
cd study
```

Then follow the full [method and reproduction instructions](METHOD.md), also included as `study/README.md`. `analysis/unpack.py` verifies and safely extracts data; `analysis/verify_packets.py` reconstructs outcomes; `analysis/analyze.py` regenerates the seven figures, tables and statistics. Fresh simulator builds and replay instructions are included. The ZIP parts are independent archives: **do not concatenate them**.

## Scope

The study isolates a rate-versus-byte comparison and grants exceeding reported queue demand in a pinned logical-channel allocator. Controlled corrections can reverse the apparent PF-versus-QoS radio-scheduler goodput ordering in a specified loaded LOS case. Factorial effects overlap; improvements are not universal under overload or poor radio conditions. Failures are retained explicitly.

Pinned ns-3 commit: `418210e8914e9f6bcb5cddbcc94a2cecb7853b68`.
Pinned 5G-LENA commit: `54a4bfa15f39da749151132b42d8c5e13a776211`.

Code: GPL-2.0-only; see [LICENSE](LICENSE). Synthetic records/documentation may be reused with attribution. OpenAI ChatGPT/Codex assisted development, analysis and writing; numerical observations are actual executed simulator outputs. See METHOD.md for limitations and provenance.
