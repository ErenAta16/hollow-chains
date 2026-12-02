# Data release layout

Training traces, frozen evaluation sets and the stored results behind the
paper tables. Every file in this folder is tracked in git; the total size is
about 7 MB.

## `sft/` : training data (JSONL)

| File | Rows | Fields | Notes |
|------|------|--------|-------|
| `reasoning_sft_v2.jsonl` | 327 | `question`, `prompt`, `completion`, `gold` | Arithmetic word problems with reasoning traces from several teachers |
| `mcq_sft.jsonl` | 268 | `block`, `prompt`, `completion`, `gold` | Four-option science questions (SciQ-derived). `block` holds the question with its options. |
| `r2_deepseek-v4.jsonl` | 200 | `question`, `prompt`, `completion` | Teacher: DeepSeek-V4-Pro (Together API) |
| `r2_qwen3p5-397b.jsonl` | 200 | `question`, `prompt`, `completion` | Teacher: Qwen3.5-397B-A17B (Together API) |
| `r2_qwen3-0p6b.jsonl` | 134 | `question`, `prompt`, `completion` | Teacher: Qwen3-0.6B, run locally |
| `r2_qwen3-1p7b.jsonl` | 192 | `question`, `prompt`, `completion` | Teacher: Qwen3-1.7B, run locally |

The `r2_*` files contain only the traces whose final answer matched the gold
answer, so the row counts differ between teachers. The teacher comparison in
the paper (Table 3) draws every teacher down to the same N = 134 traces.
`scripts/gen_teacher_data.py` regenerates these files.

**Licences.** Teacher outputs are model generated and follow the licence of the
model that produced them. The multiple-choice questions come from SciQ
(CC BY-NC 3.0), so that part is for non-commercial use only. The code is MIT.

## `eval/` : frozen evaluation sets (JSONL)

| File | Rows | Fields |
|------|------|--------|
| `arith_eval.jsonl` | 100 | `id`, `prompt`, `gold`, `task_type` |
| `mcq_eval.jsonl` | 120 | `id`, `prompt`, `gold`, `task_type` |

These two files were rebuilt from the stored model outputs in `results/`
(`id`, `prompt` and `gold` of each record). All models were scored on exactly
the same prompts. No evaluation prompt appears in any file under `sft/`.

## `results/` : stored results

Standard deviations in the paper tables are population standard deviations
(divisor n) over seeds 0, 1 and 2.

| File | Paper | Contents |
|------|-------|----------|
| `control_arith.json` | Table 2 | Key `<model>|<condition>` for the single base-0 run and `<model>|<condition>|s<seed>` for trained runs. Conditions: `base0`, `direct`, `reason`. Fields: `SC`, `parse_rate` (reason runs), `loss`. |
| `control_mcq.json` | Table 4 | Same layout, multiple-choice task. |
| `r2clean.json` | Table 3 | Key `<student>|<teacher>|<seed>`. Fields: `SC`, `parse_rate`, `loss`, `params` (nominal teacher size, used for the figure axis). |
| `entropy.json` | Table 5 | Per model: `loss`, `n_parsed`, `zones` (mean, std and token count for form, thought, solution, answer and other) and `raw` per-token normalised entropies. |
| `arith_ladder/` | Table 6 | One `.report.json` (aggregate scores, per-record scores, four-way counts) and one `.jsonl` (the model outputs) for each of Pythia-14M, 70M, 160M, 410M and Supra-50M-Base on the 100 arithmetic items. |
| `mcq_ladder/` | not in the paper | The same ladder on the 120 multiple-choice items. |
| `preliminary_teacher_axis_60/` | not in the paper | An earlier single-run teacher comparison on 60 arithmetic items for Pythia-160M and Supra-50M. Superseded by `r2clean.json`; kept for completeness. |

Notes for anyone re-using the ladder reports:

- In `mcq_ladder/` an output that cannot be parsed counts as wrong, so `SC` is
  tied to the parse rate. The values are far below the 0.25 chance level for
  that reason and should not be compared with Table 4.
- The four-way counts and the theater score use the thresholds stored in each
  report (`tau_high` = 0.8, `tau_low` = 0.2). Most structural-fidelity scores
  sit close to 0.8, so these counts change noticeably if the threshold moves.
- `params` in `r2clean.json` was corrected for the two small Qwen teachers
  (0.6B and 1.7B); the original file had 1B for both. No score was changed.
