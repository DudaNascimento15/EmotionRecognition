# Speech Emotion Recognition (SER) - End-to-End Pipeline 🎙️

This repository contains the Jupyter Notebook for an end-to-end Machine Learning project focused on classifying 8 human emotions through voice. The primary goal was to handle real-world challenges like imbalanced datasets and push the final model into a production environment.

## 🚀 Project Overview

*   **Feature Engineering:** Translated audio waves into dense numerical attributes by extracting Mel-frequency cepstral coefficients (MFCCs) using Python's `librosa` library.
*   **Modeling & Validation:** Optimized the model for **F1-Macro** to properly handle class imbalance, a critical step for real-world risk and data modeling. The final **Random Forest** model achieved **~88% Accuracy** and **~89% F1-Macro**.
*   **Key Insights:** Confusion Matrix analysis revealed a strong acoustic overlap between disgust, neutrality, and sadness. Empirically, the model showed more difficulty in predicting emotions in male voices.
*   **Deployment:** Packaged the solution into an interactive web application using **Gradio**, currently deployed and hosted on **Hugging Face**.

## 🔗 Live Demo & Links
*   **Interactive App (Hugging Face):** [Insert Link Here]
*   **Dataset (Kaggle):** [Insert Link Here]
