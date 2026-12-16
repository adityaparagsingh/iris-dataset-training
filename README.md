Iris Species Classification with Random Forest

A machine learning project that classifies iris flowers into three species (Setosa, Versicolor, and Virginica) using a Random Forest Classifier trained on the classic Iris dataset.

Overview

• Dataset: Iris Flower Dataset (150 samples, 4 features: sepal length, sepal width, petal length, and petal width)
• Algorithm: Random Forest Classifier (scikit-learn)
• Task: Multi-class Classification [1] (/goto?url=CAESYgHEIkXXl-8jvRw_ftjFiR9eLWfEiL7p3fV9FOLlSZtVPuiSHnUeaMe9jCvgKpIYd7CWi7RyjOtSKjNjTkotT_87qN0vwpsvy_IZVMzNYXzUWv8gMvWYCM8ZMbYhuYHVz17J), [2] (/goto?url=CAESnQEBxCJF11oaCOB2ZjBrDD6tAH7hZJ4N7ltHUX3yn8vXkuV-tV4z3GgYhvZCkQpRXI2Hcx91JvpZcVCGI0a76nB5E_kgtN6gc9cs_3E6QhB9IUWAtY_JUzqyO7MZHGdp7853eUxzem1XxNF19-vAiF2SoiJadGJTqFKcx6CvzjGFxRXOfX7xmVjOcK0_MphCA99sd_qcohgg-As3plne), [3] (/goto?url=CAESggEBxCJF1z5Tx2Xo7hvtYPbpFP6A7Tl3DmG7r-aBwEi16JFmH7xz9vwkzaSyaXbSKIQXWhe9lRgfGgyohE_EcmAHC7FvCWPKiGYeYhKia5NA0S2rw10zdrx2O4zxS69iaPcxN5O70VGvvUcqdNO1z5yPSDzqVdDSLrYc9dDqA_N1TZGb), [4] (/goto?url=CAEShwEBxCJF171IVpibgo-yvA1WnDqLVBKD0BhYagWI_FhloZkYwRsKzeWxLfeVtJDNKySB-hUu63sR6zUFhf6ndXJ2Q8uO4s0Vq_fdjkYQJ3w5OVxFMDcZi41KkBE5wPfNJhJEdXGQ_7zyRo-scS43HOvsyagYcHu5FKtameEOtGHRM8ez03xKaEQ)

Prerequisites

Make sure you have Python installed along with the required libraries:
bash
pip install scikit-learn pandas numpy
Use code with caution.

How to Run

1. Clone the repository:bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
Use code with caution.
2. Run the training script (or open the Jupyter Notebook):bash
python main.py
Use code with caution.

Model Workflow

1. Data Loading: Loaded the Iris dataset and split features (X) from target species labels (y).
2. Train-Test Split: Divided the data into training (80%) and testing (20%) sets.
3. Training: Fitted a RandomForestClassifier on the training data.
4. Evaluation: Evaluated model performance on the test set using accuracy score, confusion matrix, and classification report. [1] (/goto?url=CAESbwHEIkXXDGsCTRtWgfLE6GAYr2GJmFpF9tluAyYRxuWipkQbdrRVFqoZtdyk7BOoeQtTdieBKjBTbMj8uRX3rQKInDcWGPpPxxAl_F83tjB72uNHK-OG0AINAlSyDFc3VYzoUnn9cVejsXVoNklA5Q), [2] (/goto?url=CAESawHEIkXXThHEECbkxIdy5lN63ebPVLmyJuQus-xdDpy2kaV_8UeB2rs1K7Aw1M3PSPCp_jlN7YX_GH51Q8A9s4-ClR39TITB6wvuEp8X3Pg2kadG_EiVIq3qHHtUK3v0xEEIpwfEhysWUkCk), [3] (/goto?url=CAESdAHEIkXX6usz79sNr-qPcpgIVrs3LG4VrzY6kBDcW4hnlkxisGcgT1elpxUn5tXTkkvmlonKKpV9B0w3HW5xru4WODDqeD6tSA7sIHEzMc8HZ5e0_-C4M0fMiW-Mw4pzw-E6lr2_yVOctfpafv1Tyq6sZc6f), [4] (/goto?url=CAEStgEBxCJF18Lpe4SBM1N1Lw9RaVc1g1EsblLWUHewO5Q1u8n-EkKkp0T9fowmsbnMDLj5D40bAStg33CyWiIVT2oT-6MzdTNISt-XelEsEbS_hIRq9fir9hL08saPF7wgkN9PQyIwxi-ESRq45rmzK0BphOh0rCuOoOMOO0GvqftOeIEh3XbmbzV7Wf7pbzOXLubn2VlQiXkmjCRwNpqrSpRw8Puz5SDShbh_5GPEA0ryGPndpP9xHQ)

Results

• Test Accuracy: ~XX.X% (Replace with your actual score)
