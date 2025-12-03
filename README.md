# Manifold analysis of mice learning paradigms in real and artificial neural networks
This codebase contains all the files necessary to reproduce the analyses and figures presented in the manuscript "Manifold analysis of mice learning paradigms in real and artificial neural networks". It contains a simple analysis of [Zhong et al 2025](https://www.nature.com/articles/s41586-025-09180-y), as well as models described in [Nayebi et al 2023](https://pubmed.ncbi.nlm.nih.gov/37782673/).

## Repository structure
- `data/`: Contains processed data files used for analysis.
- `data_analysis.ipynb`: Script for processing raw data from the mice VR dataset and performing analyses.
- `stream_net.ipynb`: Script for training and analyzing supervised and unsupervised models.

## How to use
- `stream_net.ipynb`: Simply download and run this notebook to train and analyze the models. Make sure to have the required dependencies installed.
- `data_analysis.ipynb`: This file will need to be modified to run analysis on different learning conditions. Specifically supervised before training, supervised after training, unsupervised before training, and unsupervised after training. For each of these:
    1. In `cell 3` change the path to your preferred learning condition. 
        ```Python
        # @title Load behavioral data

        beh = np.load(os.path.join(root, '<file_name>.npy'), allow_pickle=1).item()[<file_key>]
        print(beh.keys())
        ```

        Where `<file_name>` is one of the following:
        - `Beh_unsup_train1_after_learning.npy` for unsupervised after training
        - `Beh_unsup_train1_before_learning.npy` for unsupervised before training
        - `Beh_sup_train1_after_learning.npy` for supervised after training
        - `Beh_sup_train1_before_learning.npy` for supervised before training

        And `<file_key>` is one of the following:
        - `'unsup_aft'` for unsupervised after training
        - `'unsup_bef'` for unsupervised before training
        - `'sup_aft'` for supervised after training
        - `'sup_bef'` for supervised before training
    2. In `cell 4` change file path to your preferred learning condition.
        ```Python
        # @title Load SVD data

        dec_data = np.load("./Zhong_et_al_2025/<file_name>_SVD_dec.npy", allow_pickle=True)
        ```

        Where `<file_name>` is one of the following:
        - `TX105_2022_10_19_2` for unsupervised after training
        - `TX105_2022_10_08_2` for unsupervised before training
        - `VR2_2021_04_06_1` for supervised after training
        - `VR2_2021_03_20_1` for supervised before training

## Misc
The model weights for each epoch of training is generated and saved during training in `stream_net.ipynb`. These files can be quite large, so they are not included in this repository. If you would like to obtain the weights, please run `stream_net.ipynb`.
