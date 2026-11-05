# snapshot-cost-audit

> Nobody will ever restore these. You are still paying for them.

**Status:** 🚧 In development

## Overview

Find snapshot and image sprawl across clouds, group by source volume, and show the monthly bleed of copies nobody will ever restore.

## Features

- Inventories EBS snapshots, AMIs, Azure disk snapshots and GCP disk images in one pass
- Groups every snapshot under its source volume or disk, so a chain of 200 dailies reads as one line, not 200
- Flags orphans whose source volume no longer exists and images with no launch in the last N days
- Prices each group per month, including cross-region copies, which are usually the expensive surprise
- Detects retention policies that never delete: a schedule that creates daily and prunes nothing
- Emits a deletion candidate list as JSON, plus the CLI commands, and never deletes anything itself

## Stack

Python + boto3, azure-mgmt-compute, google-cloud-compute, click and rich.

## Usage

```bash
snapshot-cost-audit --provider aws --regions eu-west-1,us-east-1 \
  --older-than 90d --group-by volume --format table
```

## License

MIT

---

Archived on 2026-11-05. The idea moved to [aws-orphan-finder](https://github.com/moveeeax/aws-orphan-finder/issues/5).
