The future server of the lab will be integrated to the future beluga cluster of Calcul Québec.

It's already possible to test the software stack of the future servers with :

`source /software/soft.computecanada.ca.sh`

You can test all the Villeneuve Lab neuroimaging softwares on the new Huawei nodes with

```
source /software/soft.computecanada.ca.sh
export QUARANTINE_DIR="/sf1/project/yai-974-aa/quarantine"
module use ${QUARANTINE_DIR}/modulefiles
module load VilleneuveLab
```

**VilleneuveLab-future is on development**

If you have time, please test and report bugs !

## Known issues

- `niak` won't work because one of its dependencies is `singularity`. `singularity` is not yet install in `/software/soft.computecanada.ca.sh` for security reason but will be in the future.
- guillimin's login nodes are one or two generations behind the future servers. The compilation may generate
binary slightly less performant. A second compilation will be always possible.