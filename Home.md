# Word Embedding Benchmark 
## Background 
These days, there is high intention to combine machine learning methods with NLP application. One of the first steps in many solutions is to convert words to vectors. One of the trivial solutions is to use one-hot vectors. Word Embedding methods will use various techniques to convert such long vectors in lower dimensions. 
In this project we are trying to build an standard benchmark for this task, focusing on Persian language. There are many methods out there and they are quiet sensitive to parameters. For anyone how wants to work in this area having a benchmark is very important. 
### Literature Review 
One of first attempts to perform dimensionality reduction was [Latent Semantic Analysis](https://en.wikipedia.org/wiki/Latent_semantic_analysis).   After that in recent yeard (2013 onward) new embedding methods has been introduced and are used.  Here we list the most famous methods that are widely used in NLP field. 
#### Word2Vec
This is the most well-known method in Word Embedding and widely used. It is  based on list of articles by Mikolov et al. Which is well accepted in the community. It comes in two models:
* Skip-Gram with Negative Sampling (SGNS) 
* Continouous Bag of Words (CBOW) 
You can find very good resources to know about the method here: 
* [Beginner Introduction to Word Embedding](https://skymind.ai/wiki/word2vec)
* [Tensor Flow Description of Word2Vec](https://www.tensorflow.org/tutorials/representation/word2vec)
* [Mikolov article on Skip-Gram](https://papers.nips.cc/paper/5021-distributed-representations-of-words-and-phrases-and-their-compositionality.pdf)
* [Mikolov article on CBOW](https://arxiv.org/pdf/1301.3781.pdf)

#### Glove 
Glove method, does not use the neural network architecture. Instead it defines an objective function that must be minimized and use normal optimization methods to minimize the objective function. This is also one of the most widely used methods: 
* [Glove main article](https://nlp.stanford.edu/pubs/glove.pd)


#### FastText 

#### Elmo 


