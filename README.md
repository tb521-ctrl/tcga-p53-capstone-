
# TCGA p53 Capstone Project 
### Project overview 
This project investigates whether gene expression responds to lost of p53 function in human tumours using patient and gene expression data from The Cancer Genome Atlas (TCGA).

The analysis focuses on the gene TOP2A in Colon Adenocarcinoma (COAD). 

The project consists of three notebooks covering cohort preparation, gene expression analysis and an extension investigating whether the findings hold across different cancer types. 

### Research Question 
Does TOP2A expression respond to loss of p53 function in human tumours and if so, in what direction? 

##   Notebook 01 - Cohort cleaning and description
The first notebook cleans the raw clinical patient data and produces a summary of the cohort. 

The analysis includes 
- cleaning and preparing patient and sample identifiers
- standardising cancer type and sample type information
- converting follow up time from days into years
- handling missing values and duplicate samples
- calculating cohort characteristics for table 1

### Cohort Summary 
The COAD cohort consisted of:
| Measure | Result |
|---|---:|
| Patients | 303 |
| Samples | 331 |
| Tumour samples | 290 |
| Normal samples | 41 |
| Median follow-up (years) | 1.8 |
| Deceased | 81 |

The number of samples exceeds the number of patients because some patients contributed more than one sample 

##  Notebook 02- TOP2A expression and TP53 status

The second notebook investigates TOP2A expression across cancer types and compares the expression between different sample groups. 
The analysis includes:
- comparing TOP2A expression across 12 cancer types
- comparing tumour and normal samples in COAD
- comparing TP53-mutant and TP53 wild-type samples
- applying the Mann-WHitney U test
- visualising expression across normal, TP53 wild type and TP53 mutant samples
- combining results into a final analysis.

### Expression landscape 
ESCA showed the highest median TOP2A expression across the 12 cancer types analysed, followed by COAD
### Tumours vs Normal 

TOP2A expression was significantly higher in tumour samples than in normal samples in COAD
- median tumour expression- 4.5934
- median normal expression- 0.62815
- difference- 3.965 log2 expression units
- p value: 3.34 * 10^-108

### TP53-mutant versus wild-type tumours 
TOP2A expression was significantly higher in TP53 mutant tumours than in TP53 wild-type tumours. 
- median mutant expression: 5.2338
- Median wild-type expression: 3.7507
- difference: 1.48 log2 expression units
- p-value: 9.84 * 10^-128

### Main finding 
In COAD, TOP2A expression was significantly higher in TP53-mutant tumours than in TP53 wild-type tumours, with a median difference of 1.48 log2 expression units (P = 9.84 * 10^-128). This indicates that increased TOP2A expression is associated with TP53 mutation. 

## Notebook 03- Extension: Does the relationship hold in a different tissue

The third notebook investigates whether the relationship between TP53 mutation and TOP2A expression is specific to COAD or if it is observed in other cancer types too. 

Option C was selected for this extension 

The analysis:
- compares TP53-mutant and wild-type tumour expression across 12 cancer types
- requires a minimum of 20 samples in each TP53 group
- uses the Mann-Whitney U test for each eligible cancer types
- compares the direction and significance of expression differences


### Findings 
TOP2A expression was significantly higher in TP53- mutant tumours in 10 of the 12 cancer types analysed. 

All 10 significant differences were positive 
The largest expression difference was observed in LIHC (1.596 log2 expression units), followed by LUAD (1.297). COAD also showed a significant increase (0.292). 

KICH and LGG did not show statistically significant differences. 

###  Conclusion

THe findings suggest that the association between TP53 mutation and increased TOP2A expression is not speicifc to COAD and may represent a broader pattern across different tumour tissues. However, these results demonstrate an association rather than providing a direct causal relationship. 

## How to run the project 
The notebooks can be opened using Google colab or Jupyter Notebook
1. open the notebook files in the project repository
2. run the set up cells at the beginning of each notebook
3. run the cells in order

### Project structure
- 01_cohort_table.ipynb – clinical data cleaning and cohort description.
- 02_p53_analysis.ipynb – TOP2A expression analysis and TP53 comparisons.
- 03_extension.ipynb – cross-cancer analysis of TOP2A expression and TP53 status.

Data set provided by the University of Sussex
