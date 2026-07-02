# Quantization Benchmark

This project compares four quantization techniques:

- FP16
- INT8
- INT4
- NF4

## Metrics

- VRAM Usage
- Inference Latency
- Tokens per Second
- Perplexity
- Accuracy

## Folder Structure

- notebooks/ : Benchmark notebooks and analysis notebook
- results/ : CSV benchmark results

The analysis notebook automatically loads the CSV files and generates comparison graphs.


## Requirements

This project uses `meta-llama/Llama-3.2-3B-Instruct`.

To reproduce the experiments:

1. Create a Hugging Face account.
2. Request/accept access to the Llama 3.2 model.
3. Generate a Hugging Face access token.
4. In Google Colab, create a secret named `HF_TOKEN`.
5. Run the notebooks.
