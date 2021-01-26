### 20/12/2020:
- Testing the code on a `Python2` pipenv, several problems:
    - hard coded file names not found in the repository
    - jupyter notebook doesn't save by default, so the code needs to be changed
    - after modifying the notebook, the file is not saved in the appropriate directory
    - it doesn't even have the same name as the hard coded one
- Paper's base code translation to `Python3` to fix execution issues while keeping the same algorithm / patterns.
- Creation of a Google Collab notebook for testing the paper's results (graphics / benchmarks) using the same protocol described in the paper.
- Looking for other algorithms to compare the performances
- This paper is the only one that tackles ordinal data

#### Example of experimental results:
<p align="center">
<img src="https://github.com/yassram/OrdNMF/blob/master/imgs/occurence_number_per_class_142.png?raw=true" width="45%" alt="Epita SCIA Papers With Code"/>
<img src="https://github.com/yassram/OrdNMF/blob/master/imgs/occurence_number_per_class_145.png?raw=true" width="45%" alt="Epita SCIA Papers With Code"/>
</p>