# GPUs

## Available Devices

Cheaha now has NVIDIA A100 and H200 GPUs available for computational workflows that support GPU acceleration. The following table summarizes the specifications of available GPUs by architecture on Cheaha. For more information on available GPU nodes and resources, see our [Hardware Summary](../hardware.md#summary).

{{ read_csv('cheaha/slurm/res/gpu_devices.csv', keep_default_na=False) }}

For more information on these nodes, see the [Details](../hardware.md#details) section.

## Scheduling GPUs

To submit a job with one or more GPUs, you will need to specify the GPU type and the number of GPUs required for your job. Slurm automatically assigns your job the appropriate resources based on your request.

When requesting a job using `sbatch`, you will need to include the Slurm flag `--gres=gpu:GPU_TYPE:#` or `--gpus=TYPE:#`. Replace `#` with the number of GPUs you need. Quotas and constraints are available on our [Hardware Summary](../hardware.md#summary)

<!-- markdownlint-disable MD046 -->
!!! note

    It is suggested that at least 2 CPUs are requested for every GPU to begin with. The user should monitor and adjust the number of cores on subsequent job submissions if necessary. Look at [Managing Jobs](./job_management.md#managing-jobs) for more information. You no longer need to specify a partition when submitting a job. Slurm will automatically assign available resources according to your request. Jobs that specify a partition will be rejected at submission.

<!-- markdownlint-enable MD046 -->

### Examples of Slurm GPU Requests

| Slurm directive                        | Description                                    |
| -------------------------------------- | ---------------------------------------------- |
| `--gres=gpu:a100:1` or `--gpus=a100:1` | Request one A100 GPU per node.                 |
| `--gres=gpu:a100:2` or `--gpus=a100:2` | Request two A100 GPUs per node.                |
| `--gres=gpu:h200:1` or `--gpus=h200:1` | Request one H200 GPU per node.                 |
| `--gres=gpu:h200:4` or `--gpus=h200:4` | Request four H200 GPUs per node.               |
| `--gres=gpu:h200:8` or `--gpus=h200:8` | Request eight H200 GPUs per node.              |
| `--nodes=1 --gpus=h200:2`              | Request two H200 GPUs for a job using one node.|

<!-- markdownlint-disable MD046 -->
!!! important

    The `--gres=gpu` directive specifies the number of GPUs requested per node, while `--gpus` specifies the total number of GPUs requested for the entire job. Both directives produce the same GPU allocation for single-node jobs. For multi-node jobs, use `--gres=gpu:TYPE:#` or `--gpus-per-node=TYPE:#` to request a specific number of GPUs on each node specified by `--nodes=#`. For example, `--nodes=2 --gres=gpu:h200:4` requests eight H200 GPUs in total, four per node, while `--nodes=2 --gpus=h200:4` requests four H200 GPUs in total across both nodes.

<!-- markdownlint-enable MD046 -->

### GPU Job Example

The following example requests one H200 GPU, four CPU cores and 16 GB of system memory for 10 minutes.

```bash

#!/bin/bash

    #SBATCH --job-name=gpu-test
    #SBATCH --nodes=1
    #SBATCH --ntasks=1
    #SBATCH --cpus-per-task=4
    #SBATCH --gres=gpu:h200:1
    #SBATCH --mem=16G
    #SBATCH --time=00:10:00
    #SBATCH --output=%x_%j.out
    #SBATCH --error=%x_%j.err

    nvidia-smi
```

Save the script as gpu_test.sh and submit it using the following command from the login node.

`sbatch gpu_test.sh`

Once the job completes, review the output file to confirm that the requested GPU was available to your job.

You can also run an interactive GPU job using the `srun` command and the following Slurm parameters

`srun --nodes=1 --ntasks=1 --cpus-per-task=4 --gres=gpu:h200:1 --mem=16G --time=01:00:00 --pty /bin/bash`

Once your interactive session starts, run the following command to view the allocated GPU.

`nvidia-smi`

### Accessing GPUs in Apptainer (Formerly Singularity) Containers

If you are running a GPU-enabled software inside an [Apptainer container](../../workflow_solutions/getting_containers.md#containers-on-cheaha), you must include the `--nv` flag with your `apptainer exec` or `apptainer run` command. This ensures that the container has access to the host system’s GPU drivers and CUDA libraries. To verify that your container can access the GPUs allocated to your job, run the following from a compute node.

`apptainer exec --nv container.sif nvidia-smi`

You can also run a python script within the container with the command

`apptainer exec --nv container.sif python python_file.py`

<!-- markdownlint-disable MD046 -->
!!! note

    Existing Singularity images should continue to work with Apptainer. The `singularity` command remains available for compatibility with existing workflows.

<!-- markdownlint-enable MD046 -->

For more details, refer to the section, [Running Apptainer Containers With GPU Support](../../workflow_solutions/getting_containers.md#running-singularity-containers-with-gpu-support)

### Making the Most of GPUs

#### Ensuring IO Performance With GPUs

If you are using GPUs, then we strongly recommend moving your input files to [local scratch](../../data_management/storage/cheaha_storage_gpfs/local_scratch.md). Local scratch on the GPU nodes are fast, as they are striped solid state drives (SSDs) and are have enough throughput to keep the GPUs busy. Network storage systems, including [network scratch](../../data_management/storage/cheaha_storage_gpfs/network_scratch.md), [project directories](../../data_management/storage/cheaha_storage_gpfs/project_directories.md), and [individual directories](../../data_management/storage/cheaha_storage_gpfs/individual_directories.md), have lower throughput. To optimize GPU efficiency, use local scratch. For jobs and workflows that create temporary files, please set the `TMPDIR`, `TMP` or its equivalents within your job script to local scratch.

`export TMPDIR=/scratch/local`

Please see our [Local Scratch page](../../data_management/storage/cheaha_storage_gpfs/local_scratch.md) for more details and a template script.

#### Using Multiple GPUs

<!-- markdownlint-disable MD046 -->
!!! note

    When requesting multiple GPUs, you will need to consider the relationship between the number of GPUs, tasks and CPUs required by your application. See the table in [Examples of Slurm GPU Requests](#examples-of-slurm-gpu-requests) for guidance.
<!-- markdownlint-enable MD046 -->

Some applications support distributing computational workloads across multiple GPUs. Before requesting additional GPUs, review your application's documentation to determine whether it supports multiple GPUs and how to configure your workflow to use them.

When requesting multiple GPUs, use the `--gres=gpu:TYPE:#` directive to specify the type and number of GPUs required per node. Replace `TYPE` with either `a100` or `h200` and `#` with the number of GPUs you need. Alternatively, you can use the `--gpus=TYPE:#` directive to specify the total number of GPUs required for the entire job. When using `--gpus`, remember to specify the number of nodes using `--nodes=#`.

The number of tasks and CPUs you request will depend on how your research software distributes work across multiple GPUs. Some applications use a single Slurm task to manage multiple GPUs, while others require a separate Slurm task for each GPU.

The following examples demonstrate how to request multiple GPUs on a single compute node using different task configurations. You will need to supply other Slurm directives, as usual, based on the requirements of your workflow.

##### Requesting Multiple A100 GPUs

The following example requests two A100 GPUs and eight CPUs for a single Slurm task.

```bash
#SBATCH --nodes=1
#SBATCH --gres=gpu:a100:2
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
```

##### Requesting Multiple H200 GPUs

The following example requests four H200 GPUs and sixteen CPUs for a single Slurm task.

```bash
#SBATCH --nodes=1
#SBATCH --gres=gpu:h200:4
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=16
```

##### Requesting Multiple GPUs With Multiple Tasks

If your application requires a separate Slurm task for each GPU, you can set `--ntasks` to the number of GPUs requested on a single compute node and use `--cpus-per-task` to specify the number of CPUs required by each task.

```bash
#SBATCH --nodes=1
#SBATCH --gres=gpu:h200:4
#SBATCH --ntasks=4
#SBATCH --cpus-per-task=4
```

This example requests four H200 GPUs and four tasks, with four CPUs allocated to each task, for a total of sixteen CPUs. You will need to launch your workflow using `srun` or the appropriate application launcher and ensure that each task is configured to use its assigned GPU.

Both H200 examples request the same number of CPUs and GPUs. However, the first example allocates all sixteen CPUs to a single task, while the second distributes the sixteen CPUs equally among four tasks.

Remember that the total number of CPUs requested is equal to `--cpus-per-task` multiplied by `--ntasks`. The number of CPUs and GPUs requested per node cannot exceed the available hardware resources on that node. Your resource requests must also fall within the applicable Quality of Service (QoS) limits. See [Hardware](../hardware.md#cheaha-hpc-cluster) for more information about available resources and quotas on Cheaha.

<!-- markdownlint-disable MD046 -->
!!! important

    Requesting multiple GPUs does not automatically distribute your workload across them. Your research software must support multiple GPUs and be configured to use the GPUs allocated to your job. Otherwise, some of the requested GPUs may go unused, resulting in inefficient resource utilization and little or no improvement in your job runtime.
<!-- markdownlint-enable MD046 -->

For more information about the relationship between CPU cores and GPUs and how it may affect the performance of your workflow, see [GPU-Core Affinity Details](#gpu-core-affinity-details) below.

##### GPU-Core Affinity Details

Important terminology:

- **[node](https://en.wikipedia.org/wiki/Node_(networking)#Distributed_systems)**: A single computer in a cluster.
- **[mainboard](https://en.wikipedia.org/wiki/Motherboard)**: The central circuit board of a computer, where the components of the node all integrate.
- **[CPU](https://en.wikipedia.org/wiki/Central_processing_unit)**: Central Processing Unit, where general calculations are performed during operation of the node. Often contains multiple cores. Sometimes conflated with "core". We use the term "CPU die" in this section to avoid ambiguity.
- **[socket](https://en.wikipedia.org/wiki/CPU_socket)**: A connector on the mainboard for electrical connection to a CPU die. Some mainboards have a single socket, others have multiple sockets.
- **[core](https://en.wikipedia.org/wiki/Processor_core)**: A single physical processor of computer instructions. One core can carry out one computation at a time. Part of a CPU. Also called "processor core". Sometimes conflated with "CPU".
- **[GPU](https://en.wikipedia.org/wiki/Graphics_processing_unit)**: Graphics Processing Unit, trades off generalized computing for faster computation with a limited set of operations. Often used for AI processing. Contains many, specialied cores. Increasingly called "accelerator" in the context of clusters and high-performance computing (HPC).

Nodes in both the `a100` and `h200` GPUs are configured as follows:

- Each node has two CPU sockets.
- Each socket has a single CPU.
- Each CPU has multiple physical cores:
    - `a100*`: 64 cores per socket
    - `h200*`: 96 cores per socket
- Each node has multiple cores:
    - `a100*`: 128 cores per node
    - `h200*`: 192 cores per node
- Each CPU socket is connected with a subset of the GPUs:
    - `a100*`: 1 GPU per socket (2 per mainboard)
    - `h200*`: 4 GPU per socket (2 per mainboard)

Communication between each socket and their connected GPUs is relatively very fast. Communication between GPUs connected to different sockets is much slower, so we want to make sure that the Slurm knows which cores in each socket are associated with each GPU to allow for optimal performance of applications. The association between cores and GPUs is called "GPU-core affinity". Slurm is made explicitly aware of GPU-core affinity in the file located at `/etc/slurm/gres.conf`.

When a researcher submits an `sbatch` script, the use of `--ntasks-per-socket` informs slurm that tasks should be distributed across sockets, rather than the default behavior of "first available". Often, the default behavior results in all cores being allocated from a single socket, leaving some of the GPUs unavailable to your software, or with lower than expected performance.

To ensure the capability for optimal performance, ensure use of the `--ntasks-per-socket`.

## CUDA and cuDNN Modules

You may need to load a CUDA module to make use of GPUs on Cheaha. Depending on which version of software you are using, different versions of CUDA module may be required. For instance, tensorflow version `2.13.0` requires the `CUDA/11.8.0` module. To see which versions are available on Cheaha, use the following command at the terminal.

``` bash
module -r spider 'CUDA/*'
```

As of 2025-02-25, we offer CUDA modules up to version `12.6.0`. If you need a newer version, please use [Conda](../software/software.md#anaconda-on-cheaha) to install CUDA packages from the `conda-forge` channel. The packages and relevant commands to install into your newly created [environment](../../workflow_solutions/using_anaconda.md#create-an-environment) are available at the URLs in the following table. Note that you should use different packages depending on the CUDA version you need for your software!

{{ read_csv('cheaha/slurm/res/cuda_conda_package_versions.csv', keep_default_na=False) }}

If you are working with deep neural networks (DNNs, CNNs, LSTMs, LLMs, AI, etc.), you will also need to load a `cuDNN`. The `cuDNN` modules are built to be compatible with a sibling `CUDA` module and are named with the corresponding `CUDA` version. For example, if you are loading `CUDA/12.2.0`, you will also need to load `cuDNN/8.9.2.26-CUDA-12.2.0`. Note the trailing `12.2.0`.

As of 2025-02-25, we offer cuDNN modules for CUDA up to `12.3.0`. If you need a newer version, please use [Conda](../software/software.md#anaconda-on-cheaha) to install cuDNN software from the `conda-forge` channel. More details on how to install `CUDA` and `cuDNN` into your [environment](../../workflow_solutions/using_anaconda.md#create-an-environment) are available at <https://anaconda.org/conda-forge/cudnn>.

### CUDA Compute Capability and Known Issues

GPU-based software requires a compatible [CUDA Compute Capability](../slurm/gpu.md#available-devices) to function correctly. Each GPU card has a fixed CUDA Compute Capability version. For the software to run as expected, this version must be at least as large as the minimum CUDA Compute Capability required by the software; otherwise, the software will fail to run as expected, often resulting in runtime errors. Some of the known issues are reported in the [FAQ Entry](#frequently-asked-questions-faq-about-gpus). For more information on CUDA Compute Capability please see the [official documentation](https://developer.nvidia.com/cuda/gpus).

<!-- markdownlint-disable MD046 -->
!!! note

    We recommend using the `h200` for GPU software/application that requires a CUDA Compute Capability greater than 8.0 and up to 9.0, the `a100` has a CUDA Compute Capability of 8.0.
<!-- markdownlint-disable MD046 -->

### Tensorflow Compatibility

To check which CUDA Module version is required for your version of Tensorflow, see the toolkit requirements chart here <https://www.tensorflow.org/install/source#gpu>.

<!-- markdownlint-disable MD046 -->
!!! note

    The latest CUDA and cuDNN are now available from [Conda](#cuda-and-cudnn-modules).
<!-- markdownlint-enable MD046 -->

### PyTorch Compatibility

PyTorch does not maintain a simple compatibility table for CUDA versions. Instead, please manually check their ["get started" page](https://pytorch.org/get-started/locally/#start-locally) for the latest PyTorch version compatibility, and their ["previous versions" page](https://pytorch.org/get-started/previous-versions/) for older PyTorch version compatibility. Assume that a CUDA version is not compatible if it is not listed for a specific PyTorch version.

To use GPUs prior to PyTorch version 1.13 you _must_ select a `cudatoolkit` version from the PyTorch channel when you install PyTorch using Anaconda. It is how PyTorch knows to install a GPU compatible flavor, as opposed to the CPU only flavor. See below for templates of CPU and GPU installs for PyTorch versions prior to 1.13. Be sure to check the compatibility links above for your selected version. Note `torchaudio` is also available for signal processing.

- CPU Version: `conda install pytorch==... torchvision==... -c pytorch`
- GPU Version: `conda install pytorch==... torchvision==... cudatoolkit=... -c pytorch`

For versions of PyTorch 1.13 and newer, use the following template instead.

- CPU Version: `conda install pytorch==... torchvision==... cpuonly -c pytorch`
- GPU Version: `conda install pytorch==... torchvision==... pytorch-cuda=... -c pytorch -c nvidia`

<!-- markdownlint-disable MD046 -->
!!! Note

     When loading modules, such as CUDA modules for jobs requiring one or more GPUs, always utilize `module reset` before loading modules, both at the terminal and within `sbatch` scripts. See [best practice for loading modules](../software/modules.md#best-practice-for-loading-modules) for more information.
<!-- markdownlint-disable MD046 -->

<!-- markdownlint-disable MD046 -->
!!! note

    The latest CUDA and cuDNN are now available from [Conda](#cuda-and-cudnn-modules).
<!-- markdownlint-enable MD046 -->

## Educational Resources

Please see our [Training Resources page](../../education/training_resources.md) for information on learning how to leverage GPUs for computational science workflows.

## Reviewing GPU Jobs

As with all jobs, use [`sacct`](job_management.md#reviewing-past-jobs-with-sacct) to review GPU jobs. Quantity of GPUs may be reviewed using the `reqtres` and `alloctres` [fields](job_management.md#sacct-fields).

## Frequently Asked Questions (FAQ) About GPUs

- **I've been using the P100 GPUs on `pascalnodes` and A100 GPUs on `amperenodes` up until now, what is the easiest way to start using newer GPUs?**
    - If you are using an `sbatch` script...
        - Remove all mentions of `--partition=pascalnodes` , `--partition=amperenodes`, `--partition=pascalnodes-medium` , `--partition=amperenodes-medium` in your scripts.
        - Also change your slurm parameters for `--gres=gpu:#` follow the [guide](#scheduling-gpus) for requesting resources.
        - Jobs that specify a partition are rejected. Remove any old node names, exclusions and hardware constraints from your script.
    - In all cases, be sure to read the section on [Ensuring IO Performance With GPUs](#ensuring-io-performance-with-gpus) to be sure disk read speed doesn't limit your performance gains.
- **How do I access the GPUs?**
    You can access the A100 and H200 GPUs by requesting jobs using the appropriate flags. Use `--gres=gpu:a100:#` for A100 and `--gres=gpu:h200:#` and H200.
- **How do I access GPUs within an Apptainer (aka Singularity) Container?**
    You will have to include the `--nv` flag in your `apptainer exec` or `apptainer run` commands. For more details, please see [Running Containers With GPU Support](../../workflow_solutions/getting_containers.md#running-singularity-containers-with-gpu-support)
- **How many GPUs can I request at once?**
    Dependent on the GPU type you select. A researcher can request Up to eight GPUs on the H200 and upto two GPUs on the A100 at once. To make use of multiple nodes, your workflow software must know how to communicate between nodes using software like Horovod or OpenMPI. If you are new to GPUs and aren't sure you need multiple nodes, please limit your request to one or two gpus.
- **What performance improvements can I expect over the P100 GPUs?**
    Performance improvements depend on the software and algorithms being used. Determining optimal configuration will take some experimenting. Swapping a single P100 to a single A100, you can generally expect 3x to 20x improvement. For more information about possible performance improvements, please see the [Official NVIDIA A100 page](https://www.nvidia.com/en-us/data-center/a100/) and [H200 page](https://www.nvidia.com/en-us/data-center/h200/).
- **How can I make the most efficient use of the GPUs?**
    More recent GPUs process data very rapidly compared with previous technology. Ideally, we want the GPUs to be the bottleneck during processing, rather than CPUs or I/O operations. Here are two initial possibilities to consider for optimizing efficiency:
    - All researchers should copy their input data onto `/local/$USER/$SLURM_JOB_ID` (node-specific NVMe drives) before processing to avoid I/O bottlenecks reducing performance. See [Ensuring IO Performance With GPUs](#ensuring-io-performance-with-gpus).
    - Please consider experimenting with different numbers of CPU cores using the same dataset to find what is optimal for you. If you feel that performance should be higher, please contact [Support](../../help/support.md) so we can guide you toward an optimal CPU-to-GPU ratio for your application and workflow.
- **Where are the A100 and H200 nodes physically located, and will this impact my workflows?**
    The A100 and H200 nodes are located in the DC BLOX Data Center, west of UAB Campus. Because Cheaha storage (GPFS) is located on campus, there may be slightly higher latency when transferring data between the nodes and GPFS. Impacts will only occur if very small amounts of data are transferred very frequently, which is unusual for most GPU workflows. We strongly recommend copying your input data onto `/local/$USER/$SLURM_JOB_ID` prior to processing, see [Ensuring IO Performance With GPUs](#ensuring-io-performance-with-gpus).
- **What will happen to the P100 GPUs?**
    We intend to retain all of the 18 existing P100 GPU nodes, these will be reallocated based on demand and other factors.
- **What else should I be aware of?**
    - Please be sure to clean your data off of `/local/$USER/$SLURM_JOB_ID` as soon as you no longer need it, before the job finishes.
    - We have updated the CUDA and cuDNN modules to improve reliability and ease of use. Please see the section on [CUDA Modules](#cuda-and-cudnn-modules) for more information.
    - GPU-based software, such as NVIDIA Clara Parabricks and Triton, requires a [CUDA Compute Capability](../slurm/gpu.md#available-devices) greater than 6.0 for proper execution. Both the A100 and H200 GPUs exceed this threshold. Software that has encountered runtime errors due to this requirement includes:
        - [NVIDIA Clara Parabricks](../../education/case_studies.md#minimum-hardware-requirements-to-run-parabricks-on-cheaha-gpus)
        - [Triton](https://docs.nvidia.com/deeplearning/triton-inference-server/archives/triton_inference_server_1140/user-guide/docs/build.html#configure-triton-build)
