## Overview

This template provides a standardized structure for managing Terraform configurations with isolated `dev` and `prod` environments.

The included `.devcontainer/devcontainer.json` is configured with:

- Preinstalled **Terraform CLI**
- **Google Cloud SDK (gcloud)** for authentication and deployment

## Requirements

Before you begin, ensure the following tools are installed on your system:

- [Docker Desktop](https://www.docker.com/products/docker-desktop) – for running containerized development environments
- [Visual Studio Code](https://code.visualstudio.com/) – as your IDE
- [Dev Containers Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) – to run the Terraform environment in an isolated container
- [direnv](https://direnv.net/) – load environment variables from `.envrc`


## Project Structure

```bash
Project/
├── .devcontainer/
│   └── devcontainer.json
├── envs/
│   ├── dev/
│   │   ├── backend.tf
│   │   ├── locals.tf
│   │   ├── main.tf
│   │   ├── terraform.tf
│   │   └── variables.tf
│   └── prod/
│       ├── backend.tf
│       ├── locals.tf
│       ├── main.tf
│       ├── terraform.tf
│       └── variables.tf
├── modules/
```
