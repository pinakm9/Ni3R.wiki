# Custom Loss function
- solve dy/dx = cos(x) , y(0) = 0, using neural network. Input: x = [0,2*pi]

- you need automatic differentiation for writing the loss function.

## References

__Automatic differentiation__:
* Algorithm: Pinak notes. (link)
* Implementation: Try it yourself! look for: tf.gradients, tf.autodiff.forwardaccumulator, tf.gradient_tape, backpropagation?.

__Wrapper__:
* what is wrapper function? (Python decorators).
* [A useful discussion on passing addition args to the objective function](https://github.com/keras-team/keras/issues/2121#issuecomment-214551349)

__ ODEs/PDEs and NNs__:
* [overview with Julia packages](https://mitmath.github.io/18337/lecture15/diffeq_machine_learning)
* [Neural ODEs blog with Github codes] (https://towardsdatascience.com/neural-odes-breakdown-of-another-deep-learning-breakthrough-3e78c7213795)

# Other possible architectures
* RNNs and Reservoir's computing
* Gaussian Process Regression
