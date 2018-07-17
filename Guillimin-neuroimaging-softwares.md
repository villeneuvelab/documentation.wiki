# Access neuroimaging softwares

When you are logged into guillimin, you can use the `module` function to easily adding or removing directories to your `PATH` environment variable. This means you'll have access to softwares already installed on the server.

["Using modules", Compute Canada documentation][modules-doc]

Note : matlab toolboxes are now loaded through `module`. You still can load toolboxes through `~/matlab/startup.m` but it will take over the module configuration.

## guillimin

ssh address : `guillimin.calculquebec.ca`

Each time you connect to the server, type these lines:

```
module use /sf1/project/yai-974-aa/local/modulefiles
module load VilleneuveLab
```

## guillimin-p3

This is the new server of the lab.

ssh address: `guillimin-p3.calculquebec.ca`

Each time you connect to the server, type these lines:

```
source /software/soft.computecanada.ca.sh
export VL_QUARANTINE_DIR="/sf1/project/yai-974-aa/quarantine"
module use ${VL_QUARANTINE_DIR}/modulefiles
module load VilleneuveLab
```

#### Optional

To automatically load the default softwares, it is possible to add the following lines at the end of your `~/.bashrc` file. This file is loaded each time you connect to guillimin.

```
if [ -z "$BASHRC_READ" ]; then
   export BASHRC_READ=1
   # Place the previous commands here
fi
```

# Default softwares in VilleneuveLab module

`module help VilleneuveLab`

[modules-doc]: https://docs.computecanada.ca/wiki/Utiliser_des_modules/en