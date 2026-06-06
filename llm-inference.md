# LLM-Based Inference

The final stage of GeoSEE is **LLM inference**, where the model predicts the target socio-economic indicators (GRDP, HER, ELP, Population, etc.) from the **natural-language paragraphs** produced in the previous step.

GeoSEE 2026 contains a unified inference entry point:

- `3 - inference.py` — compatibility script
- `geosee infer` — package CLI

The older country-specific/reference code is kept under `legacy_reference/` when
you need to compare behavior or recover old experiments.

---

## 1. How the Inference Script Works

The inference command accepts the following **arguments**:

- `--ccode` — country code override (KR, PRK, HU, PL, …)
- `--target-var` — the socio-economic indicator to predict
- `--model` — LLM name
- `--year` — year override
- `--paragraphs` — paragraph file generated from Step 2
- `--labels` — ground-truth statistics for evaluation
- `--output-dir` — output directory
- `--shots`, `--targets`, `--iter-num` — inference sampling/runtime controls

### **Output Files**

Running the script automatically generates:

- **COT logs** (chain-of-thought reasoning produced by the LLM)
- **Raw prediction results**
- **Evaluation plots**
- **A summary CSV** containing:
  - Spearman correlation  
  - Pearson correlation  
  - R²  
  - RMSE  
  - Mean metrics over multiple iterations

This allows you to benchmark LLM performance across different countries and indicators.

---

## 2. Running the Inference Script

You may run the script on any preferred LLM platform:

- **HuggingFace**  
- **Azure OpenAI**  
- **OpenAI API**

Just provide the correct API key and initialize the client in the code.

Example (schematic):

```bash
geosee --config config/local.ini infer \
  --ccode KOR_16 \
  --target-var GRDP \
  --model gpt-5-mini \
  --year 2021 \
  --paragraphs extracted_paragraphs/KOR_16_gpt-5-mini_GRDP_2021_paragraph_output.csv \
  --labels data/label/KOR_GRDP_2021.csv \
  --output-dir results_run/KOR_16_GRDP_2021_gpt-5-mini
```

The compatibility script uses the same defaults:

```bash
python "3 - inference.py"
```

---

## 3. Iterations (Default = 3)

Inference is repeated **multiple times** (default = 3 iterations) because:

- LLM results can vary between runs  
- Averaging yields more stable and reliable performance metrics

Each iteration produces its own set of predictions, and the summary file aggregates them.

---

## 4. How GeoSEE Handles Shots (Training Data)

GeoSEE uses a custom mixture of:

### **1. Ground-Truth Shots (Few-Shot Examples)**  
Randomly sampled from the actual ground-truth values.

- If you specify 5 shots:
  - One example is drawn from the top 0–20% range
  - One from 20–40%
  - …
  - This ensures coverage across the entire value distribution.

### **2. Pseudo Shots**  
Examples generated **during inference**:

- As inference proceeds, predicted values accumulate.
- Pseudo-shots are selected using the **same percentile-binning method**.
- This allows GeoSEE to adaptively refine predictions without strict training data.

### **How to Modify Shot Sampling**

- To change the **number of real shots**, simply adjust the `shot` argument.
- To change **pseudo-shot behavior**, you must manually modify:

  ```
  get_prompt_for_inference_in_context()
  ```

  This part of the code controls:
  - Number of pseudo-shots  
  - Sampling method  
  - Thresholds  
  - Distribution rules  

> ⚠️ This area still needs improvement and is not yet fully configurable.

---

## 5. Parallel Execution and Long Runtime

Inference can take a **long time**, especially:

- Using large models (e.g., LLaMA-70B, GPT-4, GeoChat, etc.)
- Running multiple iterations
- Running many ADM2 regions

Therefore:

### **Recommendation: Run inference in a `tmux` session**

This ensures:

- Long jobs continue running even if your SSH session disconnects  
- You can parallelize the process across multiple GPUs or servers  
- Each country / target variable can be run as a separate tmux window

Example workflow:

```bash
tmux new -s geosee_inference
geosee --config config/local.ini infer ...
```

Close terminal safely, reconnect later, and check progress with:

```bash
tmux attach -t geosee_inference
```

---

## Summary

| Component | Description |
|----------|-------------|
| Scripts | `3 - inference.py` or `geosee infer` |
| Inputs | country, target_var, paragraphs CSV, ground-truth CSV |
| Outputs | COT logs, predictions, plots, evaluation CSV |
| Iterations | Default: 3 (averaged metrics) |
| Shots | Ground-truth + pseudo-shots (adaptive) |
| Customization | Modify `shot` and pseudo-shot logic via `get_prompt_for_inference_in_context()` |
| Runtime | Long → strongly recommended to use **tmux** and parallel GPUs |

This inference step is the core of GeoSEE: combining all module outputs, natural-language descriptions, and the LLM to produce final socio-economic predictions.
