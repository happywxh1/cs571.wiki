1. Results of various method:   
   AdaGrad method non-averaging: final evaluation score 95.34, the score keeps increasing step by step   
   AdaGrad method averaging: final evaluation score 93.86; the score doesn't keep increasing, oscillate around 94.00, doesn't increase much   
   Perceptron non-averaging: final evaluation score 94.22; the score doesn't keep increasing   
   Perceptron averaging: final evaluation score 94.99; the score doesn't keep increasing   

2. Perceptron vs. AdaGrad   
   From the results shown above, both perceptron and AdaGrad give quite good learning evaluation score, and the AdaGrad shows slightly better results.

3. Averaging vs. non-averaging   
   Usually, the averaging shows better results than non-averaging, especially the training set shows large noise. However, this is not always true, depending on the data set. For the training set data employed here, the non-averaging shows a little better learning results than averaging.

4. L2-regularization   
   I wrote the L2-regularization code.   
   The difference is that for L2-regularization, the loss function is 2-norm of the difference vector. Therefore, the loss function is quite similar to the lease squares loss function L=(w^T*x -y)^2, delta(L)=2*(w^Tx-y)*x  
   with non-averaging: the results is not as good as Perceptron or AdaGrad, the final score is 93.00   
   with averaging: still doesn't improve much, the final score is 93.03  
