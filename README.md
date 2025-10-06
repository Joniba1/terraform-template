## Overview

This template provides a standardized structure for managing Terraform configurations with isolated `dev` and `prod` environments.

The included `.devcontainer/devcontainer.json` is configured with:

- Preinstalled **Terraform CLI**
- **Google Cloud SDK (gcloud)** for authentication and deployment

## Requirements

Before you begin, ensure the following tools are installed on your system:

- [Docker Desktop](https://www.docker.com/products/docker-desktop)
- [Visual Studio Code](https://code.visualstudio.com/)
- [Dev Containers Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)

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

