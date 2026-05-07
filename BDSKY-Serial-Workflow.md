# Objectives 
- This workflow is intended for use with *BDSKY-Serial beast 2 xml*.   
- This workflow does **not** segregate or sort data into separate [xml_sets](Glossary-of-Terms.md#xml-set). 
- Therefore, it does **not** use phase 1 notebooks. 

## Phases Used in Workflow
![simple_workflow_phases.png](image_files/simple_workflow_phases.png)

# Workflow Variations
There are three variations of the BDSKY-Serial workflow that can be run:
1. [Full Workflow](#variation-1-running-the-workflow-in-full)
2. [No Downsampling](#variation-2-running-the-workflow-with-no-downsampling). 
3. [Skipping initial tree and using BEAST 2's initial tree](#variation-3-skip-building-an-initial-tree-and-use-beast-2s-initial-tree-instead)
4. [Ready to go xml](#variation-4-using-a-ready-to-go-xml)

# Workflow Inputs
- This workflow is intended for use with the Birth-Death Skyline (BDSKY)-Serial model (see https://www.beast2.org/files/bdskytutorialv2.1.1.pdf). 
- This will **only work with a template BDSky-Serial xml** or **providing a [ready-to-go-xml](Glossary-of-Terms.md#ready-to-go-xml) BDSky-Serial xml** to use. 
  - When using a BDSky-Serial [template-xml](Glossary-of-Terms.md#template-xml), has the sequences from a fasta file inserted, and depending on other
  settings an initial tree added before being run by BEAST 2. In additionally before being run a BDSky-Serial [template-xml](Glossary-of-Terms.md#template-xml) can have:
    - The number of Rt dimensions altered.
    - The date of the divisions between Rt dimensions chosen.
    - Origin prior altered.   
  - A **ready-to-go BDSky-Serial xml** will simply be run by BEAST 2. 

For a more detailed overview of the [BDSKY-Serial workflow notebook](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial.ipynb) workflow's parameters see:
* The top of [BDSKY-Serial workflow notebook](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial.ipynb)
* The template parameterization yaml at [parameters/Template_BDSKY_Serial.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/Template_BDSKY_Serial.yml).

# Running the BDSKY-Serial Workflow
## Setting up a Parameter Yml file  
Before running the BDSKY-Serial Workflow you may wish to construct your own Parameter Yaml to parameterize the workflow.
A template Parameter Yaml has been provided for use with the [BDSKY-Serial workflow notebook](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial.ipynb) at 
[parameters/Template_BDSKY_Serial.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/Template_BDSKY_Serial.yml).
**Important**: Copy and save the template yml with a different name BEFORE editing. 

 [Template_BDSKY_Serial.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/Template_BDSKY_Serial.yml) is blank for many values. This means it will not work. To change this in your copy of the template the edit:
* REGARDLESS OF WORKFLOW VARIATION.
  * The 'Running an Instance of this Workflow' section.
  * The 'Running BEAST 2' section.
  * The 'Using a GPU when running BEAST 2' section.
  * The 'Use multiple cores/threads when running BEAST 2' section.
  * The 'Using a SLURM when running BEAST 2' section.
* For [Full Workflow](#variation-1-running-the-workflow-in-full)
  * The 'General Inputs' section:
    * Comment out ready_to_go_xml.
    * Fill in rest as needed.
  * The 'Add pre-made Initial Tree' Section.
  * The 'BDSky Options' Section.
  * The 'Initial Tree Building & Downsampling' Section.
  * The 'MCMC Tree/Logfile names Chain-lengths & Save Steps' section.
* For [No Downsampling](#variation-2-running-the-workflow-with-no-downsampling):
  * Fill in the yml file in the same manner as running the full workflow, BUT delete any sub-sections of the 'Initial Tree Building & Downsampling' section that refer to downsampling. 
* For [Skipping Initial Tree And Using BEAST 2's Initial Tree](#variation-3-skip-building-an-initial-tree-and-use-beast-2s-initial-tree-instead)
  * The 'General Inputs' section:
    * Comment out ready_to_go_xml.
    * Fill in rest as needed.
  * The 'BDSky Options' Section.
    * Comment out origin_upper_addition and origin_start_addition.
    * Fill in rest as needed.
  * Set 'use_initial_tree' to False and comment out the rest of the 'Initial Tree Building & Downsampling' section.
  * The 'MCMC Tree/Logfile names Chain-lengths & Save Steps' section.
* For [Ready To Go XML](#variation-4-using-a-ready-to-go-xml)
  * The 'General Inputs' section:
    * Fill in ready_to_go_xml.
    * Comment out the rest of this section.
  * Comment out the sections:
    * 'Add pre-made Initial Tree'
    * 'Initial Tree Building & Downsampling'
    * The 'BDSky Options' Section.
    * 'MCMC Tree/Logfile names Chain-lengths & Save Steps'

## Examples of running the BDSKY-Serial Workflow 

Here we demonstrate the workflow outputs via running the example parameterization in [parameters/sbatch_run_examples/BDSKY-Serial](https://github.com/m-d-grunnill/BEAST_pype/tree/main/parameters/sbatch_run_examples/BDSKY-Serial) and [parameters/locally_run_examples/BDSKY-Serial](https://github.com/m-d-grunnill/BEAST_pype/tree/main/parameters/locally_run_examples/BDSKY-Serial). You can use the ymls in [parameters/sbatch_run_examples/BDSKY-Serial](https://github.com/m-d-grunnill/BEAST_pype/tree/main/parameters/sbatch_run_examples/BDSKY-Serial) for launching the BDSKY-Serial workflow on [slurm](https://github.com/m-d-grunnill/BEAST_pype/wiki/Overview-of-running-workflows#running-on-hpc-via-sbatch). This will create the directory `Sbatch_Example_BDSKY_Serial_*`, '*' being the variation of the workflow you launched. Likewise, using a yml in [parameters/locally_run_examples/BDSKY-Serial](https://github.com/m-d-grunnill/BEAST_pype/tree/main/parameters/locally_run_examples/BDSKY-Serial) to launch te workflow [locally](https://github.com/m-d-grunnill/BEAST_pype/wiki/Overview-of-running-workflows#running-locally) will cause the creation of the directory `Local_Example_BDSKY_Serial_*`.  Within either the directories `Sbatch_Example_BDSKY_Serial_*` or `Local_Example_BDSKY_Serial_*` there will be a **time stamped** sub-directory (format 'YYYY-MM-DD_hour-min-sec'). **Note** subsequent running of the parameterization will cause a new **time stamped** sub-directory (format 'YYYY-MM-DD_hour-min-sec') fo be created.

Regardless of which way you launched the workflow a running copy of the [BDSKY-Serial. workflow notebook](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial.ipynb) should appear in the **time stamped** directory. 


The top code cell of this notebook will have a new code cell inserted below which replaces the default parameter values
in [BDSKY-Serial workflow notebook](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial.ipynb) with the  values specified in
your parameterization yml:

![top_of_BDSKY_part1.png](image_files/top_of_BDSKY_part1.png)  
![top_of_BDSKY_part2.png](image_files/top_of_BDSKY_part2.png)
![top_of_BDSKY_part3.png](image_files/top_of_BDSKY_part3.png)    

### Workflow Outputs (in the Time Stamped directory)
The 'time stamped' directory will then gradually fill with:
1. A yml file, called `pipeline_run_info.yml`. This records specific information to do with this run of the workflow (such as parameters, MCMC chains kept and burnin used).
2. A running copy of [Phase-2i-IQTree-Building.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-2i-IQTree-Building.ipynb).
3. The directory `initial_trees`. This will house a IQTree tree and the TimeTree tree. If downsampling does not occur, the TimeTree tree will be inserted into the template xml (Phase 3). If downsampling does occur, the TimeTree tree will be used as a part of the [downsampling method](https://github.com/m-d-grunnill/BEAST_pype/wiki/Downsampling). 
4. A running copy of [Phase-2i-IQTree-Correction.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-2i-IQTree-Correction.ipynb).
5. A running copy of [Phase-2ii-TreeTime-and-Down-Sampling.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-2ii-TreeTime-and-Down-Sampling.ipynb).
6. A running copy of [Phase-2iii-IQTree-Building-with-Downsampled-Data.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-2i-IQTree-Building.ipynb).
7. The fasta file containing downsampled sequences, `downsampled_sequences.fasta`.
8. The csv file containing the metadata for the downsampled sequences, `downsampled_metadata.csv`.
9. The directory `downsampled_initial_tree`. This will house a IQTree tree and the TimeTree tree. If downsampling does occur, the TimeTree tree will be inserted into the template xml (Phase 3). 
10. A running copy of [Phase-2iii-IQTree-Correction-with-Downsampled-Data.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-2i-IQTree-Correction.ipynb).
11. A running copy of [Phase-2iv-TreeTime-with-Downsampled-Data.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-2ii-TreeTime-and-Down-Sampling.ipynb).
12. A running copy of the phase 3 [Phase-3-Gen-BDSKY-Serial-xml.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-3-Gen-BDSKY-Serial-xml.ipynb).
13. A running copy of a phase 4 notebook:
   * If running via sbatch: [Phase-4-SBATCH-Running-BEAST.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-4-SBATCH-Running-BEAST.ipynb).
   * If running locally [Phase-4-GNU-Parallel-Running-BEAST.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-4-GNU-Parallel-Running-BEAST.ipynb). 
14. The directory `beast_outputs`. This houses all beast outputs (log files, .out files, tree files, etc.).
15. A copy of [Phase-5-Diagnosing-Outputs-and-Generate-Report.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-5-Diagnosing-Outputs-and-Generate-Report.ipynb)
   * If running via sbatch this will appear after shortly the directory `beast_outputs`.
   * If running locally this will appear after all the BEAST runs have finished. 


#### Diagnostics Report and BEAST_pype Report (summary of outputs)
Once all the BEAST runs have finished, the copy of [Phase-5-Diagnosing-Outputs-and-Generate-Report.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-5-Diagnosing-Outputs-and-Generate-Report.ipynb) needs to be run **manually**. Instructions for this are presented in the notebook itself.

Running will [Phase-5-Diagnosing-Outputs-and-Generate-Report.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-5-Diagnosing-Outputs-and-Generate-Report.ipynb) will generate:
* The 'outputs_and_reports' directory containing:
  * The merged log file 'merged.log'.
  * The merged tree file 'merged.trees'.
  * 'BEAST_runtimes.csv' a dataframe of the runtimes of BEAST 2 runs (scrapped from BEAST 2 screen output files).
  * The BEAST_pype-Report.ipynb notebook this contains summary figures and statistics of the results from running BEAST_pype.
  * The BEAST_pype-Report.html. This a html version of BEAST_pype-Report.ipynb with the code cells removed.
  * If you are running BEAST_pype on via sbatch the file 'BEAST_slurm_stats.csv' should appear. This is dataframe of various metrics recorded by slurm as it carried out your BEAST runs. 
  * The summary tree file '\*_summary_tree.nexus'.
  * The Tree-Report.ipynb notebook this contains summary figures and statistics of the trees from BEAST_pype.
  * The file '\*_summary_tree_data.csv' is a dataframe on each node and tip listed '\*_summary_tree.nexus', with fields starting with 'height' converted to a date (YYYY-MM-DD, format).
  * The Tree-Report.html. This a html version of Tree-Report.ipynb with the code cells removed.




### Checking on Progress
The progress of the MCMC BEAST 2 chains can be checked via opening the files
`run-with-seed-*.out` (* being the seed being used for that run).

If you [launched a workflow via slurm](Overview-of-running-workflows.md#running-on-hpc-via-sbatch), 
the slurm jobs running the workflow and BEAST can be checked open using:
```bash
   squeue --format="%.18i %.9P %.30j %.8u %.8T %.10M %.9l %.6D %R" --me
```


## Variations of the BDSKY-Serial Workflow

There several variations available for running the BDSKY-Serial Workflow.

### Variation 1: Running the Workflow in Full

![simple_workflow_full.png](image_files/simple_workflow_full.png)

The examples in the two sections below will run the variation of the workflow with
the parameters set in [parameters/sbatch_run_examples/BDSKY-Serial/full.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/sbatch_run_examples/BDSKY-Serial/full.yml) (for running via sbatch) and [parameters/locally_run_examples/BDSKY-Serial/full.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/locally_run_examples/BDSKY-Serial/full.yml) (for running locally). These examples will
also create the directory `Sbatch_Example_BDSKY_Serial_full` if running via sbatch or `Local_Example_BDSKY_Serial_full` if running locally. All the outputs from running the workflow will be saved in either of these files.

#### Running on a HPC via SBATCH
> **Note** before using parameters/sbatch_run_examples/BDSKY-Serial/full.yml: 
> If the SLURM schedular on the HPC you are using requires a partition to be named you will have uncommented the line beginning `#'--partition':` and add the name of a partition after the ': '. Likewise, you may have to do the same for `#'--account':`.

To run the full version of [BDSKY-Serial workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial.ipynb) from command line via slurm's `sbatch` enter the following command:
```bash
cd LOCATION_YOU_CLONED_THE_BEAST_PYPE_REPO_TO
sbatch run-workflow.slurm BDSKY-Serial parameters/sbatch_run_examples/BDSKY-Serial/full.yml
```

#### Running Locally
To run the full version of [BDSKY-Serial workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial.ipynb) from command line enter the following command:
```bash
cd LOCATION_YOU_CLONED_THE_BEAST_PYPE_REPO_TO
conda activate beast_pype
beast_pype run-workflow BDSKY-Serial parameters/locally_run_examples/BDSKY-Serial/full.yml
```

> **NOTE:** if the argument `max_threads` is not given in your parameter yml file when running locally,
> beast_pype will limit the maximum cores being used to all the available cores -1.
> The number of cores being used at one time depends on the phase of the workflow running.

### Variation 2: Running the Workflow with No Downsampling

![simple_workflow_full.png](image_files/simple_workflow_full.png)

You may not wish to perform downsampling when running the [BDSKY-Serial workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial.ipynb). This variation of the workflow allows you to do this.


### Modification to Input 


> **REMINDER:** You can alter a copy of `[parameters/Template_BDSKY-Serial.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/Template_BDSKY-Serial.yml) so no downsampling takes place. See [Setting up a parameter yml file](#setting-up-a-parameter-yml-file-) section above.

### Launching via Command Line
The examples in the two sections below will run the variation of the workflow with
the parameters set in [parameters/sbatch_run_examples/BDSKY-Serial/no-downsampling.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/sbatch_run_examples/BDSKY-Serial/no-downsampling.yml) (for running via sbatch) and [parameters/locally_run_examples/BDSKY-Serial/no-downsampling.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/locally_run_examples/BDSKY-Serial/no-downsampling.yml) (for running locally). These examples will
also create the directory `Sbatch_Example_BDSKY_Serial_no_downsampling` if running via sbatch or `Local_Example_BDSKY_Serial_no_downsampling` if running locally. All the outputs from running the workflow will be saved in either of these files.

#### Running on a HPC via SBATCH
> **Note** before using parameters/sbatch_run_examples/BDSKY-Serial/no-downsampling.yml: 
> If the SLURM schedular on the HPC you are using requires a partition to be named you will have uncommented the line beginning `#'--partition':` and add the name of a partition after the ': '. Likewise, you may have to do the same for `#'--account':`.


To run the 'no downsampling' version of the [BDSKY-Serial workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial.ipynb) from command line via slurm's `sbatch` enter the following command:
```bash
cd LOCATION_YOU_CLONED_THE_BEAST_PYPE_REPO_TO
sbatch run-workflow.slurm BDSKY-Serial parameters/sbatch_run_examples/BDSKY-Serial/no-downsampling.yml
```

#### Running Locally
To run the the 'no downsampling' version of the [BDSKY-Serial workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial.ipynb) from locally enter the following command:
```bash
cd LOCATION_YOU_CLONED_THE_BEAST_PYPE_REPO_TO
conda activate beast_pype
beast_pype run-workflow BDSKY-Serial parameters/locally_run_examples/BDSKY-Serial/no-downsampling.yml
```

> **NOTE:** if the argument `max_threads` is not given in your parameter yml file when running locally,
> beast_pype will limit the maximum cores being used to all the available cores -1.
> The number of cores being used at one time depends on the phase of the workflow running.

### Differences in Outputs

This variant of the [BDSKY-Serial workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial.ipynb) will then run the in the same manner as the full version but skip downsampling within Phase 2ii and completely miss Phases 2iii and 2iv. As such the following will be **MISSING** from the [Time Stamped directory](#time-stamped-directory):
* The fasta file containing downsampled sequences, `downsampled_sequences.fasta`.
* The csv file containing the metadata for the downsampled sequences, `downsampled_metadata.csv`.
* [Phase-2iii-IQTree-Building-with-Downsampled-Data.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-2i-IQTree-Building.ipynb)
* [Phase-2iii-IQTree-Correction-with-Downsampled-Data.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-2i-IQTree-Correction.ipynb) 
* [Phase-2iv-TreeTime-with-Downsampled-Data.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-2ii-TreeTime-and-Down-Sampling.ipynb) 
* 'downsampled_initial_tree' directory containing the outputs from phase 2iii and 2iv.

## Variation 3: Skip building an initial tree and use BEAST 2's initial tree instead

![simple_workflow_no_init_tree.png](image_files/simple_workflow_no_init_tree.png)

The full [BDSKY-Serial workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial.ipynb) creates an initial tree using IQTree and TreeTime (in phases 2i and 2ii, respectively) and uses the initial tree in generating a BEAST 2 xml from the template xml. This initial tree does speed up the convergence of MCMC chains when running BEAST 2. However, this is slightly against the spirit of MCMC analysis (see [BEAST 2 documentation](https://www.beast2.org/2014/07/28/all-about-starting-trees)).  For this reason we have created a variation of this workflow that skips building an initial tree and use BEAST 2's initial tree instead.


### Modification to Input 
[BDSKY-Serial workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial.ipynb)  can skip building the initial tree building phase if the line `use_initial_tree: False` is the parameter yml. See [parameters/sbatch_run_examples/BDSKY-Serial/no-initial-tree.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/sbatch_run_examples/BDSKY-Serial/no-initial-tree.yml) and [parameters/locally_run_examples/BDSKY-Serial/no-initial-tree.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/locally_run_examples/BDSKY-Serial/no-initial-tree.yml) for examples. 

> **REMINDER:** You can alter a copy of `[parameters/Template_BDSKY_Serial.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/Template_BDSKY_Serial.yml) so the initial tree building phase can be skipped. See [Setting up a parameter yml file](#setting-up-a-parameter-yml-file-) section above.

### Launching via Command Line
The examples in the two sections below will run the variation of the workflow with
the parameters set in [parameters/sbatch_run_examples/BDSKY-Serial/no-initial-tree.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/sbatch_run_examples/BDSKY-Serial/no-initial-tree.yml) (for running via sbatch) and [parameters/locally_run_examples/BDSKY-Serial/no-initial-tree.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/locally_run_examples/BDSKY-Serial/no-initial-tree.yml) (for running locally). These examples will
also create the directory `Sbatch_Example_BDSKY_Serial_no_initial_tree` if running via sbatch or `Local_Example_BDSKY_Serial_no_initial_tree` if running locally. All the outputs from running the workflow will be saved in either of these files.

#### Running on a HPC via SBATCH
> **Note** before using parameters/sbatch_run_examples/BDSKY-Serial/no-initial-tree.yml 
> If the SLURM schedular on the HPC you are using requires a partition to be named you will have uncommented the line beginning `#'--partition':` and add the name of a partition after the ': '. Likewise, you may have to do the same for `#'--account':`.

To run the full version of [BDSKY-Serial workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial.ipynb) from command line via slurm's `sbatch` enter the following command:
```bash
cd LOCATION_YOU_CLONED_THE_BEAST_PYPE_REPO_TO
sbatch run-workflow.slurm BDSKY-Serial parameters/sbatch_run_examples/BDSKY-Serial/no-initial-tree.yml
```

#### Running Locally
To run the full version of [BDSKY-Serial workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial.ipynb) from command line enter the following command:
```bash
cd LOCATION_YOU_CLONED_THE_BEAST_PYPE_REPO_TO
conda activate beast_pype
beast_pype run-workflow BDSKY-Serial parameters/locally_run_examples/BDSKY-Serial/no-initial-tree.yml
```

> **NOTE:** if the argument `max_threads` is not given in your parameter yml file when running locally,
> beast_pype will limit the maximum cores being used to all the available cores -1.
> The number of cores being used at one time depends on the phase of the workflow running.

### Differences in Outputs
This variant of the [BDSKY-Serial workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial.ipynb) will then run the in the same manner as the full version but miss Phases 2i to 2iv. As such the following will be **MISSING** from the [Time Stamped directory](#time-stamped-directory):
* [Phase-2i-IQTree.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-2i-IQTree-Building.ipynb)
* [Phase-2i-IQTree-Correction.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-2i-IQTree-Correction.ipynb) 
* [Phase-2ii-TreeTime-and-Down-Sampling.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-2ii-TreeTime-and-Down-Sampling.ipynb) 
* 'initial_trees' directory containing the outputs from phase 2i to 2ii.
* The fasta file containing downsampled sequences, `downsampled_sequences.fasta`.
* The csv file containing the metadata for the downsampled sequences, `downsampled_metadata.csv`.
* [Phase-2iii-IQTree-Building-with-Downsampled-Data.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-2i-IQTree-Building.ipynb)
* [Phase-2iii-IQTree-Correction-with-Downsampled-Data.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-2i-IQTree-Correction.ipynb) 
* [Phase-2iv-TreeTime-with-Downsampled-Data.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-2ii-TreeTime-and-Down-Sampling.ipynb) 
* 'downsampled_initial_tree' directory containing the outputs from phase 2iii and 2iv.

## Variation 4: Using a ready to go xml

![simple_workflow_xml_ready.png](image_files/simple_workflow_xml_ready.png)

You may have a BEAST xml that you wish to run directly with the [BDSKY-Serial workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial.ipynb).  

### Modification to Input
This can be done by adding the variable `ready_to_go_xml` with the path to that BEAST xml in the parameter yml file.  
See [parameters/sbatch_run_examples/BDSKY-Serial/xml-ready-to-go.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/sbatch_run_examples/BDSKY-Serial/xml-ready-to-go.yml) and [parameters/locally_run_examples/BDSKY-Serial/xml-ready-to-go.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/locally_run_examples/BDSKY-Serial/xml-ready-to-go.yml) for examples. 

> **REMINDER:** You can alter a copy of `[parameters/Template_BDSKY_Serial.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/Template_BDSKY_Serial.yml) so a [ready-to-go-xml](Glossary-of-Terms.md#ready-to-go-xml) can be used. See [Setting up a parameter yml file](#setting-up-a-parameter-yml-file-) section above.

### Launching via Command Line
The examples in the two sections below will run the variation of the workflow with
the parameters set in [parameters/sbatch_run_examples/BDSKY-Serial/xml-ready-to-go.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/sbatch_run_examples/BDSKY-Serial/xml-ready-to-go.yml) (for running via sbatch) and [parameters/locally_run_examples/BDSKY-Serial/xml-ready-to-go.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/locally_run_examples/BDSKY-Serial/xml-ready-to-go.yml) (for running locally). These examples will
also create the directory `Sbatch_Example_BDSKY_Serial_xml_ready_to_go` if running via sbatch or `Local_Example_BDSKY_Serial_xml_ready_to_go` if running locally. All the outputs from running the workflow will be saved in either of these files.

#### Running on a HPC via SBATCH
> **Note** before using parameters/sbatch_run_examples/BDSKY-Serial/xml-ready-to-go.yml
> If the SLURM schedular on the HPC you are using requires a partition to be named you will have uncommented the line beginning `#'--partition':` and add the name of a partition after the ': '. Likewise, you may have to do the same for `#'--account':`.

To run the xml-ready-to-go version of [BDSKY-Serial workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial.ipynb) from command line via slurm's `sbatch` enter the following command:
```bash
cd LOCATION_YOU_CLONED_THE_BEAST_PYPE_REPO_TO
sbatch run-workflow.slurm BDSKY-Serial parameters/sbatch_run_examples/BDSKY-Serial/xml-ready-to-go.yml
```

#### Running Locally
To run the xml-ready-to-go version of [BDSKY-Serial workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial.ipynb) from command line enter the following command:
```bash
cd LOCATION_YOU_CLONED_THE_BEAST_PYPE_REPO_TO
conda activate beast_pype
beast_pype run-workflow BDSKY-Serial parameters/locally_run_examples/BDSKY-Serial/xml-ready-to-go.yml
```

> **NOTE:** if the argument `max_threads` is not given in your parameter yml file when running locally,
> beast_pype will limit the maximum cores being used to all the available cores -1.
> The number of cores being used at one time depends on the phase of the workflow running.

### Differences in Outputs
This variant of the [BDSKY-Serial workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial.ipynb) will then run the in will miss phases 2-3 and copy the xml you provided into the **time stamped** directory and use it for running the rest of the [BDSKY-Serial workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial.ipynb). As such the following will be **MISSING** from the [Time Stamped directory](#time-stamped-directory):
* [Phase-2i-IQTree.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-2i-IQTree-Building.ipynb)
* [Phase-2i-IQTree-Correction.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-2i-IQTree-Correction.ipynb) 
* [Phase-2ii-TreeTime-and-Down-Sampling.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-2ii-TreeTime-and-Down-Sampling.ipynb) 
* 'initial_trees' directory containing the outputs from phase 2i to 2ii.
* The fasta file containing downsampled sequences, `downsampled_sequences.fasta`.
* The csv file containing the metadata for the downsampled sequences, `downsampled_metadata.csv`.
* [Phase-2iii-IQTree-Building-with-Downsampled-Data.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-2i-IQTree-Building.ipynb)
* [Phase-2iii-IQTree-Correction-with-Downsampled-Data.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-2i-IQTree-Correction.ipynb) 
* [Phase-2iv-TreeTime-with-Downsampled-Data.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-2ii-TreeTime-and-Down-Sampling.ipynb) 
* 'downsampled_initial_tree' directory containing the outputs from phase 2iii and 2iv.
* [Phase-3-Gen-BDSKY-xml.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-3-Gen-BDSKY-xml.ipynb)