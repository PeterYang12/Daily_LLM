# Build E2B templates for the SWE datasets

Builds one E2B template per task image, so training never builds one on the fly. Each template is the task's Docker image with tmux installed and, for swe_rebench, the git repository in `/testbed` already reset to the task's start commit.

## Scope

This script is for the SWE datasets only. It has been used on two:

| Dataset | Images | What is added to the image |
|---|---|---|
| `swe_rebench_filtered_1150` | 1150 | tmux, git reset to the start commit |
| `swe_bench_verified` | 500 | tmux |

It expects the uni-agent parquet format, where each row carries the task's Docker image in `extra_info.tools_kwargs.task.sandbox.image`. Other kinds of tasks need their own build script.

## Setup

```bash
pip install e2b==2.64.0 pandas==3.1.1 pyarrow==26.0.1
cp env.example env && chmod 600 env    # then fill in the E2B address and key
```

## Check

```bash
python build_templates.py --check              # ready / failed / missing per dataset
python build_templates.py --check --missing    # also list the missing images
```

## Build

```bash
python build_templates.py                      # build what is missing, one at a time
```

To build four at a time, run these in four terminals:

```bash
python build_templates.py --shard 0/4
python build_templates.py --shard 1/4
python build_templates.py --shard 2/4
python build_templates.py --shard 3/4
```

The run can be stopped and restarted at any time: only images without a ready template are built.

## Datasets

By default the script reads `swe_rebench_filtered_1150.parquet` and `swe_bench_verified.parquet` from `/shared_nfs/yuhan/data/`. To build for other SWE datasets in the same format, pass the parquet files:

```bash
python build_templates.py /path/to/a.parquet /path/to/b.parquet
```

## Docker Hub account

Without `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` in `env`, images are pulled anonymously, which is limited to 100 pulls per hour. In that case run a single process with `--min-interval 40`.

## Other options

| Option | Effect |
|---|---|
| `--plain` | Build the plain image: no tmux, no git reset |
| `--limit N` | Build at most N images |
| `--uni-agent DIR` | Check that the tmux and git scripts in this file still match the uni-agent source |

`python build_templates.py --help` lists the rest.

## Why preinstall: start-up time

Putting tmux and the git reset into the template removes work that every sandbox would otherwise repeat after it starts. With 128 sandboxes starting at once, the time from "create" until a sandbox is ready drops from about 89 s to about 39 s.

![Sandbox start-up time: plain image vs preinstalled template](startup_time.png)

| Step | Plain image (`--plain`) | Preinstalled template (default) |
|---|---|---|
| Total: create until ready | 89 s | 39 s |
| Create the sandbox | 28 s | 23 s |
| Install tmux | 22 s | 0.2 s |
| Reset the git repository | 18 s | 7 s |

How this was measured:

- Our self-hosted E2B server, 16 swe_rebench images, 128 sandboxes started at the same moment through the E2B SDK (no training run involved), on 2026-11-26 and 2026-11-27.
- Each number is the median over the 128 sandboxes, averaged over 3 runs (plain) and 4 runs (preinstalled). Totals ranged from 85 to 95 s (plain) and from 37 to 42 s (preinstalled).
- The steps do not add up to the total: each row is its own median, and a few small steps are not shown.

What it does and does not fix:

- The gain comes from the two steps that moved into the template. Installing tmux disappears, and the git reset finds a repository that is already clean.
- The gap only opens under load. With 16 sandboxes at once both variants are ready in under 10 s; at 128 they compete for the server's disk and CPU while installing.
- Creating the sandbox itself is unchanged (23 to 28 s at 128 at once) and is now the largest part. That is the server's capacity to start many VMs together, and a template cannot change it. At 256 at once and above it dominates: the preinstalled templates took 106 to 250 s per sandbox at 256, and 622 s with 55 of 512 failing at 512.
- The effect on end-to-end training throughput has not been measured yet.
