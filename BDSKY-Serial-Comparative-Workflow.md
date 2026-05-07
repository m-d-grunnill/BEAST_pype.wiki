# Objectives 
- This workflow is intended for use with *BDSKY-Serial beast 2 xml*.   
- This workflow **does** segregate or sort data into separate [xml_sets](Glossary-of-Terms.md#xml-set). 
  - Therefore, it **does** use a phase 1 notebook to segregate the sequences and metadata data into [xml_sets](Glossary-of-Terms.md#xml-set) based on [pandas queries](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.query.html) of the metadata.
- The final BEAST_pype-Report.ipynb notebook compares results from running BEAST 2's *BDSKY-Serial model* on the different [xml_sets](Glossary-of-Terms.md#xml-set).

## Phases Used in Workflow
![Comparative-workflow.png](image_files/Comparative-workflow.png)

# Workflow Variations
There are three variations of the BDSKY-Serial workflow that can be run:
1. [Full Workflow](#variation-1-running-the-workflow-in-full)
2. [No Downsampling](#variation-2-running-the-workflow-with-no-downsampling). 
3. [Skipping initial tree and using BEAST 2's initial tree](#variation-3-skip-building-an-initial-tree-and-use-beast-2s-initial-tree-instead)

# Workflow Inputs
- This workflow is intended for use with the Birth-Death Skyline (BDSKY)-Serial model (see https://www.beast2.org/files/bdskytutorialv2.1.1.pdf). 
- This will **only work with a template BDSky-Serial xml**. 
  - When using a BDSky-Serial [template-xml](Glossary-of-Terms.md#template-xml), has the sequences from a fasta file inserted, and depending on other
  settings an initial tree added before being run by BEAST 2. In additionally before being run a BDSky-Serial [template-xml](Glossary-of-Terms.md#template-xml) can have:
    - The number of Rt dimensions altered.
    - The date of the divisions between Rt dimensions chosen.
    - Origin prior altered.   

For a more detailed overview of the [BDSKY-Serial Comparative](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb) workflow's parameters see:
* The top of [BDSKY-Serial Comparative workflow notebook](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb)
* The template parameterization yaml at [parameters/Template_BDSKY-Serial-Comparative.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/Template_BDSKY-Serial-Comparative.yml).

# Running the BDSKY-serial Comparative Workflow

## Setting up a Parameter Yml file  
Before running the BDSKY-Serial Comparative Workflow you may wish to construct your own Parameter Yaml to parameterize the workflow.
A template Parameter Yaml has been provided for use with the  [BDSKY-Serial Comparative workflow notebook](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb) at 
[parameters/Template_BDSKY-Serial-Comparative.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/Template_BDSKY-Serial-Comparative.yml).
**Important**: Copy and save the template yml with a different name BEFORE editing. 

[parameters/Template_BDSKY-Serial-Comparative.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/Template_BDSKY-Serial-Comparative.yml) is blank for many values. This means it will not work. To change this in your copy of the template the edit:
* REGARDLESS OF WORKFLOW VARIATION.
  * The 'General Inputs' section.
    * `xml_set_definitions` is key here as this is used to define how you want your sequence and metadata to segregated into [xml_sets](Glossary-of-Terms.md#xml-set).
  * The 'BDSky Options' Section.
  * The 'Running an Instance of this Workflow' section.
  * The 'Running BEAST 2' section.
  * The 'Using a GPU when running BEAST 2' section.
  * The 'Use multiple cores/threads when running BEAST 2' section.
  * The 'Using a SLURM when running BEAST 2' section.
* For [Full Workflow](#variation-1-running-the-workflow-in-full)
  * The 'Add pre-made Initial Tree' Section.
  * The 'Initial Tree Building & Downsampling' Section.
  * The 'MCMC Tree/Logfile names Chain-lengths & Save Steps' section.
* For [No Downsampling](#variation-2-running-the-workflow-with-no-downsampling):
  * Fill in the yml file in the same manner as running the full workflow, BUT delete any sub-sections of the 'Initial Tree Building & Downsampling' section that refer to downsampling. 
* For [Skipping Initial Tree And Using BEAST 2's Initial Tree](#variation-3-skip-building-an-initial-tree-and-use-beast-2s-initial-tree-instead)
  * Comment out 'Add pre-made Initial Tree' Section.
  * Set 'use_initial_tree' to False and comment out the rest of the 'Initial Tree Building & Downsampling' section.
  * The 'MCMC Tree/Logfile names Chain-lengths & Save Steps' section.

## Examples of running the BDSKY-Serial Comparative Workflow 

Here we demonstrate the workflow outputs via running the example parameterization in [parameters/sbatch_run_examples/BDSKY-Serial-Comparative](https://github.com/m-d-grunnill/BEAST_pype/tree/main/parameters/sbatch_run_examples/BDSKY-Serial-Comparative) and [parameters/locally_run_examples/BDSKY-Serial-Comparative](https://github.com/m-d-grunnill/BEAST_pype/tree/main/parameters/locally_run_examples/BDSKY-Serial-Comparative). You can use the ymls in [parameters/sbatch_run_examples/BDSKY-Serial-Comparative](https://github.com/m-d-grunnill/BEAST_pype/tree/main/parameters/sbatch_run_examples/BDSKY-Serial-Comparative) for launching the BDSKY-Serial-Comparative workflow on [slurm](https://github.com/m-d-grunnill/BEAST_pype/wiki/Overview-of-running-workflows#running-on-hpc-via-sbatch). This will create the directory `Sbatch_Example_BDSKY_Serial_Comparative_*`, '*' being the variation of the workflow you launched. Likewise, using a yml in [parameters/locally_run_examples/BDSKY-Serial-Comparative](https://github.com/m-d-grunnill/BEAST_pype/tree/main/parameters/locally_run_examples/BDSKY-Serial-Comparative) to launch te workflow [locally](https://github.com/m-d-grunnill/BEAST_pype/wiki/Overview-of-running-workflows#running-locally) will cause the creation of the directory `Local_Example_BDSKY_Serial_Comparative_*`.  Within either the directories `Sbatch_Example_BDSKY_Serial_Comparative_*` or `Local_Example_BDSKY_Serial_Comparative_*` there will be a **time stamped** sub-directory (format 'YYYY-MM-DD_hour-min-sec'). **Note** subsequent running of the parameterization will cause a new **time stamped** sub-directory (format 'YYYY-MM-DD_hour-min-sec') fo be created.

Regardless of which way you launched the workflow a running copy of the [BDSKY-Serial Comparative workflow notebook](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb) should appear in the **time stamped** directory. 

The top code cell of this notebook will have a new code cell inserted below which replaces the default parameter values
in [BDSKY-Serial Comparative workflow notebook](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb) with the  values specified in your parameterization yml:
![top_of_BDSKY-Comparative_part1.png](image_files/top_of_BDSKY-Comparative_part1.png)
![top_of_BDSKY-Comparative_part2.png](image_files/top_of_BDSKY-Comparative_part2.png)
![top_of_BDSKY-Comparative_part3.png](image_files/top_of_BDSKY-Comparative_part3.png)

### Workflow Outputs (in the Time Stamped directory)
The 'time stamped' directory will then gradually fill with:
1. A yml file, called `pipeline_run_info.yml`. This records specific information to do with this run of the workflow (such as parameters, MCMC chains kept and burnin used).
2. A running copy of [Phase-1-Metadata-and-Sequence-Separation.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-1-Metadata-and-Sequence-Separation.ipynb). 
3. A directory for each [xml_set](Glossary-of-Terms.md#xml-set) as defined `xml_set_definitions` within your parameter yml file. 
  * The keys in `xml_set_definitions` will be used to name these directories. 
  * The initial contents will be `sequences.fasta` (the sequences of this [xml_set](Glossary-of-Terms.md#xml-set)) and `metadata.csv` (the metadata of this [xml_set](Glossary-of-Terms.md#xml-set)).
4. A running copy of [Phase-2i-IQTree-Building.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-2i-IQTree-Building.ipynb). 
5. Within each [xml_set](Glossary-of-Terms.md#xml-set) directory the sub-directory `initial_trees`. This will house a IQTree tree and the TimeTree tree. If downsampling does not occur, the TimeTree tree will be inserted into the template xml (Phase 3). If downsampling does occur, the TimeTree tree will be used as a part of the [downsampling method](https://github.com/m-d-grunnill/BEAST_pype/wiki/Downsampling). 
6. Within each [xml_set](Glossary-of-Terms.md#xml-set) directory a running copy of [Phase-2i-IQTree-Correction.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-2i-IQTree-Correction.ipynb).
7. Within each [xml_set](Glossary-of-Terms.md#xml-set) directory a running copy of [Phase-2ii-TreeTime-and-Down-Sampling.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-2ii-TreeTime-and-Down-Sampling.ipynb,).
8. Within each [xml_set](Glossary-of-Terms.md#xml-set) directory the fasta file containing downsampled sequences of that xml_set, `downsampled_sequences.fasta`.
9. Within each [xml_set](Glossary-of-Terms.md#xml-set) directory the csv file containing the metadata for the downsampled sequences of that xml_set, `downsampled_metadata.csv`.
10. A running copy of [Phase-2iii-IQTree-Building-with-Downsampled-Data.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-2i-IQTree-Correction.ipynb).
11. Within each [xml_set](Glossary-of-Terms.md#xml-set) directory a sub-directory `downsampled_initial_tree`. This will house a IQTree tree and the TimeTree tree. If downsampling does occur, the TimeTree tree will be inserted into the template xml (Phase 3). 
12. Within each [xml_set](Glossary-of-Terms.md#xml-set) directory a running copy of [Phase-2iii-IQTree-Correction-with-Downsampled-Data.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-2i-IQTree-Correction.ipynb).
13. Within each [xml_set](Glossary-of-Terms.md#xml-set) directory a running copy of [Phase-2iv-TreeTime-with-Downsampled-Data.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-2ii-TreeTime-and-Down-Sampling.ipynb,).
14. Within each [xml_set](Glossary-of-Terms.md#xml-set) directory a running copy of the phase 3 [Phase-3-Gen-BDSKY-xml.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-3-Gen-BDSKY-xml.ipynb).
15. A running copy of a phase 4 notebook:
   * If running via sbatch: [Phase-4-SBATCH-Running-BEAST.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-4-SBATCH-Running-BEAST.ipynb).
   * If running locally [Phase-4-GNU-Parallel-Running-BEAST.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-4-GNU-Parallel-Running-BEAST.ipynb). 
16. Within each [xml_set](Glossary-of-Terms.md#xml-set) directory the directory `beast_outputs` should appear. This houses all beast outputs (log files, .out files, tree files, etc.).
17. A copy of [Phase-5-Diagnosing-XML-sets-and-Generate-Report.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-5-Diagnosing-XML-sets-and-Generate-Report.ipynb)
   * If running via sbatch this will appear after shortly the `beast_outputs` directories.
   * If running locally this will appear after all the BEAST runs have finished. 


#### Diagnostics Report and BEAST_pype Report (summary of outputs)
The copy of [Phase-5-Diagnosing-XML-sets-and-Generate-Report.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-5-Diagnosing-XML-sets-and-Generate-Report.ipynb) needs to be run **manually**. 
Instructions for this are presented in the notebook itself, once all the BEAST runs have finished.

Running will [Phase-5-Diagnosing-XML-sets-and-Generate-Report.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-5-Diagnosing-XML-sets-and-Generate-Report.ipynb) will generate:
* The 'outputs_and_reports' directory containing:
  * A merged log file '*_merged.log' for each of the [xml_sets](Glossary-of-Terms.md#xml-set).
  * A merged tree file '*_merged.trees' for each of the [xml_sets](Glossary-of-Terms.md#xml-set).
  * 'BEAST_runtimes.csv' a dataframe of the runtimes of BEAST 2 runs (scrapped from BEAST 2 screen output files).
  * The BEAST_pype-Report.ipynb notebook this contains summary figures and statistics of the results from running BEAST_pype.
  * The BEAST_pype-Report.html. This a html version of BEAST_pype-Report.ipynb with the code cells removed.
  * If you are running BEAST_pype on via sbatch the file 'BEAST_slurm_stats.csv' should appear. This is dataframe of various metrics recorded by slurm as it carried out your BEAST runs. 
  *  A summary tree file '\*_\*_summary_tree.nexus' for each of the [xml_sets](Glossary-of-Terms.md#xml-set).
  * The Tree-Report.ipynb notebook this contains summary figures and statistics of the trees from BEAST_pype.
  * The file '\*_\*_summary_tree_data.csv' is a dataframe on each node and tip listed in the corresponding '\*_\*_summary_tree_tree.nexus', with fields starting with 'height' converted to a date (YYYY-MM-DD, format). There will be one of these for each [xml_set](Glossary-of-Terms.md#xml-set).
  * The Tree-Report.html. This a html version of Tree-Report.ipynb with the code cells removed.

### Checking on Progress
The progress of the MCMC BEAST 2 chains can be checked via opening the files
`run-with-seed-*.out` (* being the seed being used for that run).

If you [launched a workflow via slurm](Overview-of-running-workflows.md#running-on-hpc-via-sbatch), 
the slurm jobs running the workflow and BEAST can be checked open using:
```bash
   squeue --format="%.18i %.9P %.30j %.8u %.8T %.10M %.9l %.6D %R" --me
```

## Variations of the BDSKY-Serial Comparative Workflow

There several variations available for running the BDSKY-Serial Workflow.

### Variation 1: Running the Workflow in Full

![comparative_workflow_full.png](image_files/comparative_workflow_full.png)

The examples in the two sections below will run the variation of the workflow with
the parameters set in [parameters/sbatch_run_examples/BDSKY-Serial-Comparative/full.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/sbatch_run_examples/BDSKY-Serial-Comparative/full.yml) (for running via sbatch) and [parameters/locally_run_examples/BDSKY-Serial-Comparative/full.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/locally_run_examples/BDSKY-Serial-Comparative/full.yml) (for running locally). These examples will
also create the directory `Sbatch_Example_BDSKY_Serial_Comparative_full` if running via sbatch or `Local_Example_BDSKY_Serial_Comparative_full` if running locally. All the outputs from running the workflow will be saved in either of these files.


#### Running on a HPC via SBATCH
> **Note** before using parameters/sbatch_run_examples/BDSKY-Serial-Comparative/full.yml: 
> If the SLURM schedular on the HPC you are using requires a partition to be named you will have uncommented the line beginning `#'--partition':` and add the name of a partition after the ': '. Likewise, you may have to do the same for `#'--account':`.

To run the full version of [BDSKY-Serial Comparative workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb) from command line via slurm's `sbatch` enter the following command:
```bash
cd LOCATION_YOU_CLONED_THE_BEAST_PYPE_REPO_TO
sbatch run-workflow.slurm BDSKY-Serial-Comparative parameters/sbatch_run_examples/BDSKY-Serial-Comparative/full.yml
```


#### Running Locally
To run the full version of [BDSKY-Serial Comparative workflow notebook](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb) from command line enter the following command:
```bash
cd LOCATION_YOU_CLONED_THE_BEAST_PYPE_REPO_TO
conda activate beast_pype
beast_pype run-workflow BDSKY-Serial-Comparative parameters/locally_run_examples/BDSKY-Serial-Comparative/full.yml
```

> **NOTE:** if the argument `max_threads` is not given in your parameter yml file when running locally,
> beast_pype will limit the maximum cores being used to all the available cores -1.
> The number of cores being used at one time depends on the phase of the workflow running.

### Variation 2: Running the Workflow with No Downsampling

![comparative_workflow_full.png](image_files/comparative_workflow_full.png)

You may not wish to perform downsampling when running the [BDSKY-Serial-Comparative workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb). This variation of the workflow allows you to do this.


### Modification to Input 


> **REMINDER:** You can alter a copy of `[parameters/Template_BDSKY-Serial-Comparative.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/Template_BDSKY-Serial-Comparative.yml) so no downsampling takes place. See [Setting up a parameter yml file](#setting-up-a-parameter-yml-file-) section above.

### Launching via Command Line
The examples in the two sections below will run the variation of the workflow with
the parameters set in [parameters/sbatch_run_examples/BDSKY-Serial-Comparative/no-downsampling.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/sbatch_run_examples/BDSKY-Serial-Comparative/no-downsampling.yml) (for running via sbatch) and [parameters/locally_run_examples/BDSKY-Serial-Comparative/no-downsampling.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/locally_run_examples/BDSKY-Serial-Comparative/no-downsampling.yml) (for running locally). These examples will
also create the directory `Sbatch_Example_BDSKY_Serial_Comparative_no_downsampling` if running via sbatch or `Local_Example_BDSKY_Serial_Comparative_no_downsampling` if running locally. All the outputs from running the workflow will be saved in either of these files.

#### Running on a HPC via SBATCH
> **Note** before using parameters/sbatch_run_examples/BDSKY-Serial-Comparative/no-downsampling.yml: 
> If the SLURM schedular on the HPC you are using requires a partition to be named you will have uncommented the line beginning `#'--partition':` and add the name of a partition after the ': '. Likewise, you may have to do the same for `#'--account':`.


To run the 'no downsampling' version of the [BDSKY-Serial-Comparative workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb) from command line via slurm's `sbatch` enter the following command:
```bash
cd LOCATION_YOU_CLONED_THE_BEAST_PYPE_REPO_TO
sbatch run-workflow.slurm BDSKY-Serial-Comparative parameters/sbatch_run_examples/BDSKY-Serial-Comparative/no-downsampling.yml
```

#### Running Locally
To run the the 'no downsampling' version of the [BDSKY-Serial-Comparative workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb) from locally enter the following command:
```bash
cd LOCATION_YOU_CLONED_THE_BEAST_PYPE_REPO_TO
conda activate beast_pype
beast_pype run-workflow BDSKY-Serial-Comparative parameters/locally_run_examples/BDSKY-Serial-Comparative/no-downsampling.yml
```

> **NOTE:** if the argument `max_threads` is not given in your parameter yml file when running locally,
> beast_pype will limit the maximum cores being used to all the available cores -1.
> The number of cores being used at one time depends on the phase of the workflow running.

### Differences in Outputs

This variant of the [BDSKY-Serial-Comparative workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb) will then run the in the same manner as the full version but skip downsampling within Phase 2ii and completely miss Phases 2iii and 2iv. As such the following will be **MISSING** from the [Time Stamped directory](#time-stamped-directory):
* [Phase-2iii-IQTree-Building-with-Downsampled-Data.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-2i-IQTree-Building.ipynb).

Within each of the [xml_set](Glossary-of-Terms.md#xml-set) sub-directories the following will also be **MISSING**:
* The fasta file containing downsampled sequences, `downsampled_sequences.fasta`.
* The csv file containing the metadata for the downsampled sequences, `downsampled_metadata.csv`.
* [Phase-2iii-IQTree-Correction-with-Downsampled-Data.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-2i-IQTree-Correction.ipynb) 
* [Phase-2iv-TreeTime-with-Downsampled-Data.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-2ii-TreeTime-and-Down-Sampling.ipynb) 
* 'downsampled_initial_tree' directory containing the outputs from phase 2iii and 2iv.

## Variation 3: Skip building an initial tree and use BEAST 2's initial tree instead

![comparative_workflow_no_init_tree.png](image_files/comparative_workflow_no_init_tree.png)

The full [BDSKY-Serial Comparative workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb) creates an initial tree using IQTree and TreeTime (in phases 2i and 2ii, respectively) and uses the initial tree in generating a BEAST 2 xml from the template xml. This initial tree does speed up the convergence of MCMC chains when running BEAST 2. However, this is slightly against the spirit of MCMC analysis (see [BEAST 2 documentation](https://www.beast2.org/2014/07/28/all-about-starting-trees)).  For this reason we have created a variation of this workflow that skips building an initial tree and use BEAST 2's initial tree instead.

### Modification to Input 
[BDSKY-Serial Comparative workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb) can skip building the initial tree building phase if the line `use_initial_tree: False` is the parameter yml. See [parameters/sbatch_run_examples/BDSKY-Serial-Comparative/no-initial-tree.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/sbatch_run_examples/BDSKY-Serial-Comparative/no-initial-tree.yml) and [parameters/locally_run_examples/BDSKY-Serial-Comparative/no-initial-tree.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/locally_run_examples/BDSKY-Serial-Comparative/no-initial-tree.yml) for examples. 

> **REMINDER:** You can alter a copy of `[parameters/Template_BDSKY-Serial-Comparative.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/Template_BDSKY-Serial-Comparative.yml) so the initial tree building phase can be skipped. See [Setting up a parameter yml file](#setting-up-a-parameter-yml-file-) section above.

### Launching via Command Line
The examples in the two sections below will run the variation of the workflow with
the parameters set in [parameters/sbatch_run_examples/BDSKY-Serial-Comparative/no-initial-tree.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/sbatch_run_examples/BDSKY-Serial-Comparative/no-initial-tree.yml) (for running via sbatch) and [parameters/locally_run_examples/BDSKY-Serial-Comparative/no-initial-tree.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/locally_run_examples/BDSKY-Serial-Comparative/no-initial-tree.yml) (for running locally). These examples will
also create the directory `Sbatch_Example_BDSKY_Serial_Comparative_no_initial_tree` if running via sbatch or `Local_Example_BDSKY_Serial_Comparative_no_initial_tree` if running locally. All the outputs from running the workflow will be saved in either of these files.

#### Running on a HPC via SBATCH
> **Note** before using parameters/sbatch_run_examples/BDSKY-Serial-Comparative/no-initial-tree.yml: 
> If the SLURM schedular on the HPC you are using requires a partition to be named you will have uncommented the line beginning `#'--partition':` and add the name of a partition after the ': '. Likewise, you may have to do the same for `#'--account':`.

To run the no-initial tree version of [BDSKY-Serial Comparative workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb) from command line via slurm's `sbatch` enter the following command:
```bash
cd LOCATION_YOU_CLONED_THE_BEAST_PYPE_REPO_TO
sbatch run-workflow.slurm BDSKY-Serial-Comparative parameters/sbatch_run_examples/BDSKY-Serial-Comparative/no-initial-tree.yml
```

#### Running Locally
To run the no-initial tree version of [BDSKY-Serial Comparative workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb) from command line enter the following command:
```bash
cd LOCATION_YOU_CLONED_THE_BEAST_PYPE_REPO_TO
conda activate beast_pype
beast_pype run-workflow BDSKY-Serial-Comparative parameters/locally_run_examples/BDSKY-Serial-Comparative/no-initial-tree.yml
```

> **NOTE:** if the argument `max_threads` is not given in your parameter yml file when running locally,
> beast_pype will limit the maximum cores being used to all the available cores -1.
> The number of cores being used at one time depends on the phase of the workflow running.

### Differences in Outputs
This variant of the [BDSKY-Serial Comparative workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb) will then run the in the same manner as the full version but miss Phases 2i and 2ii as such the Phase-2i-IQTree.ipynb.  As such the following will be **MISSING** from the [Time Stamped directory](#time-stamped-directory):
* [Phase-2i-IQTree.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-2i-IQTree-Building.ipynb)
* [Phase-2iii-IQTree-Building-with-Downsampled-Data.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-2i-IQTree-Building.ipynb).

Within each of the [xml_set](Glossary-of-Terms.md#xml-set) sub-directories the following will also be **MISSING**:
* 'initial_tree' directory containing the outputs from phase 2i to 2ii.
* [Phase-2i-IQTree-Correction.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-2i-IQTree-Correction.ipynb).
* [Phase-2ii-TreeTime-and-Down-Sampling.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-2ii-TreeTime-and-Down-Sampling.ipynb,).
* The fasta file containing downsampled sequences, `downsampled_sequences.fasta`.
* The csv file containing the metadata for the downsampled sequences, `downsampled_metadata.csv`.
* [Phase-2iii-IQTree-Correction-with-Downsampled-Data.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-2i-IQTree-Correction.ipynb) 
* [Phase-2iv-TreeTime-with-Downsampled-Data.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-2ii-TreeTime-and-Down-Sampling.ipynb) 
* 'downsampled_initial_tree' directory containing the outputs from phase 2iii and 2iv.