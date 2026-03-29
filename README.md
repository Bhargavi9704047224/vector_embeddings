#  Word Embeddings using Word2Vec

## Overview

This project demonstrates how natural language text can be converted into numerical vectors using the Word2Vec model. These vectors capture semantic meaning and relationships between words, enabling machines to understand and process human language.

##  Features

* Convert words into 300-dimensional vectors
* Compute similarity between words
* Find related words using pretrained embeddings
* Perform vector arithmetic to understand relationships
* Demonstrate semantic understanding of language

## Technologies Used

* Python
* Gensim
* NumPy


##  Concepts Covered

### Word Embeddings

Each word is represented as a dense numerical vector. Words with similar meanings have similar vector representations.

### Semantic Similarity

We measure similarity between words using **cosine similarity**:

* High similarity → similar meaning
* Low similarity → unrelated words

###  Word Analogies

The model can solve relationships using vector arithmetic:

king - man + woman ≈ queen

### Vector Arithmetic

We analyze relationships such as:

* man vs woman
* male vs female

By comparing vector differences and distances.

## Example Code

```python
from gensim.models import KeyedVectors

model = KeyedVectors.load_word2vec_format('model.bin', binary=True)

# Similarity
print(model.similarity('king', 'queen'))

# Most similar words
print(model.most_similar('tower'))

# Analogy
print(model.most_similar(positive=['king','woman'], negative=['man']))

## Example Output

* Similarity("king", "queen") → High
* Similarity("paper", "water") → Low
* king - man + woman → queen

##  Limitations

* Works only at word level
* Cannot understand context (same word, different meanings)
* Not suitable for complex sentence-level tasks


## Future Improvements

* Implement sentence embeddings
* Build semantic search system
* Use vector databases like FAISS
* Develop real-world applications like resume analyzer

##  Conclusion

This project provides a strong foundation in understanding how machines interpret language using embeddings. It is a key step toward building advanced AI systems such as chatbots, recommendation systems, and intelligent search engines.

---
