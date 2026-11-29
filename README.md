# Megatron Action Demo

This repository shows the [Megatron GitHub Action](https://github.com/registryAIQ/megatron-github-action) scanning a small project, the way a customer would set it up.

It has two services, each pinned to old dependencies with known vulnerabilities:

- `web/`: a Node app using axios 0.21.1 (`package-lock.json`);
- `api/`: a Python app using old Flask, Jinja2, PyYAML, requests and urllib3 (`requirements.txt`).

## What happens

The workflow in [.github/workflows/megatron.yml](.github/workflows/megatron.yml) runs on every push to `main`, on every pull request, and by hand from the **Actions** tab. Each run:

1. builds an SBOM of both services on the runner (the source code never leaves GitHub);
2. sends only the SBOM to Megatron, which scans it into the project **Megatron Action Demo**;
3. puts the findings in this repository's **Security → Code scanning** tab, on the lockfiles, and in the job summary.

Pull requests fail when a high or critical vulnerability is found, to show the gate. Pushes to `main` only report, so `main` stays green.

## Try it

- Open the **Actions** tab and run **Megatron** with **Run workflow**.
- Or open a pull request that changes any file: the check fails and lists the vulnerable packages.
- Upgrade axios in `web/package.json` to the latest version in a pull request, and those findings go away.

## Setup

The workflow needs one repository secret, `MEGATRON_TOKEN`: a Megatron API token from **Developer → API tokens**. Without it, the action still runs, but checks the SBOM against the public OSV database instead of sending it to Megatron.
