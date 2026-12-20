# PDF RAG Q&A Notebook

This notebook builds a retrieval-augmented generation (RAG) workflow for asking questions about PDF documents. It loads one or more PDFs, splits their text into chunks, stores embeddings in a FAISS vector index, and uses an Azure OpenAI-compatible chat model to answer questions with source excerpts.

## Requirements

- Python with Jupyter support
- An Azure OpenAI-compatible endpoint, API key, and access to the configured embedding and chat models
- The packages listed in the notebook’s installation cell, plus `python-dotenv` if needed by your environment

## Configuration

Set these environment variables before starting Jupyter:

```text
AZURE_OPENAI_API_KEY=your-api-key
BASE_URL=https://your-resource.openai.azure.com/openai/v1
```

Keep your API key private and do not commit it to source control. The notebook reads `AZURE_OPENAI_API_KEY` and `BASE_URL` from the process environment. If you prefer a `.env` file, call `load_dotenv()` in the configuration cell before reading the variables; the current cell references the function without calling it.

The notebook uses `text-embedding-3-small` for embeddings and `gpt-5-mini` for answers. Confirm these model names are available through your endpoint.

## Run the Notebook

1. Open `PDF_RAG.ipynb` in Jupyter or VS Code.
2. Run the package installation and import cells.
3. Run the configuration cell after setting the environment variables.
4. In Step 4, enter a PDF path each time you are prompted. Enter the path directly, without quotes or backslashes to escape spaces. Press Enter on an empty prompt when you have added all PDFs.
5. Run the remaining cells in order. The notebook creates the FAISS index and prints the chunk count, average chunk length, and approximate average string-object memory size.
6. Enter questions when prompted. Each answer and its source excerpts are displayed before the next question. Type `done`, `escape`, or `esc` to finish.

The PDF paths must point to files accessible from the notebook’s Python environment. Average chunk length is measured in characters; the memory figure is an estimate for the text strings, not the total memory used by FAISS or the embeddings.
