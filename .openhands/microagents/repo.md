# Syncforce Repository Overview

## Project Description
Syncforce is intended to synchronize data between Salesforce and a MySQL datastore. While the current repository does not yet contain application code, the project is expected to provide tooling or services that replicate Salesforce objects into a relational database for downstream analytics or integration workloads.

## Repository Structure
At present the repository is empty aside from Git metadata. As development proceeds, expect top-level directories for source code (e.g., `src/` or `lib/`), infrastructure or configuration (such as `config/`), and automation scripts. The `.openhands/microagents` folder added here is reserved for workspace documentation intended to help new contributors ramp up quickly.

## Getting Started & Useful Commands
No build or runtime tooling has been checked in yet. Once implementation begins, you will likely need:
- A recent Python or Node.js runtime (depending on the chosen stack) along with Salesforce and MySQL credentials.
- Database migration or ETL scripting tools, potentially orchestrated via `make`, `npm`, or similar command runners.
- Test harnesses such as `pytest`, `jest`, or integration suites interacting with Salesforce sandboxes and a local MySQL instance.

In the absence of committed scripts, start by cloning the repository and aligning on the planned architecture. Confirm which language and frameworks the team intends to use, then add dependency manifests (`requirements.txt`, `package.json`, etc.) and CI configuration.

## Next Steps for Contributors
1. Coordinate with project stakeholders to gather detailed requirements on which Salesforce objects and sync cadence are needed.
2. Establish local development prerequisites, including environment variables for Salesforce OAuth and a seeded MySQL database.
3. Set up automated testing and deployment pipelines early to ensure data integrity and timely replication once code is introduced.

Document any discoveries in this folder so future contributors have a single place to reference setup steps and design decisions.
