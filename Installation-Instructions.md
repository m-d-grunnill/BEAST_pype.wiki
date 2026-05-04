# Notes

A few problems occurred when running beast_pype from a zsh terminal. It is therefore, recommended that users install and run beast_pype from a bash terminal. 


# General Usage Installation
1. Create the beast_pype environment and install beast-pype package in it.
```bash
conda create -n beast_pype bioconda::beast-pype
```

You may be prompted to press `y` for yes.

2. Activate the beast_pype conda environment.
```bash
conda activate beast_pype
```

3. For Jupyter you will need to add a beast_pype environment **python** kernel and a **bash** kernel:
```bash
python -m ipykernel install --user --name=beast_pype
python -m bash_kernel.install --user
Rscript -e 'IRkernel::installspec(name="beast_pype_R", displayname = "beast_pype_R")'
```

4. You will need to install BEAST 2 packages for the BEAST that a template BEAST 2 xml uses (see https://www.beast2.org/managing-packages/)
The command below demonstrates how to install the BDSKY package used in the [BDSKY Serial Workflow](https://github.com/m-d-grunnill/BEAST_pype/wiki/BDSKY-Serial-Workflow):
```bash
packagemanager -add BDSKY
packagemanager -add BEASTLabs
packagemanager -add CCD
```
5. For using the widgets (interactive GUI) in Phase-5-Diagnosing_Outputs_and_Generate_Report.ipynb notebook you **MAY** need to run the commands below:
```bash
jupyter nbextension enable --py --sys-prefix widgetsnbextension
jupyter labextension install @jupyter-widgets/jupyterlab-manager
```

# Development installation

These instruction will 
* Create an editable installation of beast-pype, meaning that editing the files in the repo will effect the installed version of beast-pype.
* Create a `dev_beast_pype` conda environment as opposed to the instructions above. When using beast-pype command line arguments in the dev_beast_pype environment append those commands with `-k dev_beast_pype`.  

If you have not already done so, You will need to set up an ssh key for github  see:
* https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent
* https://medium.com/@nitish-ku/step-by-step-guide-to-set-up-ssh-for-github-on-your-machine-2d86ee3c282d

## Actual setup

1. Clone the beast_pype repo: 
```bash
git clone git@github.com:m-d-grunnill/BEAST_pype.git
```

2. Install the dev_beast_pype conda environment via conda or mamba:
```bash
conda env create -f requirements.yml -n dev_beast_pype
```

3. For Jupyter you will need to add a dev_beast_pype environment **python** kernel and a **bash** kernel:
```bash
conda activate dev_beast_pype
python -m ipykernel install --user --name=dev_beast_pype
python -m bash_kernel.install --user
Rscript -e 'IRkernel::installspec(name="ir-dev_beast_pype", displayname = "dev_beast_pype")'
```
4. The beast_pype package itself will need to be installed. The command below will create an editable installation of beast-pype, meaning that editing the files in the repo will effect the installed version of beast-pype.
```bash
cd LOCATION_YOU_CLONED_THE_BEAST_PYPE_REPO_TO
pip install -e .
```

5. You will need to install BEAST 2 packages for the BEAST that a template BEAST 2 xml uses (see https://www.beast2.org/managing-packages/)
The command below demonstrates how to install the BDSKY package used in the [BDSKY Serial Workflow](https://github.com/m-d-grunnill/BEAST_pype/wiki/BDSKY-Serial-Workflow):
```bash
packagemanager -add BDSKY
packagemanager -add BEASTLabs
packagemanager -add CCD
```

6. For using the widgets (interactive GUI) in Phase-5-Diagnosing_Outputs_and_Generate_Report.ipynb notebook you **MAY** need to run the commands below:
```bash
jupyter nbextension enable --py --sys-prefix widgetsnbextension
jupyter labextension install @jupyter-widgets/jupyterlab-manager
```
   
