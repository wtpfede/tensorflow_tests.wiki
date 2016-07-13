Given the total loss function, we can use l1 or l2 as (primal) regularization parameter.

L1 is lasso regression - it gives a square isosurface.

L2 is ridge regression - it gives a circle as isosurface.

As a result, L1 is linear and will go to zero when optimizing. This means it will create a solution that is sparser.

The higher your lambda parameter (or the lower your tolerance), the more coefficients will lie on an axis (aka be either 0 or 1) in the case of L1/lasso, or be near 1 or 0 probability with L2/ridge

