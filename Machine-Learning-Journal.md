## Plan

### Experiment 1: Chemical Descriptors Classification vs Chemical Descriptors Regression
- Classification models will make use of the Class as the label
- Regression models will make use of the LogBB as the label
- Test set:
   - Will be used to compare the best classification model against the best regression model and to reach a conclusion
   - 20% subset of dataset entries that have LogBB and Class available. This is to allow us to use compare the performance of the two categories using the same set
- Training sets:
   - For classification models the whole dataset will be used, excluding the entries used in the Test set
   - For regression models a subset of the dataset will be used, those entries with LogBB available, again excluding the entries used in the Test set


    
### Experiment 2: Does the addition of Side Effects and Indicators to the Chemical Descriptors improve our predictive performance?
- Only classification models
- Three different model categories:
   - Category 1: Models with just the Chemical Descriptors used as features
   - Category 2: Models  with just the Side Effects and Indicators used as features
   - Category 3: Models with Chemical Descriptors and Side Effects and Indicators used as features
- Test set:
    - 20% subset of the dataset entries that have Chemical Descriptors and Side Effects and Indicators. This is to allow us to use compare the performance of the three categories using the same set
- Training sets:
    - For category 1 the whole dataset will be used, excluding the entries used in the Test set
    - For category 2 a subset of the dataset will be used, those entries that have Side Effects and Indicators available, again excluding the entries used in the Test set
    - For category 3 the same Training set as category 2 will be used

### Models:
- Classification:
   - Logistic Regression
   - SVM
   - Random Forest
   - K-Nearest Neighbours (Will most likely run into the same problems as TSNE, PCA, UMAP) 
   - K-Means?
- Regression:
   - TBD


### Common practices between the two experiments
- Use cross validation to find the best hyperparameters for our models
- A testing set will be used to reach appropriate conclusions