---
name: esnet-iri-facility-api
description: Interact with the ESnet IRI Facility API (ESnet East, iri-dev.ppg.es.net/api/v2). Run container jobs on Kubernetes (CPU, T4 GPU or 8-GPU nodes, chosen node or EC2 instance types, single- and multi-node MPI), work with files on EFS home and project storage, read USD allocations and usage, and check facility status. Authenticates with the AmSC token (MyAmSC Personal Access Token) directly; no Globus login.
category: research
required_environment_variables:
  - name: AMSC_TOKEN
    prompt: AmSC Personal Access Token (MyAmSC PAT)
    help: "https://my.amsc.energy.gov -> select your project in the left sidebar -> Personal Access Tokens -> New Token. Pass it with docker run -e AMSC_TOKEN=... (the client also accepts the same PAT from INFERENCE_TOKEN when that holds an AmSC-issued token)."
    optional: true
---

# ESnet IRI Facility API

ESnet runs a DOE Integrated Research Infrastructure (IRI) Facility API on AWS. Compute is Kubernetes batch Jobs on EKS: Kueue queues and admits jobs, Karpenter starts nodes on demand, and container images are pulled straight from their registry. Storage is AWS EFS, with a home directory per user and a directory per project.

- **Base URL:** `https://iri-dev.ppg.es.net/api/v2` (ESnet Facility East)
- **OpenAPI spec:** `https://iri-dev.ppg.es.net/api/v2/openapi.json` (title "ESnet implementation of the IRI api", v2.0.0). `https://iri-dev.ppg.es.net/openapi.json` is a 404.
- **Interactive docs:** `https://iri-dev.ppg.es.net/api/v2`
- **Auth:** `Authorization: Bearer <AmSC token>`, one HTTPBearer scheme, no scopes.
- **Helper:** `scripts/esnet_iri_client.py` (stdlib only; library and CLI).
- Responses carry HAL `_links` (`self`, `iri:located-at`, `iri:has-capability`, ...) that you can follow instead of building URLs.

## Authentication: the AmSC token directly

ESnet East validates the AmSC token itself: signature against the production AmSC PingAM tenant (`https://identity.amsc.ornl.gov/am/oauth2`), expiry, revocation, and `amsc_project_context`. There is no interactive login, no Globus, no token exchange and no RIG hop. Send the MyAmSC PAT as the Bearer token. (ALCF is different: it needs a Globus token from `alcf-tokens`.)

- **Which token:** a MyAmSC Personal Access Token (`https://my.amsc.energy.gov` -> select project -> Personal Access Tokens -> New Token). The same PAT used for MAG (`INFERENCE_TOKEN`) works. PATs last 30 days and the agent cannot refresh one. When it expires, the user makes a new PAT and restarts the container.
- **Where the client finds it:** `$AMSC_TOKEN`, else `$INFERENCE_TOKEN` only if it decodes as an AmSC-issued JWT, so a non-AmSC LLM key is never sent to ESnet.
- **Project to account mapping:** the token's `amsc_project_context` picks the ESnet local account. Mapped projects (2026-11-23):

  | `amsc_project_context` | ESnet account | Notes |
  |---|---|---|
  | `genesis-mission-october-2026-hackathon` | `hackathon2610` | shared: every participant gets the same uid, home and project directory |
  | `amsc-early-access-for-testing` | `amsc-early-access` | own account, project `amsc-early-access`, has a Globus guest collection |

  A few staff projects are mapped too. Any other project fails with 401 `No local mapping for AmSC project '<p>'`. `GET /account/whoami` shows the account you got.
- **Never print, echo, or log the token.** Refer to it as `$AMSC_TOKEN` in commands. `esnet_iri_client.py whoami` shows the non-secret facts (sub, project, expiry).

Quick check:

    python3 /opt/data/skills/research/esnet-iri-facility-api/scripts/esnet_iri_client.py whoami
    # or
    curl -s -H "Authorization: Bearer $AMSC_TOKEN" https://iri-dev.ppg.es.net/api/v2/account/whoami
    # -> {"username":"hackathon2610"}

