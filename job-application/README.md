# job-application skill

A Claude skill that turns a job posting link into a fit check, a Jira ticket under a weekly epic, and a tailored Google Docs resume built from a portfolio content repo.

## Setup

1. Copy `config.example.yaml` to `config.yaml` and fill in your values. `config.yaml` is git-ignored.
2. Connect the Atlassian, Google Drive and Google Docs connectors in Claude.
3. Add this folder (with your `config.yaml`) as a skill.

Jira cloud ID and your account ID are looked up at runtime, so they never need to be stored.
