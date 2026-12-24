# Diagnostic Agent for Paediatric Appendicitis

## Notebooks

| Notebook | Detail |
|---|---|
| 01_clean_and_split | Matches the columns of the two hospitals, corrects wrong values and splits the children into practice, setting, first test (Regensburg) and final test (Düsseldorf) sets |
| 02_diagnostic_agent | The diagnoser (Qwen3.5-4B or MedGemma-2-E4B) asks for tests and gives a diagnosis, a confidence score and its evidence |
| 03_five_questions | The verifier answers five questions about the evidence without seeing the diagnosis |
| 04_pathway_step | Counting rule, missing-test rule and NHS pathway step, giving the final recommendation |
| 05_direct_review |  The verifier reads the decision and gives a concern score with a reason |
| 06_comparison_models | Always appendicitis, random forest, gradient boosting and evidence sufficiency |
| 07_results | Compares the saved runs with the labels and gives the result tables |


## Data

Put the two public datasets here:

- `data/regensburg/uci_938_data.csv`: Regensburg paediatric appendicitis data, UCI Machine Learning Repository, dataset 938
- `data/dusseldorf/app_data_ext.csv`: Düsseldorf external data, GitHub repository i6092467/pediatric-appendicitis-ml-ext

Notebook 01 checks both files with a SHA-256 checksum before use.

## Models and hardware

The models run locally with [Ollama](https://ollama.com):

- `qwen3.5:4b-q4_K_M`
- `medgemma2:e4b-q4_K_M`

Energy is read from the energy counter of an NVIDIA graphics card through NVML, so notebooks 02 to 06 need an NVIDIA card. 

## Environment

Create and activate the environment with conda:

```
conda env create -f environment.yml
conda activate diagnostic-agent-for-appendicitis
```

It installs Python 3.12 with pandas, numpy, scikit-learn and Jupyter. Ollama is installed separately.

