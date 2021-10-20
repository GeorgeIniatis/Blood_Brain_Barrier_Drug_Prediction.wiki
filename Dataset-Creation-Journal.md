## Plan
 - Use all available datasets and augment them where necessary, calculating descriptors/etc
 - Use a subset of descriptors as in the [Saber et al. (A machine learning model for the prediction of drug permeability across the Blood-Brain Barrier: a comparative approach)](https://www.researchsquare.com/article/rs-29117/v1)
   - Which means essentially keeping only the SMILES format, the BBB permeability and the logBB when available from the different datasets found
 - Use the [PubChem API](https://pubchemdocs.ncbi.nlm.nih.gov/pug-rest) to get the Name, PubChem_CID, MW, TPSA, XLogP, NHD, NHA, NRB for all compounds
 - Use the SIDER base to get SIDER_CID and Side_Effects
   - Decided to only use the PT (Preferred Term) side effects to make everything simpler. The LLT (Lowest Level Term) side effects are taken from labels of drugs but they can be too complicated. Multiple LLTs can be simplified using a single PT.
 - Recalculate BBB permeability as 1 for BBB+ and 0 for BBB- using the thresholds suggested by [Li et al.](https://pubs.acs.org/doi/10.1021/ci050135u)
   - BBB+ if LogBB >= -1
   - BBB- if LogBB < -1
 - Remove any duplicates and unknown compounds

## Process
- Started with the [Singh et al. (A classification model for blood brain barrier penetration)](https://www.sciencedirect.com/science/article/pii/S1093326319303547) dataset 
   - Removed all columns except SMILES, Name, LogBB, Class
   - Cleared Name column to repopulate
   - Added some new columns: PubChem_CID, MW, TPSA, XLogP, NHD, NHA, NRB, Synonyms, SIDER_CID, Side_Effects
   - Recalculated BBB permeability based on the threshold mentioned above
   - Retrieved PubChem_CID, MW, TPSA, xLogP, NHD, NHA, NRB, Synonyms and Name(Basically the first synonym) using the PubChem API
   - Retrieved SIDER_CID  and Side_Effects for available compounds/drugs
   - Removed 28 unknown compounds (PubChem_CID could not be found)
- Added on top of it the [Zhao et al. (Predicting Penetration Across the Blood-Brain Barrier from Simple Descriptors and Fragmentation Schemes)](https://pubs.acs.org/doi/10.1021/ci600312d) datasets
   - Took the SMILES and BBB-Crossing columns
   - Populated the chemical descriptors and side effects
- Added on top of it the [Gao et al. (Predict drug permeability to blood–brain-barrier from clinical phenotypes drug side effects and drug indications)](https://academic.oup.com/bioinformatics/article/33/6/901/2623044) datasets
   - No SMILES were provided. Took the drug Name and BBB-Crossing columns
   - Populated SMILES first, using the PubChem API by utilizing the drug name
   - Repopulated Name
   - Populated the chemical descriptors and side effects
- Added on top of it the [Zhang et al. (QSAR Modelling of the Blood–Brain Barrier Permeability for Diverse Organic Compounds)](https://link.springer.com/article/10.1007%2Fs11095-008-9609-0) datasets
   - Took the SMILES and either the logBB or the BBB permeability
   - For the datasets that had provided the logBB, BBB permeability was recalculated based on the threshold mentioned
   - Populated the chemical descriptors and side effects
- Dataset before removing any duplicates or unknown compounds was 3471 compounds and drugs
- Dataset after removing duplicates and unknown compound is currently at 2271compounds and drugs
- Noticed a diminishing returns trend with each dataset added. Only a small number of new compounds and drugs were discovered


## Problems Encountered
 - Some SMILES include special characters (/,\) that even when URL encoded alter the SMILES itself. 
   - Solved using POST requests to the PubChem API as suggested by the documentation
 - Complexity issues. Algorithms taking too long to run
   - Solved using code refactoring, reformats and making use of binary searches where possible


