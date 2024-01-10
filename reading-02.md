## Explain the levels of abstraction in AWS to someone without a technical background.

## What are the control plane and data plane responsible for in container abstraction?
### control panel:
-manages and orchestrates container deployments
- Schedules containers on nodes (considering resources and requirements)
- Scales containers up/down based on demand
- Handles container lifecycle (creation, deployment, updates, termination)
- Enforces security, networking, resource allocation policies
- Monitors container health and takes corrective actions
### data panel
- Executes container workloads
- Runs application code within containers
- Manages networking (container-to-container and external)
- Handles local storage for containers (if applicable)

## Where does AWS Lambda fall in the layers of abstraction and what makes it so special?
### Layers of Abstraction:
-Infrastructure as a Service (IaaS): Provides raw virtual servers and resources.
-Platform as a Service (PaaS): Offers pre-built platforms for developing and deploying applications, abstracting away much of the infrastructure management.
-AWS Lambda: Sits above PaaS, offering event-driven, serverless computing. You upload your code, and Lambda takes care of provisioning, managing, and executing it in response to events