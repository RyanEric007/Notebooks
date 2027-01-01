# Local AI with LM Studio

[Open the Python notebook](LM_Studio_Notebook.ipynb)

This five-cell walkthrough starts with the models already downloaded on your computer and ends with a local chat request and a cleanup helper.

## Before you start

Open LM Studio and download a model that fits your machine. Open the notebook in Jupyter or VS Code and select a Python kernel with the `lmstudio` package installed.

## Run the cells in order

| Cells | What to do |
| --- | --- |
| 1–2 | Import the SDK and list downloaded models. If the list is empty, check LM Studio before continuing. |
| 3 | Copy a key from cell 2 into `MODEL_KEY`, then run cell 3. The sample key only works if that model is installed. |
| 4 | Run the streaming chat example. Change the prompt and rerun the cell to compare responses. |
| 5 | Define the cleanup helper. Call `unload_llm()` in a new cell when finished. |

## After the chat

The helper deletes the notebook's Python reference and requests garbage collection. Check LM Studio separately to see whether the model is still loaded.
