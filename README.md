# NanoGPT from Scratch 🚀

A clean, educational re-implementation of GPT, following [Andrej Karpathy's "Let's build GPT: from scratch, in code, spelled out"](https://github.com/karpathy/nanogpt) tutorial.

This project implements a Transformer-based language model training pipeline, focusing on clarity and simplicity for educational purposes.

## 📂 Project Structure

- **`gpt_dev.ipynb`**: The core development notebook. Contains the entire pipeline:
  - Data downloading (TinyShakespeare)
  - Tokenization
  - Transformer model definition
  - Training loop and experimentation
- **`main.py`**: Entry point for future scripts (currently minimal).
- **`pyproject.toml`**: Project configuration and dependency management using `uv`.
- **`.python-version`**: Specifies the Python version used (3.12).

## 🛠️ Setup & Installation

This project uses [uv](https://github.com/astral-sh/uv) for fast Python package management.

1.  **Install `uv`** (if not already installed):
    ```bash
    curl -LsSf https://astral.sh/uv/install.sh | sh
    ```

2.  **Sync Dependencies**:
    Create the virtual environment and install required packages:
    ```bash
    uv sync
    ```

3.  **Activate Environment** (Optional but recommended):
    ```bash
    source .venv/bin/activate
    ```

## 🚀 Usage

### Running the Notebook
The primary development happens in the Jupyter notebook. To run it:

1.  Open `gpt_dev.ipynb` in VS Code, JupyterLab, or Colab.
2.  Select the Python kernel from the `.venv` directory (if local) or the installed environment.
3.  Run the cells to download data, train the model, and generate text.

### Dependencies
Required packages are specified in `pyproject.toml`:
- `torch`: PyTorch for deep learning.
- `numpy`: Numerical computing.
- (And standard notebook utilities).

## 🤝 Contributing
Feel free to open issues or submit PRs if you find bugs or have suggestions for improvements.

## 📜 License
MIT License. Based on the original nanogpt repository by Andrej Karpathy.
