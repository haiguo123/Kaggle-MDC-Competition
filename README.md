# Kaggle MDC Competition Solution (Top 5%) 🏆
The Kaggle MDC Competition aims to build an automated system that reads academic essays and identifies **dataset citations**: for each referenced dataset source, the system needs to detect the citation and determine whether it is a **primary** reference (original dataset/source) or a **secondary** reference (a dataset mention via another paper/source).

This repository contains my solution for the Kaggle MDC Competition (https://www.kaggle.com/code/hguo5uwedu/hg-mdc), achieving a **Top 5%** ranking on the leaderboard:
- Parsed and normalized 2K+ academic PDFs by layout-aware text extraction and section boundary detection with PyMuPDF, delivering standardized datasets leveraging Pandas and Polars.
- Extracted dataset identifiers via regex and filtered candidates using Qwen 2.5 via vLLM with multiple-choice logits, prompt engineering, and threshold tuning.
- Cutting down manual annotation by 80% with reproducible pipeline for scalable data monitoring.

The solution is built around an end-to-end document understanding pipeline, including **PDF parsing, NLP-based text extraction, LLM-based inference with vLLM, and constrained decoding with logits processors** to produce structured predictions for submission.

## Key Features

- End-to-end pipeline for processing PDF documents
- Fast inference using vLLM
- Constrained decoding with logits-processor-zoo to improve output quality
- Kaggle-ready environment setup and submission workflow
- Reproducible and competition-oriented engineering setup

## Tech Stack

- Python  
- polars / numpy  
- PyMuPDF (PDF parsing)
- Regular expressions
- vLLM (high-performance LLM inference)  
- logits-processor-zoo (output constraints)  
- Kaggle environment utilities  

## Pipeline Overview

1. Environment Setup  
   The notebook installs and configures required packages (vLLM, PyMuPDF, logits-processor-zoo, etc.) and prepares the Kaggle runtime environment.

2. PDF to Text  
   - Load PDF files from Kaggle input directories  
   - Convert PDFs to plain text using PyMuPDF  
   - Cache and reuse processed files to avoid redundant computation  

3. Inference with LLM (vLLM)  
   - Load the target LLM using vLLM for fast batched inference  
   - Construct prompts from extracted document text  
   - Apply logits processors to constrain model outputs and improve format consistency  

4. Post-processing  
   - Parse and clean model outputs  
   - Convert raw generations into structured predictions required by the competition  

5. Submission  
   - Generate the final submission file in Kaggle-compatible format  
   - Validate basic schema and upload to Kaggle  

## How to Run

1. Open the Kaggle notebook:
   - Upload `hg-mdc.ipynb` to Kaggle or open it directly in the Kaggle environment.

2. Run all cells in order:
   - The notebook handles environment setup, PDF processing, inference, and submission generation.

3. Submit:
   - The generated submission file can be uploaded directly to the Kaggle MDC competition page.

4. You can also run it directly in Kaggle at: https://www.kaggle.com/code/hguo5uwedu/hg-mdc

## Reproducibility

- The pipeline is designed to be reproducible in the Kaggle runtime.  
- Logging utilities and deterministic steps are used where possible.  
- Intermediate artifacts (extracted text) can be cached to speed up iteration.

## Results

- Achieved **Top 5%** ranking on the Kaggle MDC Competition leaderboard.  
- The combination of constrained decoding and fast LLM inference provides stable and high-quality predictions.

## Notes

- This repository focuses on practical competition engineering rather than building a generic library.  
- Some parts of the pipeline (prompts, constraints, post-processing) are tailored specifically to the MDC competition format.  
- The code is optimized for Kaggle execution and may require minor path adjustments when running locally.

## License

This project is released under the MIT License.
