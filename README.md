# Context-Aware Sentiment Analysis with RoBERTa and BiLSTM

> A hybrid NLP project concept for classifying text sentiment with contextual language representations and sequence modeling.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Transformers-FFD21E?logo=huggingface&logoColor=black)
![Streamlit](https://img.shields.io/badge/Interface-Streamlit-FF4B4B?logo=streamlit&logoColor=white)

## Overview

The project combines contextual embeddings from RoBERTa with a bidirectional LSTM classifier. Its intended interface supports single-text predictions and batch predictions from a CSV file, with predicted labels and confidence scores.

## Project Status

- **Status:** Research and applied NLP prototype
- **Architecture:** RoBERTa contextual embeddings + BiLSTM classifier
- **Interface:** Streamlit single-text and batch workflows
- **Current focus:** Reproducible setup, model evaluation, and deployment documentation

## Model Flow

```text
Input text
    |
RoBERTa tokenizer and encoder
    |
Contextual token representations
    |
BiLSTM sequence layer
    |
Classification layer
    |
Sentiment label and confidence
```

The project description identifies SST-2 as the evaluation dataset. SST-2 uses positive and negative sentiment labels.

## Project Achievements

- Designed a hybrid NLP approach that combines transformer-based contextual representations with bidirectional sequence modeling.
- Defined a prediction workflow for both individual text inputs and CSV batch analysis.
- Documented the project goals and intended evaluation dataset. The repository does not include model weights or evaluation results, so no accuracy claim is made here.

## Technology

- Python
- PyTorch
- Hugging Face Transformers (RoBERTa)
- Streamlit
- NumPy, pandas, and scikit-learn

## Source and Demo Materials

The GitHub repository currently contains this project README rather than the application source, dependency manifest, or model weights. Therefore, installation and run commands cannot be verified from this repository.

- [Project archive and materials](https://drive.google.com/drive/folders/19Lum3trtvb9tdWr-A1zM2Ie2Jzs_5fRe?usp=sharing)
- [GitHub repository](https://github.com/kallaguntabalaji12/Context-Aware-Sentiment-Analysis-Using-RoBERTa-and-BiLSTM)

## Intended Use Cases

- Review and feedback analysis
- Social media text exploration
- Batch sentiment classification experiments
- Demonstrations of transformer and recurrent-model integration

## Author

[Balaji Kallagunta](https://github.com/kallaguntabalaji12) · [LinkedIn](https://www.linkedin.com/in/balajikallagunta4425/)
