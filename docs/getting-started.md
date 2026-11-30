# Getting started

Every lab in this course runs on a CPU. You don't need a GPU, an API key or a model download.

## Google Colab

1. Open a lab with its "Open in Colab" badge in the [main README](../README.md#open-the-labs-in-colab). If the badge shows an error, download the `.ipynb` file from GitHub and upload it in Colab with File, Upload notebook.
2. Leave the runtime on CPU. A GPU won't make these notebooks faster.
3. Run the cells in order, from the top. If Colab disconnects, run it again from the top, because later cells use variables that earlier cells set.

## On your own machine

You need Python 3.10 or later with NumPy, Matplotlib and SciPy (1.9 or later, for `scipy.optimize.milp` in the Week 11 lab), plus Jupyter.

```
python -m venv .venv
source .venv/bin/activate        # on Windows: .venv\Scripts\activate
pip install numpy matplotlib "scipy>=1.9" jupyterlab
jupyter lab
```

Then open the notebook and run all cells.

## Troubleshooting

- **`ImportError: cannot import name 'milp'`.** Your SciPy is older than 1.9. Run `pip install -U scipy` and restart the kernel.
- **Plots don't show.** Add `%matplotlib inline` at the top and run the notebook again.
- **A number differs slightly from the saved output.** Some labs use random draws with a fixed seed. Running cells out of order changes the draws. Restart the kernel and run from the top.

If something else fails, open an issue with the notebook name, the cell and the full error text.
