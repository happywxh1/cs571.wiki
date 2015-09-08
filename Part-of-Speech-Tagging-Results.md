1. Perceptron vs. AdaGrad
2. Averaging vs. non-averaging
   AdaGrad method without averaging: final evaluation score 95.34, the score keeps increasing step by step
   AdaGrad method with averaging: final evaluation score 93.86; the score doesn't keep increasing, oscillate around 94.00, doesn't increase much 
   Perceptron non-averaging: final evaluation score 94.22; the score doesn't keep increasing
   Perceptron averaging: final evaluation score 94.99; the score doesn't keep increasing
3. L2-regularization
   I wrote the L2-regularization code. 
   The difference is that for L2-regularization, the loss function is 2-norm of the difference vector. Therefore, the loss function is quite similar to the lease squares loss function L=(w^T*x -y)^2, delta(L)=2*(w^Tx-y)*x
   with non-averaging: the results is not as good as Perceptron or AdaGrad, the final score is 93.00
   with averaging: still doesn't improve much, the final score is 93.03
