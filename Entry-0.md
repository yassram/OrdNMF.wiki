### 16/01/2021

- Reading and analysing the paper's [base code](https://github.com/Oligou/OrdNMF) and comparing the main steps with the algorithm described in the paper https://arxiv.org/abs/2006.01034 (without execution). The phd thesis (https://oatao.univ-toulouse.fr/25879/1/Gouvert_Olivier.pdf) was also important to understand the background of the paper and some key points with more details.

  The first day we focused on understanding how the authors preprocessed the data:

    1. Utils:

       Get_count`` and ``filter_triplets ``are functions well known in recommender systems. The objective is to count the interactions between users and items and then allow to filter only informative data. ``Make_csr ``converts dataframes into a “sparse matrix” with the library scipy.

    2. Process:

       The first part of the code calls the filters_triplets function to get the indexes of informative data. Then, given parameters of the process function, a certain amount of users and items are filtered by merging on ids (the ids being the indexes we got earlier) and keeping the most informative data. The second portion of code prepares item and user dataframes with only filtered data. Then these dataframes are used in ``make_csr``. Other portions of code are not very important and will not be reused but the last part is used to save data in a specific format using pickle. Then we would reuse this data by loading dumped pickle data.

    3. ML-100K (finished on 20/01/2021):

       After reading and understanding these preprocessing functions we were able to adapt the code to be allowed to test OrdNMF with other datasets. We kept ML-100k as an example.

- First attempts of execution.

- **Conclusion**: translation to `Python3` for further experiments.