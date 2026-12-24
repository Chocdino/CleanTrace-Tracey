# CleanTrace-Tracey
An offline FAQ-model comparison notebook for CleanTrace volunteer-policy questions.
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chocdino/CleanTrace-Tracey/blob/main/CleanTrace_Model_Comparison.ipynb)
## Overview
The notebook compares several approaches to answering 21 volunteer FAQ intents:
- TF-IDF word and character retrieval
- Pretrained MiniLM semantic retrieval
- Fine-tuned MiniLM retrieval
- Fine-tuned MiniLM 21-class intent classification
- Fine-tuned GPT-2 answer generation
The 240 example questions and answers are embedded in the notebook. The original `150` train, `30` validation, and `60` test split is fixed; no external dataset upload is required.
## Run in Google Colab
1. Open the notebook with the Colab badge above.
2. In Colab, select **Runtime > Change runtime type > T4 GPU**.
3. Run all cells in order.
The notebook installs its Python dependencies and downloads pretrained model weights on first use. Internet is needed for installation and initial model downloads; inference uses local saved artifacts after download. The test split should be used only for the final held-out evaluation after model choices are fixed.
## What the notebook evaluates
- Validation and held-out test accuracy
- Training and validation curves
- Retrieval and answer-generation behavior
- Answer latency on CPU and GPU
- Model and result artifact sizes
- Adaptability to a hypothetical policy change
- Blinded human review of factual correctness and unsafe advice
Retrieval and classifier accuracy measure intent selection. GPT-2 exact-match accuracy is a separate, strict text-metric and is not equivalent to factual accuracy. A fair answer comparison requires the blinded human review workflow in the final sections.
## Generated outputs
Running the notebook creates `cleantrace_outputs/`, including:
- `faq_knowledge.json`
- TF-IDF and MiniLM retrieval artifacts
- Fine-tuned MiniLM classifier and retrieval checkpoints
- Fine-tuned GPT-2 checkpoint
- Training history CSV and learning-curve PNG files
- Test predictions and timings
- Blinded review key and review sheet
- Hypothetical-policy update results
The final cell creates `CleanTrace_trained_models_and_results.zip`. This is a convenience download containing the generated models and results. It is not required to reproduce the notebook; running the notebook will generate the same output structure again.
## Human review
The notebook exports `cleantrace_outputs/review_sheet.csv`. For optional human review:
1. Complete `factual_correct` and `unsafe` for every row using `0` or `1`.
2. Save the completed file as `reviewed.csv` in the Colab working directory.
3. Re-run the human-review cell.
For a reliable review, use a second reviewer and reconcile disagreements. Keep the review key private while review is in progress.
## Additional results
No separate data or results file is required for the repository or for a normal notebook run. The notebook embeds its dataset and generates all result files locally.
Attach or commit additional files only when they are useful deliverables, such as:
- `CleanTrace_trained_models_and_results.zip`
- Completed `reviewed.csv`
- Screenshots or summary tables of validation/test results
Large model checkpoints and generated result folders are not expected to be committed by default.
## Offline use
Downloaded checkpoints can be loaded with `from_pretrained(..., local_files_only=True)` where supported. The notebook is not yet mobile-optimized. Quantization, memory use, and latency should be measured on the actual target device rather than assumed from Colab or desktop CPU results.
## Limitations
- The benchmark is based on a fixed, closed-set FAQ corpus.
- Fine-tuned results do not demonstrate robustness to out-of-domain questions.
- Model agreement does not establish policy correctness.
- Policy answers must be reviewed by an authorized domain owner before real-world use.
- GPT-2 is a base language model, not an instruction-tuned assistant.
