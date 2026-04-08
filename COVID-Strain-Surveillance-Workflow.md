# Objectives 
- The [COVID Strain Surveillance Workflow](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflows/COVID-Strain-Surveillance.ipynb) makes comparisons between a dominant resident (DR) stain and Variant of Interest strains (VOIs) of COVID-19, using the BDSKY-Serial model.
- The [COVID Strain Surveillance Workflow](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflows/COVID-Strain-Surveillance.ipynb) acts as a wrapper for the [BDSKY-Serial Comparative workflow](https://github.com/m-d-grunnill/BEAST_pype/wiki/BDSKY-Serial-Comparative-Workflow).

# Running an Example of the [COVID Strain Surveillance Workflow](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflows/COVID-Strain-Surveillance.ipynb). 
The examples in the two sections below will run the variation of the workflow with
the parameters set in [parameters/sbatch_run_examples/COVID-Strain-Surveillance.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/sbatch_run_examples/COVID-Strain-Surveillance.yml) (for running via sbatch) and [parameters/locally_run_examples/COVID-Strain-Surveillance.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/locally_run_examples/COVID-Strain-Surveillance.yml) (for running locally). These examples will
also create the directory `Sbatch_Example-COVID-Surveillance` if running via sbatch or `Local_Example-COVID-Surveillance` if running locally. All the outputs from running the workflow will be saved in either of these files.

#### Running on a HPC via SBATCH
> **Note** before using parameters/sbatch_run_examples/COVID-Strain-Surveillance.yml: 
> If the SLURM schedular on the HPC you are using requires a partition to be named you will have uncommented the line beginning `#'--partition':` and add the name of a partition after the ': '. Likewise, you may have to do the same for `#'--account':`.

To run the [COVID Strain Surveillance Workflow](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflows/COVID-Strain-Surveillance.ipynb)  from command line via slurm's `sbatch` enter the following command:
```bash
cd LOCATION_YOU_CLONED_THE_BEAST_PYPE_REPO_TO
sbatch run-workflow.slurm COVID-Strain-Surveillance parameters/sbatch_run_examples/COVID-Strain-Surveillance.yml
```

#### Running Locally
To run the [COVID Strain Surveillance Workflow](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflows/COVID-Strain-Surveillance.ipynb) from command line enter the following command:
```bash
cd LOCATION_YOU_CLONED_THE_BEAST_PYPE_REPO_TO
conda activate beast_pype
beast_pype run-workflow COVID-Strain-Surveillance parameters/locally_run_examples/COVID-Strain-Surveillance.yml
```

> **NOTE:** if the argument `max_threads` is not given in your parameter yml file when running locally,
> beast_pype will limit the maximum cores being used to all the available cores -1.
> The number of cores being used at one time depends on the phase of the workflow running.


# Differences from [BDSKY-Serial Comparative Workflow](https://github.com/m-d-grunnill/BEAST_pype/wiki/BDSKY-Serial-Comparative-Workflow)

## Parametrization

As with the other workflows a template parameter yml has being provided for the [COVID Strain Surveillance Workflow](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflows/COVID-Strain-Surveillance.ipynb), see [Template_COVID-Strain-Surveillance.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/Template_COVID-Strain-Surveillance.yml). Comparing [Template_COVID-Strain-Surveillance.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/Template_COVID-Strain-Surveillance.yml) with template parameter yml file for [BDSKY-Serial Comparative workflow](https://github.com/m-d-grunnill/BEAST_pype/wiki/BDSKY-Serial-Comparative-Workflow), [Template_BDSKY-Serial-Comparative.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/Template_BDSKY-Serial-Comparative.yml), reveals the differences between these two workflows' parametrization.

###  Defining XML Sets (Partitioning Data for various strains of COVID)

The first major difference being how the [COVID Strain Surveillance Workflow](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflows/COVID-Strain-Surveillance.ipynb) defines xml sets. [COVID Strain Surveillance Workflow](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflows/COVID-Strain-Surveillance.ipynb) assumes that the [xml_sets](Glossary-of-Terms.md#xml-set) being used relate to strains of COVID-19. As such, data is segregated into [xml_sets](Glossary-of-Terms.md#xml-set) using the following:
| Parameter       | Definition                                                                                                                                                                                                        |
| -----------------| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| lineage_field   | Field in metadata listing the lineage name of a sequence.                                                                                                                                                         |
| dr_strain       | Name of dominant resident (DR) lineage.                                                                                                                                                                           |
| voi_strains     | Names of Variant Of Interest (VOI) lineages.                                                                                                                                                                      |
| sub_lineage_map | Dictionary defining sub lineages of dr_strain and voi_strains. This is so multiple sub-lineages can be included within the same lineage, e.g. `LP.8.1`, `LP.8.1.2` and `LP.8.1.11` being included under `LP.8.1`. |

The [COVID Strain Surveillance Workflow](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflows/COVID-Strain-Surveillance.ipynb) uses the parameters above to generate the xml_set_definitions parameter used in the [BDSKY-Serial Comparative workflow](https://github.com/m-d-grunnill/BEAST_pype/wiki/BDSKY-Serial-Comparative-Workflow). When generating xml_set_definitions prepends `DR_` to the name of the xml_set corresponding to the DR stain and prepends `VOI_` on the VOI strain xml_sets.

### BDSky Options

The other major difference in parameterization for [COVID Strain Surveillance Workflow](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflows/COVID-Strain-Surveillance.ipynb) is in the BDSky Options. Here, the parameters from the [BDSKY-Serial Comparative workflow](https://github.com/m-d-grunnill/BEAST_pype/wiki/BDSKY-Serial-Comparative-Workflow) `rt_dims`, `rt_partitions`, `sampling_prop_dims` and `sampling_prop_partitions` are replaced with:


| Parameter                    | Definition                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| ------------------------------| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| rt_partition_freq            | Instructions for setting rt_partition dates, going backwards from the youngest date in all the metadata (all xml_sets/strains). For VOI strains the endpoint is the youngest date out of the oldest dates for each of the VOI strains' metadata. For the DR strain the last partition goes backwards one more 'unit' multiplied by 'every' from the VOI strains. Alternatively, you can set the DR strain last partition by including 'dr_extra_offset' with its own 'unit' and 'amount'.            |
| sampling_prop_partition_freq | Instructions for setting sampling_prop_partition dates, going backwards from the youngest date in all the metadata (all xml_sets/strains). For VOI strains the endpoint is the youngest date out of the oldest dates for each of the VOI strains' metadata. For the DR strain the last partition goes backwards one more 'unit' multiplied by 'every' from the VOI strains. Alternatively, you can set the DR strain last partition by including 'dr_extra_offset' with its own 'unit' and 'amount'. |

The parameter rt_partition_freq is used to generate the parameter rt_partitions for the [BDSKY-Serial Comparative workflow](https://github.com/m-d-grunnill/BEAST_pype/wiki/BDSKY-Serial-Comparative-Workflow). Likewise, sampling_prop_partition_freq is used generate the parameter sampling_prop_partitions. When using [COVID Strain Surveillance Workflow](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflows/COVID-Strain-Surveillance.ipynb) the parameters rt_dims and sampling_prop_dims [BDSKY-Serial Comparative workflow](https://github.com/m-d-grunnill/BEAST_pype/wiki/BDSKY-Serial-Comparative-Workflow) remain None values.

### Final Report Settings

The final set of changes in the parameterization of [COVID Strain Surveillance Workflow](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflows/COVID-Strain-Surveillance.ipynb) is in the Final Report Settings. The parameter parameters_report_template is missing, as the [COVID Strain Surveillance Workflow](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflows/COVID-Strain-Surveillance.ipynb) always uses the [COVID Strain Surveillance parameter report template](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/report_templates/COVID-Strain-Surveillance.ipynb). The parameter xml_set_label has a default value of `COVID Strain` reflecting the purpose of this workflow.   

## Outputs 

There are two differences in the output of [COVID Strain Surveillance Workflow](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflows/COVID-Strain-Surveillance.ipynb) compared to [BDSKY-Serial Comparative workflow](https://github.com/m-d-grunnill/BEAST_pype/wiki/BDSKY-Serial-Comparative-Workflow):
1. The first file to appear the 'time stamped' directory will be a running copy of [COVID-Strain-Surveillance.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflows/COVID-Strain-Surveillance.ipynb). This is followed by a running copy of [BDSKY-Serial-Comparative.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb). The other files appear as described in [BDSKY-Serial Comparative workflow](https://github.com/m-d-grunnill/BEAST_pype/wiki/BDSKY-Serial-Comparative-Workflow).
2. As mentioned above the [COVID Strain Surveillance parameter report template](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/report_templates/COVID-Strain-Surveillance.ipynb) is used to generate the file `BEAST_pype-Report.ipynb` in the directory `outputs_and_reports`.

