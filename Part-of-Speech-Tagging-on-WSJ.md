**1. (Using default setting) AdaDelta: batch ratio = 0.1, average = false, learning rate = 0.01, decaying rate = 0.4, bias = 0.0**   
  # of ambiguity classes: 38207  
**a.** Training Set 0: # of instances: 912344;   # of labels : 45;   # of features : 275649  
Score keeps increasing for each iteration, final score: 97.19 (7 iterations totally)   
**b.** Training Set 1: # of instances: 912344;   # of labels : 45;   # of features : 276253  
Score keeps increasing for each iteration; final score=97.19  after two iterations
**c.** Training Set 2: # of instances: 912344;   # of labels : 45;   # of features : 276288  
Score keeps increasing for each iteration;final score=97.17 after two iterations   
**d.** Training Set 3: # of instances: 912344;   # of labels : 45;   # of features : 276324   
Score keeps increasing for each iteration; final score=97.19 after three iterations   
**Final Score = 97.19**   

**2. (Use different algorithm) AdaGrad: average = false, learning rate = 0.01, bias = 0.0**   
**a.** Training Set 0: # of instances: 912344;   # of labels : 45;   # of features : 275649  
Score keeps increasing for each iteration, final score: 97.05 after 8 iterations   
**b.** Training Set 1: # of instances: 912344;   # of labels : 45;   # of features : 276253  
Score keeps increasing for each iteration; final score=97.10 after 2 iterations   
**c.** Training Set 2: # of instances: 912344;   # of labels : 45;   # of features : 276288  
Score keeps increasing for each iteration; final score=97.10 after 3 iterations   
**d.** Training Set 3: # of instances: 912344;   # of labels : 45;   # of features : 276324   
Score keeps increasing for each iteration; final score=97.09 after 3 iterations   
**Final Score = 97.10**

**3. (Use different algorithm and different feature extractor) AdaGrad: average = false, learning rate = 0.01, bias = 0.0; Add feature "ID" and "deprel" respectively in the learning**   
The results is the same with the result of **step 2**  
**a.** Training Set 0: # of instances: 912344;   # of labels : 45;   # of features : 275649  
Score keeps increasing for each iteration, final score: 97.05 after 8 iterations   
**b.** Training Set 1: # of instances: 912344;   # of labels : 45;   # of features : 276253  
Score keeps increasing for each iteration; final score=97.10 after 2 iterations   
**c.** Training Set 2: # of instances: 912344;   # of labels : 45;   # of features : 276288  
Score keeps increasing for each iteration; final score=97.10 after 3 iterations   
**d.** Training Set 3: # of instances: 912344;   # of labels : 45;   # of features : 276324   
Score keeps increasing for each iteration; final score=97.09 after 3 iterations   
**Final Score = 97.10**    

