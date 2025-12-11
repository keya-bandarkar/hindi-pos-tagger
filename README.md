# Hindi POS Tagger using Conditional Random Fields (CRF)

This project implements a **Hindi Part-of-Speech Tagger** using **Conditional Random Fields (CRF)**.  
It trains on the Hindi UD Treebank (HDTB) in CoNLL-U format and achieves **~96.27% token-level accuracy**.  
Designed to run easily in Kaggle, Google Colab, or local Jupyter Notebook environments.

---

## 🚀 Features

- ✔ CRF-based sequence labeling with contextual features  
- ✔ Trains on CoNLL-U formatted Hindi UD dataset  
- ✔ **96%+ accuracy** on large Hindi corpus  
- ✔ Predict POS tags for any custom Hindi sentence  
- ✔ Clean, reproducible project structure  

---

## 📁 Project Structure

    Hindi-POS-Tagger/
    │── data/                     
    │── notebooks/               
    │   └── hindi-pos-tagger.ipynb
    │── model/                     
    │   └── hindi_pos_crf.pkl
    │── requirements.txt           
    │── README.md                  
---

## 📥 Dataset (Not Included)

This project uses the **Hindi Universal Dependencies Treebank (HDTB)**.

It is **not included** in the repository due to licensing and file size constraints.

Download it from the UD website:  
https://universaldependencies.org/treebanks/hi_hdtb/index.html

Required files (download and place inside the `data/` folder):

    hi_hdtb-ud-train.conllu
    hi_hdtb-ud-dev.conllu
    hi_hdtb-ud-test.conllu

Place all files inside:

    data/

---

## 🧠 How the Model Works

1) **CoNLL-U Parsing**  
   Each `.conllu` file is parsed into lists of `(word, POS_tag)` pairs:

        [('रामायण', 'NNPC'), ('काल', 'NNP'), ('में', 'PSP'), ...]

2) **Feature Engineering**  
   Each token uses:
   - lowercase form  
   - suffix2, suffix3  
   - isdigit(), istitle(), isupper()  
   - previous & next word  
   - BOS/EOS markers  

3) **CRF Training**  
   Parameters:

        algorithm: lbfgs
        c1: 0.1
        c2: 0.1
        max_iterations: 100
        all_possible_transitions: True

4) **Evaluation**  
   Notebook prints:
   - Token-level accuracy  
   - Full precision / recall / F1 report  
   - Label distribution comparison  

5) **Model Saving**  

        model/hindi_pos_crf.pkl

---

## 📊 Results

- **Token-Level Accuracy:** 0.9627

High-performing tags include:  
NN, PSP, VM, JJ, VAUX  
Rare tags (INJ, QFC, RBC) show lower performance due to very few samples.

---

## ⚙️ Installation

1. Clone the repository:

        git clone https://github.com/keya-bandarkar/hindi-pos-tagger.git
        cd hindi-pos-tagger

2. Create a virtual environment:

        python -m venv venv

3. Activate the environment (Windows):

        venv\Scripts\activate

4. Install dependencies:

        pip install -r requirements.txt

---

## ▶️ Running the Notebook

1. Start Jupyter Notebook:

        jupyter notebook

2. Open:

        notebooks/hindi-pos-tagger.ipynb

The notebook will:
- Load `.conllu` files from `data/`
- Prepare training & evaluation sets
- Train the CRF model
- Print accuracy and classification report
- Save the trained model into `/model`

---

## 🧪 Example Inference

After loading the trained model:

        crf = joblib.load("model/hindi_pos_crf.pkl")

Inference:

        pos_tag_hindi_sentence("मुझे भारत जाना पसंद है")

Output:

        [('मुझे', 'PRP'),
         ('भारत', 'NNP'),
         ('जाना', 'VM'),
         ('पसंद', 'JJ'),
         ('है', 'VM')]

---

## 📌 Future Enhancements

- Add Gradio UI for live POS tagging  
- Build a BiLSTM-CRF deep learning variant  
- Extend project to Hindi NER (Named Entity Recognition)  
- Improve rare-tag handling using embeddings (IndicBERT)

---

## 👩‍💻 Author

**Keya Bandarkar**  
B.Tech — Artificial Intelligence & Data Science  
GitHub: https://github.com/keya-bandarkar

---

## 📄 License

This project is licensed under the **MIT License**.
