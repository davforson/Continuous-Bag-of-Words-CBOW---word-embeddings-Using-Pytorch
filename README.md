# cbow_word_embeddings_pytorch.ipynb

This repository implements a **Continuous Bag-of-Words (CBOW)** model **from scratch in PyTorch** to learn word embeddings from Shakespeare’s works. The embeddings capture semantic relationships between words and are visualized in 2D using PCA.

---

## 🔹 Motivation
Word embeddings are a core concept in Natural Language Processing (NLP). They allow words to be represented as dense vectors that capture semantic meaning. This project demonstrates how to:
- Implement a CBOW model in PyTorch
- Train embeddings on real text data
- Explore word similarities
- Visualize embeddings in 2D space

---

## 🔹 Dataset
The dataset consists of Shakespeare’s works, sourced from [Project Gutenberg](https://www.gutenberg.org/). It is included here as `shakespeare.txt`.

Preprocessing steps:
- Tokenization
- Vocabulary building
- Mapping words to indices
- Creating CBOW training pairs (context → target)

---

## 🔹 Methodology
- **Model**: CBOW (Continuous Bag-of-Words) implemented from scratch in PyTorch
- **Hyperparameters**:
  - Embedding dimension = 50
  - Context window size = 2
  - Learning rate = 0.03
  - Epochs = 150
- **Loss Function**: Cross-entropy loss
- **Optimizer**: SGD

---

## 🔹 Results
- Semantically similar words cluster together in embedding space.
- Example nearest neighbors:
  ```text
  Most similar to 'king': queen
  Most similar to 'wolf': dog
  ```

- Visualization with PCA shows clear clusters (royalty terms, emotions, names of characters, etc.).

![Example Visualization](example.png)

---

## 🔹 How to Run
```bash
# Clone the repository
git clone <repo_url>
cd cbow-word-embeddings

# Install dependencies
pip install -r requirements.txt

# Run Jupyter Notebook
jupyter notebook cbow_word_embeddings_pytorch.ipynb
```

---

## 🔹 Requirements
The main dependencies are listed in `requirements.txt`:

```
torch
matplotlib
scikit-learn
jupyter
```

Install them with:
pip install -r requirements.txt

```

---


## 🔹 Skills Demonstrated
- NLP fundamentals: word embeddings
- Deep learning with PyTorch (custom model, training loop)
- Data preprocessing for language modeling
- Visualization and interpretation of embeddings

- Reproducible experiment setup


---

## 🔹 License
This project is released under the MIT License. See the [LICENSE](LICENSE) file for details.

