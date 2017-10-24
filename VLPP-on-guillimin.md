## Setting up you environment

The pipeline and its dependencies are already installed on `guillimin`. To be able to use it, you have to setup your environment correctly. Please, follow the instructions in the  **_Modules_** and **_Matlab_** sections of [this page][guillimin-softs]

Do not forget to do the **_Example for spm_** section to have access to **SPM12**.

## Launch with several participants

You need to create a new directory in wich you will run all the commands for the processing, for example:

```
mkdir pet_processing
cd pet_processing
```

In this example, we suppose that your data have this structure:

```
/path
  |--freesurfer
    |--subject_00_type1
    |--subject_01_type1
/other_path
  |--pet
    |--subject_00_20170308
      |--NAV_subject_00_20170308_1435.mnc
    |--subject_01_20170315
      |--NAV_subject_01_20170315_1126.mnc
```

#### Configuration file

You need to create a config.cfg inside a `code` directory and edit this file to indicate the dataset name.

```
mkdir code
touch code/config.cfg
nano code/config.cfg
```

```
dataset = "PAD"
```

If you want to change the [default parameters][vlpp-default], add the information inside this file. Example:

```
dataset = "DIAN"
pet2anat {
    pet {
        fwhm = 5
        mask = "gmwm"
    }
    centiloid {
        fwhm = 5
        mask = null
    }
}
```

#### Participants file

With the kind of structure (describe above) you have to create a `participants.tsv` file with at least 3 columns. A tsv (tabulation-separated values) file is the same as a csv file but tabulation is used to separated data.

| participant_id | fs_dir | pet_dir |
| --- | --- | --- |
| s00 | subject_00_type1 | subject_00_20170308 |
| s01 | subject_01_type1 | subject_01_20170315 |

If participants have session, it is possible to add a `session_id` column.

## `vlpp-batch`

The tool `vlpp-batch` is a helper for submitting the pipeline through `qsub`.

```
usage: vlpp-batch [-h] [-p PET_DIR] [-f FS_DIR] -t TSV [-r RAPID]
                  [-w WALLTIME] [--pet_pattern PET_PATTERN] [-m MODE] [--dry]


optional arguments:
  -h, --help            show this help message and exit
  -p PET_DIR, --pet_dir PET_DIR
                        Base directory for all of your PET data
  -f FS_DIR, --fs_dir FS_DIR
                        Base directory for all of your freesurfer data
  -t TSV, --tsv TSV     A tsv file describing your participants
  -r RAPID, --rapid RAPID
                        Your RAPid number on guillimin
  -w WALLTIME, --walltime WALLTIME
                        Set walltime
  --pet_pattern PET_PATTERN
                        Set pattern to match pet file
  -m MODE, --mode MODE  How to search for pet data: dian, pad
  --submit              Submit the qsub scripts

```

With the data structure of the example, here is how to launch vlpp-batch:

`vlpp-batch -f /path/freesurfer -p /other_path/pet -t participants.tsv`

This will create qsub scripts inside the code directory. You can submit them directly with the `--submit` option but it is best practice to review them before.

You can check the status of your jobs with `qstat -u <your-username>`. See [this page][guillimin-job] to know more.

#### For known dataset

For PAD and DIAN dataset, base freesurfer and PET directories are already known. You can simply launch vlpp-batch like this:

```
vlpp-batch -t participants.tsv -m pad
or
vlpp-batch -t participants.tsv -m pad --submit
```

## `vlpp-qa`

When all the subjects are processed, launch this script from the same directory to produce Quality Assessment dashboards.

## `vlpp-extract-stats`

When all the subjects are processed, launch this script from the same directory to extract the means into one convenient file. It will be located inside the `stats` directory.

`vlpp-extract-stats`

[guillimin-job]: http://www.hpc.mcgill.ca/index.php/starthere/81-doc-pages/91-guillimin-job-submit#h1-job-management-commands
[guillimin-softs]: https://github.com/villeneuvelab/documentation/wiki/Guillimin-neuroimaging-softwares
[vlpp-default]: https://github.com/villeneuvelab/vlpp/blob/master/config/default.config