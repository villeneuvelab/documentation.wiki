## Main directories

- `dataset`: Sets of neuroimaging and/or behavioural data
- `local`: Software directory
- `users`: Users directory
- `projects`: Shared directory for multi-users projects

## dataset

Each directory contains a dataset, read and write permissions are set for each folder.  See [projects section](#projects) for more information managing linux permissions.

General example of the dataset folder where `DIAN` folder is only accessible for specific users:

```
- dataset
  - DIAN 🔒
  - HCP
    - sourcedata
    - derivatives
      - freesurfer
      - niak
  - PreventAD
    - Young
      - sourcedata
      - derivatives
        - freesurfer
        - niak
    - Old_PAD
    - Old_HC
    - Old_MCI
```

#### Brain Imaging Data Struture

We try to follow the Brain Imaging Data Structure ([BIDS][bids-specs]: http://bids.neuroimaging.io/#download) in each folder. Please follow the link to learn more about this structure.

Quickly, here is an example of BIDS dataset:

```
- HCP
  - sourcedata        > DICOM files
  - sub-A00           > NIfTI and json files for A00 subject
  - sub-A01           > NIfTI and json files for A01 subject
  - sub-A02           > NIfTI and json files for A02 subject
  - derivatives       > derivatives data like `niak` pipeline
    - freesurfer
    - niak
  - participants.tsv  > participants informations
```

## local

This directory contains softwares installed for the Villeneuve laboratory.

To automatically load the default software, add these lines to your `~/.bashrc` file. This file is loaded each time you connect to guillimin.

```
module use /sf1/project/yai-974-aa/local/modulefiles
module load VilleneuveLab
```

See `module help VilleneuveLab` to print default loaded modules.

See `module avail` to print exhaustive list of softwares available on `guillimin`

[Using the function module (ComputeCanada documentation)](https://docs.computecanada.ca/wiki/Utiliser_des_modules/en)

#### Matlab

Create a `~/matlab/startup.m` file with all the toolboxes you want to install. Matlab will look into this file at each startup.

##### Example for spm

Content of `~/matlab/startup.m` to automatically load spm12 from the local directory :

```
spmpath='/sf1/project/yai-974-aa/local/matlab_tb/spm/v12';
if (exist(spmpath) == 7)
    addpath(spmpath);
end
clear spmpath;
```

Several versions of spm are installed on guillimin. Please have a look into this directory: `/sf1/project/yai-974-aa/local/matlab_tb/spm`

## users

Each user gets his own directory to perform their research. Some space restriction will be set in the future internally at the lab.

You can check [guillimin policy][guillimin-disk-space] for disk space. For your home and scratch file directories, please use the command `myquota`.  For the Villeneuve Lab project directory, please use the command `prquota`.

#### Recommandations

- if possible, your directory is your login on guillimin
- make sure your directory is under Villeneuve Lab group
  - `chgrp -R yai-974-01 <your-user-directory>`
- make sure each file and sub-directory will be create under this group
  - `chmod g+s <your-user-directory>`

## projects

When several users work on a project, You can created a directory for each project and manage permissions.

- To check the permissions of your directory
  - `ls -l` or `getfacl <your-project-directory>`
- Example of changing the access of your directory
  - remove read access from other: `chmod o-r <your-project-directory>`
  - add all access to group: `chmod g+rwx <your-project-directory>`
- It's possible to add access to a specific user only
  - `setfacl -m u:<user-login>:rwx <your-project-directory>`

[Tutorial on linux permissions](https://github.com/villeneuvelab/documentation/wiki/Linux-permissions), here is a chart to remind you how linux permissions work.

![linux-permissions][linux-permissions]

#### Recommandations

- make sure your directory is under Villeneuve Lab group
  - `chgrp -R yai-974-01 <your-project-directory>`
- make sure each sub-directory will be created under this group
  - `chmod g+s <your-project-directory>`

[guillimin-doc]: http://www.hpc.mcgill.ca/index.php/starthere
[guillimin-disk-space]: http://www.hpc.mcgill.ca/index.php/starthere/81-doc-pages/87-disk-space
[bids-specs]: http://bids.neuroimaging.io/#download
[linux-permissions]: https://github.com/villeneuvelab/documentation/raw/master/doc/wiki/data/mode.png
[ressource]: https://assets.digitalocean.com/articles/linux_basics/mode.png
 