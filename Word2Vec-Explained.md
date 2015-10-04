**1. Explaination of Word2Vec:**  
The Word2Vec class initially defines many parameters, i.e. word vector size, contextual words window size, number of iterations etc. There are two models defined in Word2Vec class: continuous bag-of-words model and skip-gram model. If continuous bag-of-words model is used, bagOfWords() will be called during the training, otherwise calls SkipGram().   
In the train() function, there are two kinds of optimizers to choose: NegativeSampling and HierarchicalSoftmax. For the negative sampling, the default sampling size is 5. If NegativeSampling optimizer is used, vocal and size parameters are passed to the NegativeSampling class. Huge array called "dist_table" is allocated to hold all the words of vocal. The array is initially populated according to the word count ratio (count^0.75)/Sum(all word count).   

**2. Training (bagOfWords and SkipGram)**   
During the training bagOfWords() or SkipGram() will be called depending on the cbow parameters.   
For the bagOfWords() function using NegativeSampling
