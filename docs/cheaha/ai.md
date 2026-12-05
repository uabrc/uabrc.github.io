# AI Tools on Cheaha

Please see the list of [generally approved AI tools](https://www.uab.edu/ai/tools) for use on UAB systems. Currently, Codex is the only generally approved generative AI coding tool permitted for use on Cheaha.

## AI Best Practices

AI coding tools can scan directory trees to find files and build context. Scanning many files generates filesystem requests, which can slow the shared GPFS filesystem for other jobs across Cheaha. The following practices apply to AI tools generally, subject to UAB approval for their use:

- Start the tool in the smallest relevant directory, preferably a code repository, rather than your home directory or a broad project directory. Reduce or remove access to data and unrelated files.
- Keep the working tree small. A few hundred files are generally manageable, while scans of thousands of files or more can have a substantial impact on GPFS. These are guidelines, not fixed limits.
- If a task requires scanning a large tree, copy the needed files to a private directory in `/scratch/local` on the compute node and start the tool there. For example, create a job-specific directory with `mkdir -p /scratch/local/$USER/$SLURM_JOB_ID` and restrict its permissions with `chmod 700 /scratch/local/$USER/$SLURM_JOB_ID`.
- Where supported, configure the tool to exclude irrelevant directories or file patterns. Do not rely on exclusions alone to protect sensitive data.

[Local scratch](../data_management/storage/cheaha_storage_gpfs/local_scratch.md) is node-specific and shared among jobs on that node. Files there are subject to deletion at any time. Copy any changes you need to keep back to appropriate persistent storage before the job ends, and clean up your scratch files when finished.

## Accessing Codex

<!-- markdownlint-disable MD046 -->
!!! important
    Codex CLI on Cheaha requires membership in UAB's OpenAI workspace at a monthly cost. See UAB's [service portal](https://uabprod.service-now.com/service_portal?id=sc_cat_item&sys_id=f3fb19c5877a47105cbaca6e0ebb354e) for sign-up and pricing instructions. Codex is limited to the ChatGPT Education Advanced tier.
<!-- markdownlint-enable MD046 -->

Codex CLI users currently need to install it themselves. Follow the [Codex CLI installation instructions](https://learn.chatgpt.com/docs/codex/cli#getting-started). Run Codex in a compute job, such as an [Open OnDemand HPC Desktop](./open_ondemand/hpc_desktop.md) or an interactive Slurm job.

Sign in with your UAB credentials; device authentication and API key authentication are not available on Cheaha. See [UAB campus policies](../policies.md#uab-campus-policies) and [Codex access announcement](../news/posts/2026/11/2026-11-23-codex-restricted-uab-subscription.md) for how to request access and for UAB's requirements for AI tools and restricted data.

### Sign in Using HPC Desktop

1. Launch an [HPC Desktop job](./open_ondemand/hpc_desktop.md) in Open OnDemand.
1. Open a terminal in the desktop and run `codex login`.
1. Complete the sign-in in the desktop's Firefox browser using your UAB credentials.

### Sign in Using SSH Port Forwarding

You can instead use a browser on your own computer with a forwarded connection to the compute node:

1. Connect to Cheaha with SSH and request an interactive job. For example:

    ```bash
    srun --ntasks=1 --cpus-per-task=8 --mem=32G --partition=short --pty /bin/bash
    ```

1. Once the job starts, run `hostname` and note the compute node name. Keep this terminal and job running.
1. Open another terminal **on your computer** and create the tunnel below. Replace `YOUR_BLAZERID` and `COMPUTE_NODE` with your BlazerID and the hostname from the previous step. Leave this terminal open during sign-in.

    ```bash
    ssh -N -J YOUR_BLAZERID@cheaha.rc.uab.edu -L 127.0.0.1:1455:127.0.0.1:1455 YOUR_BLAZERID@COMPUTE_NODE
    ```

1. In the original compute job terminal, run `codex login`. Copy the authentication URL into a browser on your computer and sign in using your UAB credentials.
1. After sign-in completes, close the tunnel with `Ctrl+C`. Continue using Codex in the compute job terminal.

To check the workspace, start `codex` and enter `/status` at its prompt. The ChatGPT workspace should be listed as `uab-chatgptedu` followed by an ID.

### File Access and Sandboxing

Give Codex access to only the files needed for the task. Start it in a code repository rather than a home directory or a directory containing research data. Codex can read accessible files and send their contents to OpenAI; UAB workspace membership alone does not authorize sending restricted data. Review proposed actions and changes, especially when working with data or files that are difficult to recover.

Codex sandboxing may encounter difficulties on Cheaha because user namespaces are not enabled and bubblewrap is not installed system-wide. Disabling sandboxing is currently permitted, but removes an important restriction on what Codex can access or change. If you disable it, use particular care with file access and approvals, and work with recoverable files.
