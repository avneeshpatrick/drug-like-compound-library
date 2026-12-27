# Preparation and Analysis of a Small Drug-Like Compound Library

![License](https://img.shields.io/badge/license-MIT-blue)
![Python](https://img.shields.io/badge/python-3.10+-green)
![RDKit](https://img.shields.io/badge/RDKit-cheminformatics-orange)

## Project Overview

This project covers the preparation, cleaning and computational analysis of a small drug-like chemical compound library using cheminformatics tools and bioinformatics workflows.

Compounds are retrieved from public databases (PubChem and ChEMBL). The data is cleaned to remove duplicates and invalid structures, molecular structures are standardised, and key physicochemical descriptors are calculated. Drug-likeness is then assessed using Lipinski's Rule of Five.

## Objectives

- Retrieve chemical compounds from PubChem and ChEMBL
- Clean and standardise molecular datasets
- Remove duplicate and invalid chemical structures
- Calculate molecular descriptors and physicochemical properties
- Evaluate drug-likeness using Lipinski's Rule of Five
- Visualise molecular properties and compound distributions
- Generate a filtered compound library for future virtual screening

## Tools and Technologies

| Tool | Purpose |
|------|---------|
| Galaxy ChemicalToolbox | Library preparation workflow |
| PubChem | Chemical compound database |
| ChEMBL | Bioactive molecule database |
| RDKit | Descriptor calculation and structure handling |
| Open Babel | Chemical format conversion |
| Python (pandas, matplotlib) | Data processing and plotting |
| Google Colab / Jupyter | Computational environment |
| GitHub | Version control and documentation |

## Repository Structure

```
drug-like-compound-library/
├── data/
│   ├── raw_compounds.csv         # Compounds as retrieved
│   ├── cleaned_compounds.csv     # After standardisation and de-duplication
│   ├── filtered_compounds.csv    # Compounds passing Lipinski filter, with descriptors
│   └── final_library.sdf         # Final library in SDF format
├── notebooks/
│   └── compound_analysis.ipynb   # Full analysis notebook
├── results/
│   ├── molecular_properties.png  # Descriptor histograms
│   ├── lipinski_analysis.png     # Lipinski violation counts
│   └── compound_distribution.png # MW vs LogP scatter plot
├── workflow/
│   └── galaxy_workflow.ga        # Galaxy ChemicalToolbox workflow
├── README.md
├── requirements.txt
└── LICENSE
```

## Workflow

1. **Compound retrieval:** approved small-molecule drugs from ChEMBL and selected compounds from PubChem
2. **Dataset cleaning:** removal of invalid SMILES and duplicates
3. **Structure standardisation:** largest-fragment selection and charge neutralisation (RDKit)
4. **Descriptor calculation:** molecular weight, LogP, H-bond donors, H-bond acceptors, TPSA
5. **Drug-likeness screening:** Lipinski's Rule of Five (up to one violation allowed)
6. **Visualisation:** property distributions and violation statistics
7. **Final library generation:** exported as CSV and SDF

### Lipinski's Rule of Five criteria

| Property | Threshold |
|----------|-----------|
| Molecular weight | ≤ 500 Da |
| LogP | ≤ 5 |
| H-bond donors | ≤ 5 |
| H-bond acceptors | ≤ 10 |

## How to Reproduce

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR-USERNAME/drug-like-compound-library.git
   cd drug-like-compound-library
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open `notebooks/compound_analysis.ipynb` in Jupyter Notebook or Google Colab and run all cells in order.

## Results

| Stage | Number of compounds |
|-------|--------------------|
| Raw compounds retrieved | *(add number)* |
| After cleaning and de-duplication | *(add number)* |
| Passing Lipinski filter | *(add number)* |

![Molecular properties](results/molecular_properties.png)
![Lipinski analysis](results/lipinski_analysis.png)
![Compound distribution](results/compound_distribution.png)

## Expected Outcomes

- A curated chemical compound dataset
- A molecular descriptor analysis table
- Drug-likeness screening results
- Molecular property visualisations
- A final filtered compound library in CSV and SDF formats
- A reproducible cheminformatics workflow

## Research Area

Drug Discovery | Cheminformatics | Computational Biology | Computer-Aided Drug Design (CADD)

## Future Scope

The prepared library can be used for molecular docking, virtual screening, molecular similarity analysis and structure-activity relationship (SAR) studies.

## Data Sources

- [PubChem](https://pubchem.ncbi.nlm.nih.gov/)
- [ChEMBL](https://www.ebi.ac.uk/chembl/)
- [Galaxy ChemicalToolbox](https://usegalaxy.eu/)

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Author

**avneesh patrick**
GitHub: [@avneeshpatrick](https://github.com/avneeshpatrick)
