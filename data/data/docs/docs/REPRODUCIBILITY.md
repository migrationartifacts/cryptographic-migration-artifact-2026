
# Reproducibility

## Environment

The experiments use Python and the dependencies listed in `requirements.txt`.

Install them using:

```bash
pip install -r requirements.txt
```

## Experiments

The notebook contains the following experimental components:

1. Model validation using randomized and constructed test instances.
2. Synthetic graph scaling experiments.
3. Migration cost and exposure analysis.
4. Alibaba microservice call graph analysis.
5. Comparison against an atomic-cluster baseline.
6. Back-edge deletion experiments.

## Execution

Open `code/complete_experimental_code.ipynb` in Jupyter Notebook or Google Colab.

Execute the cells in order. Download and extract the Alibaba dataset before running the dataset-dependent experiments.

## Reproducibility Notes

Results may vary where randomized experiments are used. The notebook contains the configurations and procedures used for the reported experiments.