Only East v2 accepts the AmSC PAT. East v1 (`https://iri-dev.ppg.es.net/api/v1`) returns 401 because v1 has no AmSC auth, and West v2 (`https://esnet-west.sdn-sense.net/api/v2`) returns 401 `Token not accepted by any provider` (both checked 2026-10-14). Public status endpoints work everywhere without a token.

## Stable resource IDs (checked live 2026-11-23)

    Low Priority compute  fb0aafe1-c780-55c0-b635-a7121f1b0ce5  (compute: all /compute calls)
    Storage               b6d59ba3-5c2d-57dd-b3b9-108832da0578  (storage system: all /filesystem and /storage calls)
    Home Filesystem       9df843df-0c83-55ec-8da2-02f5adf32347  (/data/home/<user>)
    Home Mount            dcae60ec-5842-5c76-9c91-8248cfb7720a
    Project Filesystem    9a7ca41b-47e9-5e4d-add1-99d5d7eef779  (/data/projects/<project_id>)
    Project Mount         824ec90c-d379-5d6d-9ad3-dc878e750d42
    Globus DTN            42787ca0-364d-51ec-92e2-4f1fb809cad2  (East only)

IDs are deterministic UUIDv5 values, identical on East and West. `resource_type` is a URN such as `urn:doe-iri:resource:compute:system`. Filesystem calls go to the Storage resource, not the Home/Project Filesystem entries (those have no endpoints). If you get a 404, re-check with `GET /status/resources` (no auth), `GET /compute/resources` or `POST /filesystem/resources`.

## Endpoint groups

- **No auth:** `GET /status/resources`, `/status/resources/{id}`, `/status/incidents`, `/status/events`, `/facility`, `/facility/sites`. The compute resource document (`/status/resources/{COMPUTE_ID}`) lists node types, prices and limits; read it before choosing hardware (CLI: `nodetypes`).
- **Auth (Bearer AmSC token):** `/account/*` (whoami, projects, capabilities, project and user allocations), `/compute/*`, `/filesystem/*`, `/storage/*`, `/task/*` (including `DELETE /task/{id}`).
- `GET /storage/locations/{STORAGE_ID}` returns your concrete paths, for example `home -> /data/home/hackathon2610` and `project -> /data/projects/hackathon2610-project`.
- `GET /storage/access-endpoints/{STORAGE_ID}` lists the Globus collections this user can use (CLI: `endpoints`). Most accounts get an empty list; `amsc-early-access` has a guest collection rooted at its own directory.

## Allocations and cost (USD)

Every project has a compute allocation and a storage allocation in US dollars (unit `urn:doe-iri:allocation:currency:usd`); `hackathon2610-project` and `amsc-early-access` have $100 each. `GET /account/projects/{project_id}/project_allocations` returns each entry with `allocation` (budget) and `usage` (dollars charged so far). CLI: `allocations`.

- Compute usage is the EC2 cost attributed to your pods' node time, recorded by a usage scanner. Storage usage comes from a daily scan of EFS. Neither is real time.
- A 503 `Usage data is temporarily unavailable` means the usage database could not be read. Don't treat it as zero usage.
- Before an expensive job, multiply the node type's USD/hour (from `nodetypes`) by the duration and compare with the remaining allocation. An 8-GPU node costs $14 to $32 per hour; a T4 node $0.57 per hour.

## Compute: Kubernetes container jobs

Every job is a Kubernetes Job in namespace `compute`. Your command runs inside the container image you name (`container.image`, default `ubuntu:22.04`) as your ESnet account's uid (non-root, no privilege escalation). Your home is mounted at `/data/home/<user>` and is the working directory.

