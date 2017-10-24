# Access neuroimaging softwares

When you are logged into guillimin (`ssh -Y <your-username>@guillimin.hpc.mcgill.ca`), You can use the `module` function to easily adding or removing directories to your `PATH` environment variable. For the lab, a `VilleneuveLab` module exists. You also need to follow the instructions in the [matlab](https://github.com/villeneuvelab/documentation/wiki/Guillimin-neuroimaging-softwares#matlab) section to correctly setup your environment.

## Modules

Each time you connect to the server, type these lines:

```
module use /sf1/project/yai-974-aa/local/modulefiles
module load VilleneuveLab
```

You can see which modules are loaded with `module list`

#### Optional

To automatically load the default softwares, it is possible to add the following lines at the end of your `~/.bashrc` file. This file is loaded each time you connect to guillimin.

```
module use /sf1/project/yai-974-aa/local/modulefiles
if [ -z "$BASHRC_READ" ]; then
    export BASHRC_READ=1
    module load VilleneuveLab
fi
```

## Matlab

In your `HOME`, create a `~/matlab/startup.m` file with all the toolboxes you want to install. Matlab will look into this file at each startup. You can use `nano` to edit the file directly on the cluster.

```
mkdir ~/matlab
touch ~/matlab/startup.m
nano ~/matlab/startup.m
```

### Example for spm

Content to add to `~/matlab/startup.m` to be able to use spm.

```
spmpath='/sf1/project/yai-974-aa/local/matlab_tb/spm/v12';
if (exist(spmpath) == 7)
    addpath(spmpath);
end
clear spmpath;
```

Several versions of spm are installed on guillimin. Have a look into this directory to know more: `/sf1/project/yai-974-aa/local/matlab_tb/spm`

# Default softwares in VilleneuveLab module

- ANTs: 2.1.0
- freesurfer: 5.3.0
- fsl: 5.0.9
- ITK: 4.11.0
- matlab: R2016b (TAH McGill licenses)
- miniconda: 4.3
- mricron: 20121227
- niak
- PETPVC: 1.1.0
- vlpp (VilleneuveLab Pet Pipeline)