# hermes-skills

Agent skills for AmSC facilities, written for Hermes Agent in a Box (ALCF agent container) and readable by any agent that loads `SKILL.md` files.

- `esnet-iri-facility-api/`: the ESnet IRI Facility API on ESnet East (`https://iri-dev.ppg.es.net/api/v2`). Covers container jobs on Kubernetes (CPU, T4 and 8-GPU nodes, node and instance type selection, MPI where enabled), EFS files, USD allocations and status. It authenticates with a MyAmSC Personal Access Token in `AMSC_TOKEN`. The API's OpenAPI tag "Agent Skills" links to its `SKILL.md`.

Mount a skill read-only into the agent container, for example:

```bash
docker run -it --rm -e AMSC_TOKEN -v "$PWD/esnet-iri-facility-api:/opt/alcf/skills/esnet-iri-facility-api:ro" ghcr.io/jtchilders-ai-assistant/alcf-agent:latest
```

Keep tokens in the environment, never in files in this repository. `run.sh` is ignored by git for that reason.
