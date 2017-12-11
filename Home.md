# Welcome to the BB2490_Project17 wiki!
Welcome to my project diary. Here I will post daily (hopefully) post regarding our project. My group members include Rebecka, Nikos, and Martin. We will be working on data from a 2016 paper by [P. Arner et al.](https://www.ncbi.nlm.nih.gov/pubmed/27535281)

###  Project Description - DNA Methylation data
Our task is to analys DNA methylation data from insulin resistant or insulin sensitive patients, and try to find a any significant methylation pattern. . Find any significant different methylation patterns in obese women's subcutaneous adipose tissue, for patients with or without insulin resistance.

A rough plan for our project has been presented to us: 

  - extract all probes (rows) associated with the gene
  - from the row, extract all samples (columns) from subcutaneous adipose tissue, resulting in a probe-sample matrix
  - make a singular value decomposition (SVD) of the probe-sample matrix
  - extract the loadings 1st principal component, i.e. the eigen-probe of this structure
  - Make a t-test comparing the eigen-probes values of the different patients

### Links to Lab Notebooks:
* [Nikos' Lab Notebook](https://gits-15.sys.kth.se/nikostr/BB2491-project/wiki)

* [Martin's Lab Notebook](https://dailydatadiarrheadietdiary.wordpress.com/)

* [Rebecka's Lab Notebook](https://rebeckasdiary.wordpress.com/)

### Link to repository:

* [Project Repo](https://gits-15.sys.kth.se/nikostr/BB2491-project)
