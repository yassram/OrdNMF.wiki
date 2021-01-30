### 17/01/2021

- After the preprocessing code we focused on the different functions used for the models and for the evaluation of the models:

  1. Preprocess_data

     ```python
     nnz = Y.nnz
     U,I = Y.shape
     mask = np.random.choice(nnz, size=int(nnz*prop_test), replace=False)
     no_mask = np.asarray(list(set(range(nnz)) - set(mask)))
     ```

     A mask is created from non zero data in given Y sparse matrix. This way we will select only informative rows and cols. In this portion of “informative” code we will randomly select some rows and cols as our training dataset, this is the meaning of this mask.

     ``No_mask`` is simply the whole remaining data

     ```
     Y_train.data[mask]=0
     Y_test.data[no_mask]=0
     
     Y_train.eliminate_zeros()
     Y_test.eliminate_zeros()
     ```

     After creating 2 copies of Y (Y_train and Y_test), this portion of code apply the mask by replacing masked data by 0. Now by using `eliminate_zeros` we will be removing test data from the training matrix and train data from the test matrix. ``Eliminate_zeros ``will also obviously remove non informative data that is neither usefull for training and test.

  2. Rec_val

     A lot of known function in recommender system used as metrics. This portion of code is used to obtain the tables 2 and 3 in the paper.

     Thus, from the trained model and thus the W and H matrix obtained, as well as the thresholds also updated, these function will evaluate the model using NDCG.

     The function ``_make_prediction ``is used to get prediction from these matrixes. Then precision at k, recall at k, mean percentile rank at k, average precision at k, mean average precision at k and mean reciprocal rank at k are computed. All these function are batched and called iteratively. By using metrics at k the authors can have a better understanding at different scale of a metrics.

     NDCG is then computed in a specific function. Because in our tests some data is used binarized, quantized or raw, different version of NDCG are coded to adapt to the data.

- Testing the code on a `Python2` pipenv, several problems:

  - hard coded file names not found in the repository
  - jupyter notebook doesn't save by default, so the code needs to be changed
  - after modifying the notebook, the file is not saved in the appropriate directory
  - it doesn't even have the same name as the hard coded one

- Paper's base code translation to `Python3` to fix execution issues while keeping the same algorithm / patterns.