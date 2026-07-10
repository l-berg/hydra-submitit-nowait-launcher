# Launch SLURM jobs from hydra configs

This is a fork of the [hydra submitit launcher plugin](https://github.com/facebookresearch/hydra/tree/7b54c118068c2cb1200a2d17046b2360c04af0cd/plugins/hydra_submitit_launcher).

The original plugin allows specifying Slurm `sbatch` options in hydra configs and submitting jobs to Slurm when using the `-m` option.
By default, the plugin waits for the jobs to finish before exiting.

This fork adds the following functionality: When submitting a job to Slurm, rather than waiting for the job to finish (or manual intervention via CTRL-C), return immediately.
This greatly improves scriptability.
