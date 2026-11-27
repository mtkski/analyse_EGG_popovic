# EGG data analysis
A biostatistic project in python, with inference statistics, hypothese testing etc. 

Everything is in the notebooks. 

The data is taken from Popovic et al.'s paper [1] and is available on Zenodo [2].
![t-test plot](img/output_paired_t-test.png)

# The goal
This is a repo to :
- tinker with different technologies, test different libraries to analyse data
- apply and understand statistical tools hands on
- it acts as a reference for my future projects

# Notebooks
`01_cpm_one_patient.ipynb` - the goal was to recreate the signal processing workflow from the paper, try different parameters and compare it with the paper's results. 
`02_analysis.ipynb` - the first part is for recreating the t-tests of the paper to assess whether the electrode placement (CH1, CH2, CH3) had any influence on the CPM reading (and thus the gastric motility) and validate the paper's hypothesis. Then I test hands-on some other statistical tools to depend my understanding of them. 

# Disclosure on the use of AI
I mainly used AI to automate writing verbose and repetitive lines of codes or cleaning some spaghetti code from my tests. I guide it with strong boundaries and ask it only things I reasearched beforehand (no prompts like 'do the t-test').

# References
- [1] Popović, N. B., Miljković, N., & Popović, M. B. (2018). Simple gastric motility assessment method with a single-channel electrogastrogram. Biomedizinische Technik/Biomedical Engineering, 64(2), 177–185. https://doi.org/10.1515/bmt-2017-0218
- [2] Nenad, P. B., Miljković, N., & Mirjana, P. B. (2020). Three-channel surface electrogastrogram (EGG) dataset recorded during fasting and post-prandial states in 20 healthy individuals [Dataset]. In Figshare. https://doi.org/10.5281/zenodo.3730617