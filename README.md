# Jenkins Remoting Project

## Project Overview

This project demonstrates Jenkins Controller-Agent architecture using Docker containers.

Two remote Linux agents are connected to a Jenkins Controller to distribute workloads and execute CI/CD pipeline jobs in parallel.

## Technologies Used

* Jenkins
* Docker
* Linux
* Jenkins Remoting
* Java 21
* Git and GitHub

## Architecture

* Jenkins Controller
* Linux Agent 1
* Linux Agent 2
* Docker Network: jenkins-network

## Project Implementation

1. Configured Jenkins Controller using Docker.
2. Created two Linux inbound agents.
3. Connected agents to Jenkins Controller using Jenkins Remoting.
4. Verified both agents in the Jenkins Nodes dashboard.
5. Executed pipeline jobs on both remote agents.
6. Implemented parallel workload distribution.
7. Configured controller executors to zero.
8. Verified both agents run using the non-root jenkins user.
9. Verified separate Docker workspace volumes.

## Security Implementation

* Jenkins agents run as non-root user jenkins.
* Separate Docker workspace volumes are configured.
* Controller executors are disabled.
* Agent jobs use node labels.
* Each agent has its own execution environment.

## Pipeline Execution

Both remote agents successfully executed pipeline stages.

Parallel execution result:

* Agent 1: SUCCESS
* Agent 2: SUCCESS

Final Jenkins build status: SUCCESS.

## Conclusion

Successfully implemented Jenkins Remoting with two Docker-based Linux agents, parallel workload distribution, remote job execution and basic node isolation.

## Author

DevOps Internship Project
## Screenshots



\### Jenkins Dashboard

!\[Jenkins Dashboard](screenshots/jenkins-dashboard.png)



\### Agent Status

!\[Agent Status](screenshots/agent-status.png)



\### Parallel Pipeline Execution

!\[Parallel Build](screenshots/parallel-build-success.png)

