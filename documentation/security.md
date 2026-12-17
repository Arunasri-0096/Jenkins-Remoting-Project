# Jenkins Remoting Security

## Controller Isolation
The Jenkins Built-In Node executor count is configured to zero.

## Agent Security
Both remote agents execute using the non-root user:
jenkins

## Workspace Isolation
Each agent uses a separate Docker volume for its workspace.

## Workload Isolation
Jobs are assigned to agents using Jenkins node labels.

## Verification
Docker inspection confirmed:
- Both agents use the jenkins user.
- Agent workspace volumes are separate.
- Both agents successfully execute remote pipeline jobs.

Note: These configurations demonstrate basic isolation.
Additional Docker security hardening can be implemented separately.
