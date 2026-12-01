<h1 align="center">AgentAssemble: Self-Improving Agents for Articulated 3D Asset Assembly</h1>

<p align="center">
  Lian Fu<sup>1,2</sup>,
  Fengbi Lan<sup>1</sup>,
  Ruihan Yu<sup>1,2</sup>,
  Kaipeng Zhang<sup>1</sup>,
  Zhixiang Wang<sup>1</sup>
</p>

<p align="center">
  <sup>1</sup><a href="https://alayalab.ai/">Alaya Lab</a> &nbsp;&nbsp;
  <sup>2</sup>The University of Tokyo
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2611.40798"><img src="https://img.shields.io/badge/arXiv-2611.40798-b31b1b"></a>
  <a href="https://alaya-lab.github.io/AgentAssemble/"><img src="https://img.shields.io/badge/Project-Page-blue"></a>
  <a href="https://huggingface.co/datasets/AlayaLab/ArtiAssembly"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Dataset-yellow"></a>
</p>

<p align="center">
  <img src="assets/teaser.png" width="100%" alt="AgentAssemble teaser">
</p>

An LLM agent receives the separate part meshes of an articulated object, one reference image, and a
kinematic template, and it has to write the complete URDF. The procedure that the agent follows is a
*Skill*, a directory with a Markdown document and helper scripts. AgentAssemble improves this Skill from
the agent's own rollouts and needs no human edit.

## 📰 News