- **Submit:** `POST /compute/job/{COMPUTE_ID}` returns **200** `{"id": "<uuid>", "status": {"state": "new"}}`. `account` and `queue_name` are ignored. Body:

      {
        "name": "hello-esnet",
        "executable": "bash",
        "arguments": ["-lc", "echo hello from $(hostname); date"],
        "container": {"image": "ubuntu:22.04"},
        "resources": {"node_count": 1, "processes_per_node": 1,
                      "cpu_cores_per_process": 1, "memory": 1073741824},
        "attributes": {"duration": 600}
      }

  CLI: `esnet_iri_client.py submit --script 'echo hello from $(hostname)' --wait`
- **Do not send an `Idempotency-Key` header.** It is in the OpenAPI spec, but ESnet has no idempotency store and refuses any request that carries one with 400 `This deployment does not support the Idempotency-Key header`. After a timeout on submit, run `jobs` and look for your job name before submitting again, or you may start it twice.
- **Get one job:** `GET /compute/status/{COMPUTE_ID}/{job_id}` (`?include_spec=true` adds the submitted spec). States: `new` -> `queued` -> `active` -> `completed` | `failed`. A queued job's `status.message` says why it waits, for example `PENDING: couldn't assign flavors to pod set main: insufficient unused quota for pods in flavor default, 1 more needed` (the queue is full; it starts when other jobs finish).
- **Exit code:** `status.exit_code` is only 0 (completed) or -1 (anything else). The real exit code is in the last line of stdout: `=== Job finished with exit code N at <date> ===`.
- **List YOUR jobs:** `POST /compute/status/{COMPUTE_ID}` with JSON body `{"amsc/sub": "<your token's sub>"}` (CLI: `jobs`). Without a body the list holds every user's jobs in the namespace, so never present an unfiltered list as "your jobs". Finished jobs are deleted 7 days after they end.
- **Cancel:** `DELETE /compute/cancel/{COMPUTE_ID}/{job_id}` returns **204**. The pod stops within a few seconds and the job is deleted, so a later GET returns 404, not `canceled`.
- **Update:** `PUT /compute/job/...` returns 404 (not supported). Cancel and resubmit.
- **Output:** with no `stdout_path`/`stderr_path`, output goes to `/data/home/<user>/joblogs/<job_id>/<pod-name>/{stdout,stderr}` (one directory per pod). If you set them, relative paths resolve against the job directory (default: home) and the parent directory must already exist. CLI `output <job_id>` finds and tails either form.

### Sizing, limits and queueing

- `cpu_cores_per_process`, `memory` (bytes, default 256 MiB) and `gpu_cores_per_process` are per process; one pod gets them times `processes_per_node`. A pod may have at most 32 cores and 64 GiB.
- All running jobs share one queue: 100 CPU cores, 2000 GiB memory, 8 GPUs and 50 pods in total. A job that fits waits in `queued` until enough is free. A job that could never fit (for example 4 pods x 32 cores = 128 > 100) is refused at submit with 400 `Job can never start: it needs ...`.
- `node_count: N` without MPI creates N independent, identical pods, at most 5 running at once (the rest run in waves). Each pod gets `JOB_COMPLETION_INDEX` only when MPI is on; otherwise split work by pod name or by your own arguments.
- `attributes.duration` (seconds) becomes the pod deadline, plus 10 minutes. Always set one.
- If a job's pods are not all running 20 minutes after Kueue admits it (slow image pull, no node capacity), Kueue stops it, puts it back in the queue and retries later. The job can go from `active` back to `queued` without failing.
- The pool is low priority: jobs can wait in `queued` while Karpenter starts nodes (about a minute or two for CPU, several minutes for GPU, much longer or never when AWS has no capacity of that type).

### Choosing hardware: node types and instance types

Set `attributes.custom_attributes.node_type` and/or `attributes.custom_attributes.instance_type`. Without either, CPU jobs go to `batch` and GPU jobs to a GPU pool picked by GPU count. Read the current list from the compute resource (`nodetypes`); on 2026-11-23 it was:

| node_type | Hardware | Notes |
|---|---|---|
| `batch` (default) | CPU: t3/t3a/t2/c4/c5/c5a/c6a/g4ad, 2 to 48 cores, $0.09 to $2.07/h | the 32-core / 64 GiB per-pod limit still applies |
| `batch-gpu` | 1x NVIDIA T4, 4 cores, 16 GiB (`g4dn.xlarge`, $0.57/h) | 1 GPU per pod; at most 4 nodes |
| `batch-p4d` | 8x NVIDIA L4/A10G/A100/L40S (`g6`, `g5`, `p4d`, `p4de`, `g6e`), $14 to $32/h | needs at least 2 GPUs per job; gets the cheapest type with capacity; at most 4 nodes |

    "attributes": {"duration": 3600, "custom_attributes": {"node_type": "batch-gpu"}}
    "attributes": {"duration": 3600, "custom_attributes": {"instance_type": "c5.9xlarge"}}

Only types marked `selectable: true` can be pinned. Refusals are 400 with a clear `detail`: `Unknown node_type`, `node_type 'batch-gpu' is a GPU node type; set resources.gpu_cores_per_process`, `requires at least 2 GPUs per job`, `Unknown instance_type ... Allowed: [...]`, or `Job can never start: it needs 64 GiB of memory per pod but t3.large has 8`. Pinning an exact type can wait a long time when AWS is out of it, so prefer `node_type` unless the user needs that type.

GPUs: `gpu_cores_per_process >= 1` requests `nvidia.com/gpu`, and CUDA devices are injected automatically. For CPU-only jobs omit the field, because `0` is rejected (see Pitfalls). T4 jobs on `batch-gpu` have run on the live system; 8-GPU nodes are often unavailable for long periods.

### Launchers and pre/post scripts

- **Image must contain bash** (the facility wrapper is a bash script): ubuntu, debian, python, nvidia/cuda and mpich images work; alpine and distroless do not.
- With `arguments`, `executable` is exec'd directly; with no `arguments`, it runs as `bash -lc "<executable>"`. Prefer `executable: "bash"` with `arguments: ["-lc", "<script>"]`.
- `launcher` (for example `torchrun`) is put in front: the pod runs `<launcher> <executable> <arguments>`.
- `pre_launch` and `post_launch` are shell scripts run with bash before and after the job. `post_launch` output goes to the job's stdout; `pre_launch` output goes to the pod log, which the API does not return, so write anything you need to a file. `stdin_path` is supported.
- `executable` plus `arguments`, and `pre_launch`/`post_launch`, are each limited to 512 KB.
- `HOME` is `/` (not writable) because the uid has no passwd entry, and `whoami` prints `cannot find name for user ID ...`. Export `HOME=/data/home/$IRI_USER_ID` first (the helper's `bash_job()`/`submit` does). Available env vars: `IRI_USER_ID`, `JOB_ID`, `WORKSPACE_DIR`, `POD_NAME`, `IRI_PROJECT_ID`.

### MPI

**Check first.** Multi-node MPI works only when the compute resource publishes `attributes.mpi_notes`. Run `nodetypes` and look for `MPI across nodes: enabled`. It was switched on 2026-12-13. Before that the code was deployed but turned off, so check again if a job behaves as described under "If it says not enabled" below.

**Multi-node MPI (when enabled):**

- Set `launcher` to `mpiexec` or `mpirun`, `node_count` (at most 5), `processes_per_node`, and optionally `resources.process_count` (default node_count x processes_per_node, must be between 1 and that). Put the program in `executable`, not `mpiexec` itself. The facility then runs `mpiexec -np <process_count>` on one node, or starts every node together in one availability zone and launches ranks without ssh through MPICH Hydra's manual launcher.
- The image needs an MPICH-family `mpiexec` (MPICH, MVAPICH or an MPICH-ABI build) and bash, for example `mpioperator/mpich:v0.8.2`. Open MPI and Intel MPI are single-node only; with them a multi-node job fails with `ERROR: multi-node MPI needs an MPICH-family mpiexec (Hydra) in the image`.
- Ranks talk over TCP on the pod network, with no EFA (about 70 to 125 us latency and 620 MB/s between nodes in a 2026-11-22 test). Fine for loosely coupled codes, slow for latency-bound ones.
- Rank output from every node goes to node 0's stdout (or your `stdout_path`). The other nodes keep their own logs under `joblogs/<job_id>/<pod-name>/`.
- Every node must start before ranks run. If not all pods are running 20 minutes after admission, Kueue puts the job back in the queue; after 30 minutes of waiting a pod gives up with `not every MPI node started`. Waiting pods bill node time.
- `launcher: srun` is refused with 400: there is no Slurm.
- Helper: `ESnetIRI.mpi_job("/data/home/<user>/mpi_hello", nodes=2, ranks_per_node=2)`.

Body for 4 ranks on 2 nodes:

    "executable": "/data/home/<user>/mpi_hello",
    "launcher": "mpiexec",
    "container": {"image": "mpioperator/mpich:v0.8.2"},
    "resources": {"node_count": 2, "processes_per_node": 2, "cpu_cores_per_process": 1, "memory": 1073741824},
    "attributes": {"duration": 600}

**Single-node MPI** works with any MPI in the image (MPICH, Open MPI and Intel MPI; only MPICH has been run here). Either set `launcher: mpiexec` with `node_count: 1`, or leave `launcher` unset and start the ranks yourself:

    "executable": "bash",
    "arguments": ["-lc", "export HOME=/data/home/$IRI_USER_ID; mpiexec -np 8 /data/home/$IRI_USER_ID/mpi_hello"],
    "container": {"image": "mpioperator/mpich:v0.8.2"},
    "resources": {"node_count": 1, "processes_per_node": 8, "cpu_cores_per_process": 1, "memory": 1073741824}

Ranks use shared memory. The pod limit (32 cores, 64 GiB) caps this at 32 ranks of one core. Ask for `processes_per_node` equal to `-np` so each rank gets a core.

**Building a program:** compile in a normal job with `mpioperator/mpich-builder:v0.8.2` (for example `mpicc -O2 -o /data/home/$IRI_USER_ID/mpi_hello /data/home/$IRI_USER_ID/mpi_hello.c`), writing the binary to your home, then run it with `mpioperator/mpich:v0.8.2`. Jobs run as your uid, so a binary your uid can't execute fails the job.

**If it says not enabled:**

- A `launcher: mpiexec` (or `mpirun`) job with `node_count: 2` runs two separate `mpiexec` copies that never see each other, and the job can still end `completed`. Don't submit multi-node MPI, and don't call `mpi_job()` with `nodes` above 1.
- `launcher` is put in front of the command as is, with no `-np`, so you don't control the rank count. Leave `launcher` unset and use the single-node recipe above.
- `launcher: srun` is not refused; the job fails because the image has no `srun`.
- Tell the user multi-node MPI is switched off on ESnet East and that ESnet staff have to enable it. Don't build your own rendezvous or ssh setup: the pods of a plain multi-node job are not started together (at most 5 run at once, the rest in waves), so it can hang until the deadline and bill the whole time.

## Filesystem ops: ALL ASYNCHRONOUS, ALL POST + JSON (v2)

Every `/filesystem/<op>/{STORAGE_ID}` call is a `POST` with a JSON body (v1-style GET with query parameters does not exist in v2) and returns `{"task_id", "task_uri"}`. Poll `GET /task/{task_id}` until `status` is `completed`, `failed`, or `canceled`. Results and errors are in the task's `result.output`. `DELETE /task/{task_id}` removes a finished task.

- Body fields: `{"path": ...}`. `ls` adds `showHidden`; `view` uses `size` and `offset`; `head`/`tail` use `bytes`; `cp`/`mv` use `path` and `target_path`; `mkdir` takes `parent`. `file` reports the file type.
- **Path allowlist:** only `/data/home/<you>` and `/data/projects/<your project id>`. Relative paths resolve against your home. Anything else is refused synchronously with **403 `Path not permitted: <path>`** and no task is created. That is expected.
- A failed task looks like `{"status": "failed", "result": {"output": "[Errno 2] No such file or directory: '...'"}}`.
- Verified working (read-only, 2026-10-14): `ls`, `stat`, `view`, `head` (bytes), `checksum` (SHA-256), `GET /task/{id}`, `GET /task`.

## Pitfalls

- **Use East v2.** v1 and West reject the AmSC PAT. Don't try to fix a 401 there by re-authenticating.
- **Don't wrap the PAT in anything.** No Globus flow, no PingAM token exchange, no RIG. The raw PAT in the Bearer header is all the auth there is.
- **401 reasons, by `detail`:** `AmSC authentication failed: AmSC token has expired.` (followed by `|| Facility Specific authentication failed: 403: Token not accepted by any provider`) means the PAT expired and the user must create a new one. `... No local mapping for AmSC project '<p>'` means the PAT's project has no ESnet access (ask for a PAT from a mapped project). `... revoked` is final and needs a new PAT. `Token not accepted by any provider` without an AmSC part means the wrong endpoint (v1/West) or not an AmSC token.
- **403 `User does not have access to the resource`** on compute means the mapped account has no project on that resource. **403 `No compute identity configured for user ...`** means ESnet has not set up a uid for the account. Both are facility-side; report them, don't retry.
- **400 on submit is the facility telling you what to change** (node type, GPU count, size, quota, launcher). Read `detail`, fix the spec, resubmit. Don't retry the same body.
- **Never send `0` for a job integer.** Every `resources` and `attributes` integer (`node_count`, `processes_per_node`, `process_count`, `cpu_cores_per_process`, `gpu_cores_per_process`, `memory`, `duration`, ...) has `minimum: 1`, so `"gpu_cores_per_process": 0` fails validation (422) and no job is created. Leave the field out (the helper's `bash_job()` omits `gpu_cores_per_process` when `gpus=0`).
- **No `Idempotency-Key` header** (400, see Compute).
- **head/tail `lines` is ignored** (completed task, empty content). Use `bytes`.
- **`/filesystem/tail` fails `[Errno 22] Invalid argument` when `bytes` > file size.** Use `stat`, then `view` with `offset = size - n` (the helper's `tail()` does this).
- **`view` needs `size`** (default 0 returns nothing). **`ls` `recursive` is ignored**: list one level at a time.
- **A 200 on a filesystem submit is not success**: poll the task.
- **Shared accounts:** in the `hackathon2610` mapping every participant is the same user, so home and project files are readable and writable by all of them. Use unique names (for example, prefix them with your sub) and never write secrets (tokens, keys) to ESnet storage.
- **`include_spec=true` returns the job's environment.** Don't put secrets in `environment`.
- **Costs are real.** Jobs bill the project's USD allocation for node time. Don't pin an 8-GPU node, or leave long `duration`s on idle jobs, without the user's say-so.
- **Untested here (exist in OpenAPI):** `mkdir`, `rm`, `cp`, `mv`, `upload` (multipart field `file` + `?path=`), `download`, `compress`, `extract`, `symlink`, `chmod`, `chown`, `file`. Probe before relying on them.

## Files

- `scripts/esnet_iri_client.py`: client and CLI (`status`, `nodetypes`, `whoami`, `projects`, `allocations`, `locations`, `endpoints`, `jobs`, `job`, `submit [--wait] [--node-type] [--instance-type] [--gpus]`, `cancel`, `output`, `ls`, `stat`, `file`, `view`, `head`, `tail`, `checksum`, `mkdir`, `rm`, `cp`, `mv`, `upload`). Library helpers `bash_job()` and `mpi_job()` build job bodies. Run `-h` for options.
- `references/esnet-iri-validation.md`: live validation log, curl recipes, and how the token is validated server-side.
