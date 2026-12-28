---
date: 2026-12-28T18:00:00-05:00
categories:
    - Maintenance
    - Known Issues
    - Releases
---

# Using Singularity on Cheaha Compute Nodes

Singularity is now installed locally on every Cheaha compute node. You can run the `singularity` command directly in Slurm batch jobs and interactive compute sessions without first loading a Singularity module. The installed version is the `singularity-ce version 4.1.2-1.el7`.

<!-- more -->

## Update Job Scripts

Remove the `module load` line for Singularity, including any version specified on that line. Keep the command that runs your container and any module loads required by other software in your workflow.

For example, if your job script contains these lines:

```bash
module load Singularity
singularity exec analysis.sif Rscript analysis.R
```

Keep only the command that runs the container:

```bash
singularity exec analysis.sif Rscript analysis.R
```

The same change applies to interactive use. Once your session starts on a compute node, you can run your usual `singularity` command directly in a terminal.

## Impact on Existing Workflows

If your script already calls `singularity` directly, you can continue using it as written. You can also keep your existing `.sif` image, image path, and command line arguments. Removing the module load does not require rebuilding your container image.

If your workflow previously loaded a **specific Singularity version**, it will now use the version installed on the compute node. To check that version, run the following command from an interactive compute session or include it in your job script:

```bash
singularity --version
```

If your workflow depends on a particular version of singularity and is incompatible with the up-to-date version on the compute nodes, test a sample job before submitting a larger batch. If you encounter an error, please share the output of `singularity --version`, the container command, and the error message with us at [Research Computing](../../../../help/support.md#how-do-i-create-a-support-ticket).
