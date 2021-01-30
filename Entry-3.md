### 26/01/2021

- Finishing the code review with the different scripts. This part was fast because the code translation allowed us to directly test the scripts to understand them.

  1. Scripts

     OrdNMF, Bepof and PF models are trained from the model explained yesterday.

  2. Ppc

     From trained models and preprocessed data, PPC is computed and compared to ground truth.

     W, H and thetas are computed for Y_train and then sparsity is computed.

     Y_test is neither tested nor used in the code or in the results.

  3. Score
     Rec_val function and so NDCG are computed and shown in a table to compare this metrics with others models.

- Testing the code on a `Python2` pipenv, several problems:

  - hard coded file names not found in the repository
  - jupyter notebook doesn't save by default, so the code needs to be changed
  - after modifying the notebook, the file is not saved in the appropriate directory
  - it doesn't even have the same name as the hard coded one

- Paper's base code translation to `Python3` to fix execution issues while keeping the same algorithm / patterns.



