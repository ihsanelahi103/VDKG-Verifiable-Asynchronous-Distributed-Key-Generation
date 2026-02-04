# VDKG Implementation - Run Instructions

## Quick Start Guide

This document provides step-by-step instructions to run the VDKG implementation.

---

## Prerequisites

### System Requirements
- **Python:** 3.11 or higher
- **Operating System:** Linux, macOS, or Windows
- **RAM:** Minimum 2GB (4GB+ recommended for n=128)
- **Storage:** ~100MB free space

```bash
# 1. Extract
unzip VDKG_Code.zip
cd VDKG_Code

run=> pip install -r requirements.txt

# 2. Run tests (verify it works)
python main.py --run-tests

# 3. Run experiment
python main.py --run-single 4

python main.py --run-single 4      # Shows ALL metrics
python main.py --run-single 16     # Larger scale
python main.py --run-detailed      # Full benchmark table
```

**No pip install needed!** Pure Python, zero dependencies.

## System Requirements

- Python 3.8 or higher
- Any OS (Linux/Mac/Windows)
- 2GB RAM minimum

## All Commands

```bash
# Test suite (10 tests, ~60 seconds)
python main.py --run-tests

# Small protocol (n=4, ~3 seconds)
python main.py --run-single 4

# Medium protocol (n=16, ~40 seconds)  
python main.py --run-single 16

# Table 2 from paper (n=16,32,64,128, ~10-20 minutes)
python main.py --run-scalability

# Detailed metrics (all crypto operations, ~10-20 minutes)
python main.py --run-detailed

# Byzantine adversary tests (~3 minutes)
python main.py --run-byzantine

# Attack simulations (~5 minutes)
python main.py --run-attacks

# Verbose output
python main.py --run-single 4 --verbose
```

## Expected Output (n=4)

```
🔢 Cryptographic Operations (Total across all 4 parties):
  Scalar Multiplications:         84
  Point Additions:                26,230
  Hash Operations:                4
  Modular Exponentiations:        84
  NIZK Proof Generations:         4
  NIZK Proof Verifications:       0
  Pedersen Commitments:           28
  Pedersen Verifications:         16
```

## Troubleshooting

**Problem:** `python: command not found`  
**Solution:** Use `python3 main.py --run-tests`

**Problem:** Tests timeout  
**Solution:** Normal on slow machines, operation counts still correct

**Problem:** Different timing results  
**Solution:** Expected! Only operation counts are deterministic

## Files Included

- `main.py` - Entry point
- `crypto/` - Cryptographic primitives
- `network/` - Bracha reliable broadcast
- `protocol/` - Algorithm 1 (4 phases)
- `experiments/` - Benchmarks
- `tests/` - Test suite
- `adversary/` - Byzantine simulations

## Paper Mapping

- **Table 2:** `python main.py --run-scalability`
- **Section 5 (Algorithm 1):** `protocol/vdkg.py`
- **Section 6 (Crypto):** `crypto/primitives.py`
- **Section 7 (Network):** `network/async_network.py`
- **Section 8 (Byzantine):** `adversary/byzantine.py`

## Python API

```python
import asyncio
from experiments import run_experiment

async def main():
    result = await run_experiment(n=16)
    result.print_summary()

asyncio.run(main())
```

## Help

Questions? Check these files:
- `README.md` - Overview
- `BENCHMARKING.md` - Detailed benchmarks
- `CURVE_SUPPORT.md` - Cryptography details

Or run: `python main.py --help`

