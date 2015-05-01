In general we should not use both minibatch and norm_grad together.

binomial_cross_entropy cost function is usually used with sigmoid output units. 
With softmax activation, we should use cross_entropy cost function. 
