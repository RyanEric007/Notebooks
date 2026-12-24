# Local AI notebooks

### [Chat with a local model in LM Studio](LM_Studio_Notebook.ipynb)

This Python notebook walks through a local chat session one cell at a time. It lists downloaded models, loads a model by its key, starts a chat, and defines a cleanup function.

## Before you run it

1. Open LM Studio and download a model that fits your machine.
2. Open the notebook in Jupyter or VS Code with the `lmstudio` Python package installed in your kernel.
3. Run the first two cells and copy the key for your downloaded model into `MODEL_KEY` before running the model-loading cell.

When you’re finished, run the cell that defines `unload_llm()` and call it to release the model.
