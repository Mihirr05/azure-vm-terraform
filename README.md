\# Azure Windows VM Deployment using Terraform



\## Overview

This repository demonstrates how to provision \*\*Windows Virtual Machines on Microsoft Azure\*\* using Terraform, following enterprise-grade best practices such as modular design, parameterization, and secure configuration.



The configuration is intentionally \*\*sanitized and generic\*\* to avoid exposing any organizational or production-specific details.



---



\## Architecture

The Terraform code provisions the following Azure resources:



\- Resource Group

\- Virtual Network

\- Subnet

\- Network Interfaces

\- Windows Virtual Machines



All resources are created using \*\*variable-driven configuration\*\* to support reusability and scalability.



---



\## Key Features

\- Windows Server 2022 VM deployment

\- Configurable VM count and size

\- Secure handling of credentials using variables

\- Centralized tagging strategy

\- Clean separation of infrastructure components

\- GitHub-safe (no sensitive data committed)



---



\## Tools \& Technologies

\- Terraform

\- Microsoft Azure

\- Azure Virtual Machines

\- Azure Networking (VNet, Subnet, NIC)



---



\## Repository Structure

```text

.

├── main.tf

├── terraform.tf

├── tfvars\_example.tf

├── provider.tf

├── .gitignore

└── README.md



