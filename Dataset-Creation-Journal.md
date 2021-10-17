## Plan
 - Use all available datasets and augment them where necessary, calculating descriptors/etc
 - Use the same descriptors as in the [Saber et al. (A machine learning model for the prediction of drug permeability across the Blood-Brain Barrier: a comparative approach)](https://www.researchsquare.com/article/rs-29117/v1)
   - Which means removing any other descriptors used in the datasets
   - Recalculating all descriptors using RDKit
 - Use the [PubChem API](https://pubchemdocs.ncbi.nlm.nih.gov/pug-rest) to get the Compound CID, Name and Synonyms for all compounds. These should make the lives easier for anyone using the dataset in the future. 
 - Recalculate BBB permeability as 1 for BBB+ and BBB- using the thresholds suggested by [Li et al.](https://pubs.acs.org/doi/10.1021/ci050135u)
   - BBB+ if LogBB >= -1
   - BBB- if LogBB < -1

## Process
- Started with the [Singh et al. (A classification model for blood brain barrier penetration)](https://www.sciencedirect.com/science/article/pii/S1093326319303547) dataset 
   - Removed all columns except SMILES, Name, LogBB, Class
   - Cleared Name column to repopulate
   - Added some new columns: Compound_CID, MW, PSA, logP, NHD, NHA, pka(Acid), pka(Base), NRB, Synonyms
   - Recalculated BBB permeability
   - Retrieved Compound CID, Synonyms and Name(Basically the first synonym) using the PubChem API
   - Removed 28 unknown compounds (CID could not be found)
   - We were left with 577 compounds

## Problems Encountered
 - Some SMILES include special characters (/,\) that even when URL encoded alter the SMILES itself. 
   - Solved using POST requests to the PubChem API as suggested by the documentation


