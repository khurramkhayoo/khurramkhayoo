# Hi, I'm Khurram Shahzad

I work with text in Python: I clean it, classify it and find the topics hidden in it.

<p>
<a href="https://github.com/khurramkhayoo/text-mining-project">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/paper-map-dark.svg">
  <img src="images/paper-map-light.svg" alt="Map of 2,000 paper abstracts as coloured dots. Papers from the same research field mostly sit close together." width="100%">
</picture>
</a>
</p>

Each dot is one of 2,000 paper abstracts from my text mining project. A language model placed papers with similar text close together, without being told their field. The colours show the real fields.

## Featured project

### [Text mining on scientific abstracts](https://github.com/khurramkhayoo/text-mining-project)

How well can a computer recover the structure of science by reading only paper abstracts? This group project tests that on about 47,000 abstracts.

- **Predicting the field:** the best of 10 systems reaches a macro-F1 of 0.879 on 7 research fields, and 0.791 on 134 subfields.
- **Finding topics without labels:** we compared LDA, NMF and BERTopic. BERTopic matched the real fields best, and NMF gave the clearest topics.
- **Simple can win:** TF-IDF with a linear SVM beat sentence embeddings on this data.

## Tools I use

| For | Tools |
|---|---|
| **Language** | Python |
| **Data and charts** | pandas, NumPy, Matplotlib, Jupyter |
| **Machine learning** | scikit-learn |
| **Text** | NLTK, gensim, sentence-transformers, BERTopic |
