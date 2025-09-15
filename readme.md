## My Details
Name - Jatin Raj Singh 
roll no - ch23b017
DEPT. - Chemical Engineering
College - IIT Madras

![alt text](image.png)

# Email Summarizer — Fine-Tuned LLM (LoRA)

Turn raw emails into short, human-readable summaries.  
This repo contains a notebook that fine-tunes a small instruction model (**Qwen2.5-3B-Instruct** by default) using **LoRA** on a dataset of emails. The dataset is plain JSON with fields like `subject`, `from`, `date`, `body_text`, and a 1–2 sentence `summary`.

> ✅ Designed to run end-to-end on **Kaggle** or **Colab** with a single T4 GPU.

---

## 📁 What’s in this repo

- `email_summarizer_finetune.ipynb` — the main notebook
- `data/`
  - `j_with_summaries.json` — your dataset (JSON array of emails)
- `outputs/` (created by the notebook)
  - `baseline_val_predictions.jsonl` — zero-shot predictions before fine-tuning  
  - `lora_adapter/` — trained LoRA adapters  
  - `finetuned_val_predictions.jsonl` — predictions after fine-tuning  
  - `merged/` (optional) — base model merged with LoRA for single-file inference

> If you’re exporting from Kaggle, download the artifacts and commit them to this repo.

---

## 🧠 Task & model choice

**Task:** Summarize each email in **one or two natural sentences**  
Example: “Informals Club is holding emcee auditions on 13–14 September, 7–9 PM, at Quark. (Form and WhatsApp links included.)”

**Default base model:** `Qwen/Qwen2.5-3B-Instruct`
- Small enough for a single T4 (16GB)
- Good instruction following
- Works well with LoRA SFT

**Alternatives:** `mistralai/Mistral-7B-Instruct-v0.3` (more VRAM) or `meta-llama/Meta-Llama-3-8B-Instruct` (more VRAM).

---

## 🗂️ Dataset format

A single JSON array. Each object is one email:

```json
[
  {
    "id": "row-1757676536936-0",
    "subject": "[Students Announce] [CULTURAL] Freshie Night Emcee Auditions | 13th and 14th September | Informals Club",
    "from": "Informals IITM <informals@smail.iitm.ac.in>",
    "date": "Sep 12, 2025, 4:48 PM",
    "body_text": "…raw email body…",
    "summary": "The Informals Club is holding emcee auditions on September 13–14 from 7–9 PM at Quark. (Form and WhatsApp links included.)"
  }
]
