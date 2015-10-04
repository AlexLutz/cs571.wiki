Negative sampling is an online learning optimization that increases the weight of the positive instances and reduces the weights of the negative instances.

The negative sampling optimizer initiates an array representing the vocabulary count distribution with their counts distributed by the vocabulary count^DIST_POWER / (vocal size * sample size * 10). The final line of initDistributionTable() truncates the array when all the words are added.

In the Continuous Bag if Words architecture, learnBagOfWords(...) in NegativeSample is called which in turn increases the weights of the passed in word and decreases the weight of a sample of words drawn from a distribution table that does not include the passed in word. 

In the Skip-Gram architecture, learnSkipGram is called instead of learnBagOfWords. 

To increase or decrease the weights in learnBagOfWords in (...) in Optimizer, the alpha * gradient of the output layer is  calculated by finding the difference between the true label and the the alpha * sigmoid(sum of hidden activation * hidden weights) of the hidden layer. The output to hidden weight gradient * alpha is stored in neu1e and the weight of tithe hidden output connections are adjusted by the gradient. The context window input to hidden weights then are adjusted by neu1u. 

To adjust the weights in learnSkipGram the alphagradient of the output layer is calculated by finding the difference between the true label and alphasigmoid(sum(word weights * context weights)). The neuron errors is saved in neu1e and the context weights are adjusted by word weight * gradient. Finally the word weights are adjusted by neu1e.

This was a collaboration between Mike Zhai and Alex Lutz.