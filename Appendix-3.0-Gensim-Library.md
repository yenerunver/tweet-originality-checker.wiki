[Topic Modelling for Humans](https://github.com/RaRe-Technologies/gensim)

Gensim is a Python library for topic modelling, document indexing and similarity retrieval with large corpora. Target audience is the natural language processing (NLP) and information retrieval (IR) community.

### Features
* All algorithms are memory-independent w.r.t. the corpus size (can process input larger than RAM, streamed, out-of-core),
* Intuitive interfaces
* * easy to plug in your own input corpus/datastream (trivial streaming API)
* * easy to extend with other Vector Space algorithms (trivial transformation API)
* Efficient multicore implementations of popular algorithms, such as online Latent Semantic Analysis (LSA/LSI/SVD), Latent * Dirichlet Allocation (LDA), Random Projections (RP), Hierarchical Dirichlet Process (HDP) or word2vec deep learning.
* Distributed computing: can run Latent Semantic Analysis and Latent Dirichlet Allocation on a cluster of computers.
* Extensive [documentation and Jupyter Notebook tutorials](https://github.com/RaRe-Technologies/gensim/#documentation).
If this feature list left you scratching your head, you can first read more about the [Vector Space Model](http://en.wikipedia.org/wiki/Vector_space_model) and [unsupervised document analysis](http://en.wikipedia.org/wiki/Latent_semantic_indexing) on Wikipedia.

1. [Word2Vec](Appendix-3.1-Word2Vec)
2. [Doc2Vec](Appendix-3.2-Doc2Vec)