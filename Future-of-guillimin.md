The future server of the lab will be integrated to the future beluga cluster of Calcul Québec.

It's already possible to test the software stack of the future servers with :

`source /software/soft.computecanada.ca.sh`

You can test all the Villeneuve Lab neuroimaging softwares with

```
source /software/soft.computecanada.ca.sh
module use /sf1/project/yai-974-aa/local/modulefiles
module load VilleneuveLab-future
```

**VilleneuveLab-future is on development**

If you have some time, please test and report bugs !

## Known issues

- `niak` won't work because one of its dependencies is `singularity`. `singularity` is not yet install in `/software/soft.computecanada.ca.sh` for security reason but will be in the future.
- guillimin's login nodes are one or two generations behind the future servers. The compilation may generate
binary slightly less performant. A second compilation will be always possible.