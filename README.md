# Local AI with LM Studio

[Open the Python notebook](LM_Studio_Notebook.ipynb)

This five-cell walkthrough starts with the models already downloaded on your computer and ends with a local chat request and a cleanup helper.

## Run the notebook

Open LM Studio and download a model that fits your machine. Open the notebook in Jupyter or VS Code and select a Python kernel with the `lmstudio` package installed.

| Cells | What to do |
| --- | --- |
| 1–2 | Import the SDK and list downloaded models. If the list is empty, check LM Studio before continuing. |
| 3 | Replace the sample `MODEL_KEY` with a key from your list and run the cell. |
| 4 | Run the chat example. Change the prompt and rerun the cell to compare responses. |
| 5 | Define the cleanup helper. Call `unload_llm()` in a new cell when finished. |

The helper deletes the notebook's Python reference and requests garbage collection. Check LM Studio separately to see whether the model is still loaded.
