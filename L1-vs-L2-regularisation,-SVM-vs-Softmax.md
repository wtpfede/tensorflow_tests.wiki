## choosing the right score function

there are two main scoring function:

1. Support Vector Machine
2. Softmax

**SVM** calculates a weight regularisation for each class different from the correct class using the following formula:


      Loss= sum: max(0, scoreCurrentClass-scoreCorrectClass+HyperparamDelta). 


this means the solution only gets regularized if the correct score is at leaste HyperDelta larger than the scoreCurrentClass.
We mostly use the linear version, but there is also an L2 squared version avalaible.
We will then use a stochastic or deterministic gradient descent to understand in which hyperdimension our model needs to move to reach a minimum (that is, to minimize the loss function

**Softmax** does not output scores but probabilities between 0 and 1. It uses the following formula

      Loss = -log( exponentials(parameter)/sum: exponentials(parameters))

of course in this case we should regularize the classScores to have small values (or risk overflow when dividing). A rule of thumb is that the vector should be translated so that **the highest value is 0**


## choosing the correct regularization parameter

To avoid overfitting on our model, we can calculate a total 'regularized' loss, summing the data loss above with a regularization loss, which could have different forms. Two of the most used are L1 and L2.

1. L1 is lasso regression - it gives a square isosurface.
2. L2 is ridge regression - it gives a circle as isosurface.

As a result, L1 is linear and will go to zero when optimizing. This means it will create a solution that is sparser.

The higher your lambda parameter (or the lower your tolerance), the more coefficients will lie on an axis (aka be either 0 or 1) in the case of L1/lasso, or be near 1 or 0 probability with L2/ridge

## but how many parameters are there?

In a shallow linear model there will always be WxC + C parameters, where W is the length of the array input (= the number of inputs), and C the number of output classes.

     Parameters = (W+1)*C
