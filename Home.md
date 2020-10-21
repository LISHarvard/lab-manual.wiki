# LISH Lab Manual

All code for projects should live in this GitHub organization. We want to be able to have a central location to find ongoing and past lab projects, with easily accessible code and data. The principles outlined in this manual draw in part on [Good Enough Practices in Scientific Computing](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005510). 

## Projects

A project is a mid-to-long-term endeavor, such as writing a research paper or building a substantial new dataset. Conversely, this does not include exploratory analysis or projects that are expected to have a short lifespan. Each project has one Github repository, and each repository has one project. Follow the following guidelines when creating a new project repository.

1. When creating a new repo, default to making the repository private. You may be working with sensitive data or code that is not yet ready for public consumption. You may make the repo public later on. Note that when you create a private repo, members of the LISH organization can still clone, pull, and commit to your repo.
2. Each project repository is required to have a README.md. A README needs to have basic information including the purpose of the projects, how to run the code, and where to find the data.

### Folder Structure

The following outlines a basic folder structure for all projects. 

1. If a project exists on your computer, it should have its own directory
1. Every project should have a folder for: 
    * `data`, with subdirectories for `raw` data and intermediate data (e.g. `intermediate`,`processed`)
    * code - e.g. `scripts`, `src`, `scripts`, `code`, `R`, `stata`
    * `results`
    * documents such as manuscripts, notebooks, or presentations 
1. Use additional subdirectories as needed to organize your data or results (e.g. you might want to organize raw data based on time of collection)

### Code
1. Write modular code - decompose your code into functions or scripts that have clearly-defined inputs and outputs. Rule of thumb: keep each script to about 100 lines and if it is longer, ask yourself if it can be broken down into more digestable chunks
1. Include a brief comment at the top of every script explaining what it does
1. Use relative and not absolute directory paths
1. Avoid magic numbers. (`dogs_per_owner * number_of_owners` rather than `dogs_per_owner * 12`)
1. Names should be [machine-readable, human-readable, and play well with default ordering](https://speakerdeck.com/jennybc/how-to-name-files?slide=4) (GOOD: `2020-01-19_microbe-contest.csv`, `01_load-flight-data.R`; BAD: `weiyang should not use spaces.png`, `thesewordsneedtobeseparated.ipynb`, `myabstract.docx`

Below are some basic language-specific guidelines. 

#### Python

- The repository should include a `requirement.txt` file. This file will list all of the libraries that are required to run the code in your repo. For more details on writing and installing from a `requirements.txt` file, [see this page](https://note.nkmk.me/en/python-pip-install-requirements/).

#### R

- If the primary language for the project is R, use RStudio Projects to keep your project self-contained
- Load packages at the very beginning of your workflow with a clearly named script (e.g. `01_load-packages.R`)


### Data
GitHub does not allow tracking of files over 100MB. In most cases, all data should be stored externally and the project README should include a detailed description of how to find and access the data for the project.