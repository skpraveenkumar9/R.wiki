
This page describes  the Newton-Raphson method and a closely related technique known as Fisher’s method of scoring for parameter estimation. Both approaches follow a similar logic except for the update rule, specifically fisher method scoring takes the negative of hessian matrix.
The algorithm is described below,
- We begin with an initial guess regarding our population parameters, placed in a vector we call k.
- We calculate the first and second partial derivatives from the initial estimates.
- We place the first partial derivatives in a vector known as the gradient (and sometimes called the score) (g) 
  and the second partial derivatives in a Hessian matrix (H) if we are using the Newton- Raphson method, or the 
  Fisher information matrix (I) if we are using Fisher’s method of scoring.
- Finally, we use the following formula to derive a new approximation for our population parameters and continue 
  doing so until the difference between the old and new estimates becomes smaller than a designated level (e.g., 
   &lt; .00000001)

  Newton – Raphson : k +n = k – {H -1 g} 

        or
  Fisher’s method of Scoring: k +n = k + { I -1 g}