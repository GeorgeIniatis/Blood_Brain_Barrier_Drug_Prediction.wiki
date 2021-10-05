## A classification model for blood brain barrier penetration

### Link

[https://www.sciencedirect.com/science/article/pii/S1093326319303547](https://www.sciencedirect.com/science/article/pii/S1093326319303547)

### Notes

- Introduction could be useful when writing the dissertation, but medical terminology should be kept at a minimum. Look at the paper&#39;s sources
- Traditional approaches to evaluate BBB of a drug are expensive and time consuming
- Multiple ML models have been created to provide predictions.
  - They used small datasets that couldn&#39;t generalise effectively to other datasets
  - Lack of large external datasets to use for testing purposes
  - &quot;Neural network model development requires higher computational time. This shortcoming can be rectified by removing each input variable node of the neural network and then observing its performance. Some regression-like methods are used to understand the specific connection weights related to input variables that can be removed without altering the performance.&quot;
  - &quot;Training neural network models with many hidden layers may lead to overfitting which in turn causes poor performance in external test data sets. Additionally, this potential pitfall can be overcome by reducing the amount of training, using cross validation and introducing bootstrapping method. The bootstrapping method uses all the data to train the network and evaluate performance [20]. The use of external test/validation data sets is a fool-proof method to test for over-training or over-fitting.&quot;
- Dataset of 605 BBB+ compounds (Not drugs?)
  - Curated to remove duplicates, inorganic material, and mixtures. Compounds with both BBB+ and BBB-natures were also removed
  - Randomly divided into training and testing sets in a 4:1 ration
- External dataset 1692 world drug index.
  - Need to search for it
- Dataset of 132 in-house compounds.
- Used 2 different thresholds
- Created 3 different models.
  - One using Random Forest
  - One using Multilayer Perceptron
  - One using Sequential Minimal Optimization
  - All models are validated using a 10-fold cross validation
- A consensus model was created that gave similar results for both thresholds. Accuracy of 86% for threshold 1 and 87% for threshold 2
  - A consensus model trains and combines multiple classifiers
  - Mitigate overfitting problem of single classifiers
  - Naturally require high computational power
- The model was proved to be superior to previous ones. Criteria used: Accuracy, Matthew&#39;s correlation coefficient, sensitivity, specificity, and correct classification ratio
- &quot;Lipophilicity (logP; lipophilicity for neutral compounds) and logD (lipophilicity of ionizable compounds) is considered as a major descriptor for BBB penetration as hydrophilic compounds cannot penetrate BBB [3,4]. The AlogP value of compounds with BBB permeability was found in the range of 1.5-2.5 [3].&quot;
- The greater number of BBB+ compounds and CNS drugs are in the range
  - 200 to 400 for Molecular Weight
  - -1 to +1 for AlogP
  - 0 to 2 for LogD
  - 0 to 100 for PSA
  - 0 to 8 for HBAs
  - 0 to 2 for HBDs
  - 0 – 6 for RBs
  - Charge property is also important
- Validation was attempted using two methods: (1) Y-scrambling and (2) external test sets

## A machine learning model for the prediction of drug permeability across the Blood-Brain Barrier: a comparative approach

### Link

[https://www.researchsquare.com/article/rs-29117/v1](https://www.researchsquare.com/article/rs-29117/v1)

### Notes

- Background information useful
- 5 different classifiers were initially trained on a dataset using 8 molecular descriptors
  - Based on a correlation study. 8 molecular descriptors were chosen
    - Molecular weight (MW)
    - Polar surface area (PSA) **Very important**
    - Octanol/water partition (logP)
    - Number of hydrogen bond acceptors (HA) **Very Important**
    - Number of hydrogen bond donors (HD)
    - pKa (Strongest acid) **Very Important**
    - pKa (Strongest base)
    - Number of rotatable bonds (NRB)
  - Classifiers used
    - Support Vector Machines (SVM) with Linear, Polynomial and RBF kernels
    - Linear Discriminant Analysis (LDA)
    - k-Nearest Neighbours (k-NN)
    - Quadratic Discriminant Analysis (QDA)
  - The performance of each classifier was individually evaluated by using the confusion matrix technique. ROC curve was also used
  - Then sequential feature selection and genetic algorithms were used to select the most relevant descriptors and the classifiers were trained using the descriptors chosen by each algorithm. The selection of the most relevant features is crucial since it guarantees an improved prediction performance on one hand and a faster computation on the other by reducing the size of the features vectors
  - Highest overall accuracy without feature selection was 93.35%. This accuracy increased with sequential feature selection and genetic algorithms on multiple classifiers
  - The highest accuracy 96.23% was obtained after performing the genetic algorithms on the feature vector
  - Genetic algorithms with fitness function based on the performance of a support vector machine (SVM) led to an increase in accuracy of all the classifiers unlike sequential feature selection
- Binary models have so far reached a higher prediction accuracy
  - Models based on logBB values are prone to biases introduced by the threshold setting
- Classifiers can be trained using molecular descriptors
  - Some classifiers also add the fingerprints of the molecules to reach better prediction
  - Other classifiers also add take in mind the drug side effects
- Dataset of 1593 drugs. 1283 BBB+, 310 BBB-
  - 80% was used as a training set
  - 20% as a testing set