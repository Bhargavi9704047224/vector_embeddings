# 🧠 Text Representation using Word2Vec, Sentence Embeddings, and Doc2Vec

## 📌 Overview

This project demonstrates different techniques to convert text into numerical vector representations. It covers three major approaches:

* Word-level embeddings using Word2Vec
* Sentence-level embeddings using averaging (Sent2Vec approach)
* Document-level embeddings using Doc2Vec

The goal is to understand how machines interpret text at different levels and compare their effectiveness in semantic similarity tasks.

---

## 🚀 Features

* Generate word embeddings using pretrained Word2Vec
* Create sentence embeddings by averaging word vectors
* Train Doc2Vec model for document embeddings
* Compute similarity between text inputs
* Build a simple semantic search system
* Compare performance of different embedding techniques

---

## 🛠️ Technologies Used

* Python
* Gensim
* NumPy

---

## 🧠 Concepts Covered

### 🔹 1. Word Embeddings (Word2Vec)

Each word is represented as a vector in high-dimensional space.

Example:

* "king" → vector
* "queen" → similar vector

✔ Captures word-level relationships
❌ Cannot understand full sentence meaning

---

### 🔹 2. Sentence Embeddings (Sent2Vec - Averaging Method)

Sentence embeddings are created by averaging the vectors of individual words.

Example:
"I love AI" = average(word vectors)

✔ Simple and fast
❌ Loses word order and deep context

---

### 🔹 3. Document Embeddings (Doc2Vec)

Doc2Vec generates a unique vector for each document.

✔ Captures overall meaning of text
✔ Better than averaging
❌ Requires training

---

## ⚙️ Workflow

1. Load pretrained Word2Vec model
2. Convert words into vectors
3. Build sentence embeddings using averaging
4. Train Doc2Vec model on dataset
5. Convert query into vector
6. Compute cosine similarity
7. Retrieve most relevant text

---

## 📊 Example

### Input Query:

Machine learning

### Output:

Machine learning is powerful

---

## 🔍 Similarity Measurement

We use **cosine similarity** to compare vectors:

* Value close to 1 → highly similar
* Value close to 0 → unrelated

---

## 📈 Comparison of Methods

| Method         | Level    | Accuracy    | Context Understanding |
| -------------- | -------- | ----------- | --------------------- |
| Word2Vec       | Word     | Low         | ❌ No                  |
| Sent2Vec (Avg) | Sentence | Medium      | ⚠️ Limited            |
| Doc2Vec        | Document | Medium-High | ✅ Better              |

---

## ⚠️ Limitations

* Word2Vec lacks context awareness
* Sentence averaging ignores word order
* Doc2Vec requires training and tuning
* Not as powerful as transformer-based embeddings

---

## 🔮 Future Improvements

* Use transformer-based sentence embeddings
* Implement vector databases like FAISS
* Build real-world applications such as:

  * Resume analyzer
  * Chatbot
  * Document search system

---

## 🎯 Conclusion

This project provides a comparative understanding of different embedding techniques and their role in natural language processing. It forms a strong foundation for building advanced AI systems like semantic search engines and intelligent assistants.

---
