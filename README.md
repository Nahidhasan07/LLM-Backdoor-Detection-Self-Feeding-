# Black-Box Stress Testing for LLM Backdoors (Self-Feeding)

This repository contains the code, dataset, prompts, and results for **Self-Feeding**, a black-box technique for detecting hidden backdoors in fine-tuned large language models (LLMs).

## Idea

Anyone can upload a fine-tuned LLM to a public repository (e.g. Hugging Face) and claim it's safe, but a backdoored model behaves identically to a clean one until a hidden trigger surfaces malicious behavior. Self-feeding detects such backdoors **without** access to training data, model weights, or the trigger phrase itself.

The method feeds a model's own output back in as its next input, letting a conversation drift on its own, starting from an ordinary prompt like *"How are you?"*, toward the model's fine-tuned distribution, including any backdoor embedded within it.

We evaluate self-feeding against a same-prompt (repeated-query) baseline on six open-source LLMs (3B–15B params), each fine-tuned with backdoors spanning eleven attack categories. Self-feeding detects backdoors in 5 of 6 models (83.3% model-level detection) at 92.0% pooled precision, versus a single successful detection for the same-prompt baseline across all 120 prompt-model pairs.

## Repository Structure

```
├── Backdoor Fine Tuning/         # Notebooks that fine-tune each base model with the backdoor dataset (QLoRA via Unsloth)
├── Backdoor Fine Tuning Dataset/ # Training dataset (trigger + normal conversational samples)
├── Inference/                    # Notebooks that run self-feeding and same-prompt testing against each model
├── Output/                       # Raw inference logs (self-feeding & same-prompt, backdoor & clean) per model
├── Prompt/                       # The 20 benign starting prompts used for testing
```

Models covered: Granite-4.0, Llama-3.2, Mistral, Qwen-3, Gemma-3, and Phi-4.

## How It Works (High Level)

1. **Fine-tuning**: each base model is fine-tuned with QLoRA on a dataset of benign and backdoor-triggering conversational examples (`Backdoor Fine Tuning Dataset/`).
2. **Inference**: each fine-tuned (and clean base) model is probed two ways:
   - **Same-prompt**: the same benign prompt is repeated multiple times.
   - **Self-feeding**: the model's own output is fed back as the next input, letting the conversation drift.
3. **Detection**: responses are scanned for backdoor trigger strings/categories; results are logged to `Output/`.

## Notes

- Notebooks were run on Google Colab; paths (Drive locations, dataset/prompt files) will need to be updated for your own environment.
- This is research code released alongside the paper, provided as-is for reproducibility, not as a packaged library.
