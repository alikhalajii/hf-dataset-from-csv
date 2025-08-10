# Build Hugging Face Dataset from CSV

This repository contains a Jupyter notebook that demonstrates how to convert a local CSV file into a Hugging Face dataset and upload it to the 🤗 Hugging Face Hub.

## 📘 What this notebook does

- Loads a CSV file into a `Hugging Face Dataset`
- Optionally infers feature types
- Authenticates with the Hugging Face Hub
- Pushes the dataset to your dataset repository on Hugging Face
- Helps extract dataset metadata to create a proper README.md file

## 🚀 How to get started

1. **Clone this repo**:
   ```bash
   git clone https://github.com/your-username/build_hf_dataset_from_csv.git
   cd build_hf_dataset_from_csv
   ```

2. **Install requirements**
   ```bash
    python -m venv .venv && source .venv/bin/activate
    pip install -r requirements.txt
   ```

3. **Launch the notebook**
    ```bash
    jupyter notebook build_hf_dataset_from_csv.ipynb
    ```

##  License

This project is licensed under the [MIT License](./LICENSE).

