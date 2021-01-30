### 18/01/2021

- We focused on understanding the main OrdNMF class to ensure that the code respects all the formulas stated in the paper. The code used several library functions so we also made sure that they were the correct ones in regards our objectives.

  1. **OrdNMF class**

     the class has multiple methods. The init function allows to initialize arguments for the saving process of pickle and obviously the hyperparameters of the model suck as K, the number of latent factors.

  2. **methods**

     ``init_delta``: Will compute the histogram of Y from the informative data. This is used to initialize delta in the model.

     ``q_loc``: Will compute the mean field distribution variables for N and C that are the augmented model variables. It will also compute variables like W and H as well as ELBO. This function has for objective to update local variables and compute ELBO to be able to update it later. Rates are also computed (Sh and Sw) and will be used as learning rate for elbo.

     ``filename``: function used to easily filter models later by giving hyperparameters information in filename that will be dumped by pickle.

     ``save_model``: dumps the class and thus the model

     ``fit``: CAVI algorithm

     

  3. **Function**

     ``stat_gamma``: Computes E, a statistic that will be then used to compute W and H. It also computes a variable called elog (which refer to the logarithmic derivative of the gamma function and given the fact that we are computing IG-ordNMF update rules it will be used to update W and H as well as  ELBO) as well as the entropy and that will be used to update ELBO w.r.t W and H.

     ``gamma_elbo``: Used to compute ELBO and more precisely the part of ELBO linked to the prior (in our case a gamma distribution prior). 

     ``q_Gamma``: From ``stat_gamma ``and ``gamma_elbo``, this function will get update parameters for ELBO by computing the ELBO derivative w.r.t W and H given in parameters in the main method. W and H are also updated.

     

  4. **Fit**

     Fitting the model consists in updating W, H, ELBO from all the expressions and formulas expressed in the paper. The approach q distribution is biased as a mean-field family distribution so it is quite easy to compute by just derivating all the distribution variabls N, C as well as W and H gamma distributions.

     1. For each iteration beta for W and H is updated from “observations”.
     2. Deltas are updated given the distribution of variables w.r.t theta obtained iteratively.
     3. ELBO update rates are computed w.r.t W and H
     4. Local update rates are also computed given statistics computed on gammas distributions
     5. From all the statistics and derivatives computed, ELBO, W and H are updated
     6. Evaluation of ELBO updates to finish (or not) the fitting, given the max iteration parameters as well as the thresholds precision of updates.
     7. deltas, thetas, W, H... are copied and the model is saved.

     