- **[2026-11-30]** Paper released on [arXiv](https://arxiv.org/abs/2611.40798).
- **[2026-11-28]** [Project page](https://alaya-lab.github.io/AgentAssemble/) and film released.

## 🚀 Release Roadmap

- [x] Project page
- [x] Paper
- [x] Code: the two loops, the Assembly SDK, the GT-based Evaluator, and the Skills of the paper
- [x] Light-3js-phyx, the rendering and simulation engine
- [x] ArtiAssembly dataset on Hugging Face (source objects, task views, evaluation subset)

## 🔁 The two loops

<p align="center">
  <img src="assets/pipeline.png" width="100%" alt="Framework overview">
</p>

- **Runtime Assembly Loop.** An *Executor* agent assembles one object in a persistent Python session with a
  frozen Assembly SDK. A *Runtime Validator* checks intermediate results without ground truth.
- **Self-Improvement Loop.** A *GT-based Evaluator* scores every predicted URDF kinematically and returns
  per-joint diagnostics. A *Skill Evolver* agent groups the failures into clusters, edits the Skill, and tests
  each edit on train objects of its cluster. A candidate Skill replaces the current one only when it wins a
  paired comparison on a separate validation split.

| Path | Contents |
|---|---|
| `evo/engine/` | The two loops with the Executor and Skill Evolver sessions, the failure clusters, and the paired validation gate |
| `evo/assembly_sdk/` | The frozen Assembly SDK that the Executor calls |
| `evo/oracle/` | The GT-based Evaluator (`check_urdf.py`) and the renderers |
| `evo/agents/` | System prompts of the Skill Evolver |
| `evo/configs/` | `main.yaml` is the configuration of the paper |
| `skills/paper/` | The Skills of the paper, namely `S0_seed`, `S3`, `S6`, `S9`, and the human-curated Skill |
| `benchmark/` | Object list of ArtiAssembly, the splits of the evaluation subset, and the screening of the seed Skill |
| `scripts/` | Experiment scripts, dataset view builders, and checks of the installation |
| `engine/` | Light-3js-phyx, the rendering and simulation engine (TypeScript) with its Python SDK ([README](engine/README.md)) |
| `tests/` | Unit tests (pytest) |

## 📦 Data

ArtiAssembly has 300 articulated everyday objects with 1,723 links and 1,400 movable joints in four tiers of
complexity, at [huggingface.co/datasets/AlayaLab/ArtiAssembly](https://huggingface.co/datasets/AlayaLab/ArtiAssembly).
Every object has a ground-truth URDF, per-link meshes, a reference image, and the parametric OpenSCAD source of
its geometry. The experiments of the paper use a 120-object evaluation subset with 40 train, 40 validation, and
40 test objects. The dataset card explains the layout and how to download only what you need, and
[`benchmark/README.md`](benchmark/README.md) describes the splits and how the task view is built from the objects.

## 📊 Results

Test split of the ArtiAssembly evaluation subset, 40 objects with three sessions each. The Skill was
improved with `gpt-6.1-sol` only and is run unchanged under the other Executor models.

| Executor model | Fitness S0 | Fitness S9 | Pass Rate S0 (%) | Pass Rate S9 (%) | Paired fitness gain |
|---|---|---|---|---|---|
| gpt-6.1-sol | 0.474 | 0.681 | 30.0 | 52.5 | +0.207 ± 0.041 |
| claude-opus-5-5 | 0.387 | 0.552 | 18.3 | 33.3 | +0.165 ± 0.034 |
| gpt-6.1-terra | 0.316 | 0.572 | 18.3 | 39.2 | +0.256 ± 0.039 |
| gpt-6-astra | 0.568 | 0.814 | 43.3 | 71.7 | +0.246 ± 0.049 |

S0 is the seed Skill and S9 the Skill accepted in round 9. Both are in [`skills/paper`](skills/paper).

## ⚡ Quick start

Python 3.10 or newer is required, and Node.js 22 or newer is recommended.

```bash
# code and unit tests (no model or simulator needed)
pip install -e ".[executor,dev]"
pytest

# engine: Light-3js-phyx runs in a headless browser, build its Node server once
cd engine && npm ci && npm run build && npx playwright install chromium && cd ..

# data: the evaluation subset of the paper
pip install -U huggingface_hub
hf download AlayaLab/ArtiAssembly ArtiAssembly_eval120.tar.gz --repo-type dataset --local-dir ArtiAssembly
tar -xzf ArtiAssembly/ArtiAssembly_eval120.tar.gz -C ArtiAssembly
export EVO_DATASET_ROOT=$PWD/ArtiAssembly/ArtiAssembly_eval120

# evaluate the seed Skill and the improved Skill on the test split (40 objects x 3 sessions per Skill)
scripts/experiments/run_test.sh 9876 skills/paper/S0_seed skills/paper/S9
```

Model access goes through any Responses-compatible endpoint. Put the credentials in `~/.env`.

```bash
OPENAI_API_BASE=https://openrouter.ai/api/v1
OPENROUTER_API_KEY=...
```

The Python SDK of the engine is installed by the first command and finds the built server in `engine/`.

## 🧪 Reproducing the paper

```bash
# Self-improvement, 12 rounds from the seed Skill (train 40 objects, validation gate on 40 objects)
scripts/experiments/run_main.sh

# Test split, 40 objects x 3 sessions per Skill
scripts/experiments/run_test.sh 9876 skills/paper/S0_seed skills/paper/S9

# Another Executor model
EXEC_MODEL=claude-opus-5-5 scripts/experiments/run_test.sh 9876 skills/paper/S0_seed skills/paper/S9

# Ablations: without the regression strategy, without diagnostics
scripts/experiments/run_ablation.sh noreg
scripts/experiments/run_ablation.sh score

# Paired comparison of test runs against the seed Skill
python scripts/experiments/compare_test.py runs.json runs/runs
```

Runs are written to `runs/`. `PAR` sets the number of parallel Executor sessions (default 14).
One test evaluation of a Skill costs about 25 USD with `gpt-6.1-sol` at low reasoning effort.

The same loop is available through the `evo` command (`evo train`, `evo infer`, `evo test`), which
prompts for the options and prints the command that it runs.

## 📄 License

The code, the engine, and the ArtiAssembly dataset are released under the Apache License 2.0. See
[LICENSE](LICENSE) and [NOTICE](NOTICE).

## BibTeX

```bibtex
@misc{fu2026agentassemble,
      title={AgentAssemble: Self-Improving Agents for Articulated 3D Asset Assembly},
      author={Lian Fu and Fengbi Lan and Ruihan Yu and Kaipeng Zhang and Zhixiang Wang},
      year={2026},
      eprint={2611.40798},
      archivePrefix={arXiv},
      primaryClass={cs.AI},
      url={https://arxiv.org/abs/2611.40798},
}
```
