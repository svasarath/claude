# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Environment Overview

This is a multi-project home directory for an Azure-focused infrastructure and web development environment at **Fusion5 Business Solutions**. Projects live under `~/OneDrive - FUSION5 Business Solutions/Documents/`.

## Key Projects

### PHP Web Application (wwwroot)
**Path:** `~/OneDrive - FUSION5 Business Solutions/Documents/wwwroot`
- **Framework:** Yii 2 Advanced Project Template (PHP >= 8.2)
- **Package manager:** Composer

**Common commands:**
```bash
composer install                   # Install dependencies
composer update                    # Update dependencies
php yii migrate                    # Run database migrations
php yii migrate/down               # Rollback last migration
php yii serve                      # Start dev server (frontend)
php yii test                       # Run tests via Codeception
./vendor/bin/codecept run          # Run all tests
./vendor/bin/codecept run unit     # Run unit tests only
```

**Structure:**
- `frontend/` — Public-facing web app
- `backend/` — Admin panel
- `common/` — Shared models, components, config
- `console/` — CLI commands and migrations
- `admin/` — Additional admin area

### Azure Virtual Desktop (AVD) Build
**Path:** `~/OneDrive - FUSION5 Business Solutions/Documents/VSS/AVDBuild`
Also mirrored at: `~/OneDrive - FUSION5 Business Solutions/Documents/GitHub/rfus-AVD`

- **Stack:** Terraform + Packer + PowerShell
- Provisions Azure Virtual Desktop with AADDS, FSLogix, Azure Files, Bastion

**Terraform commands:**
```bash
terraform init      # Initialize modules and providers
terraform plan      # Preview changes
terraform apply     # Apply infrastructure changes
terraform destroy   # Tear down resources
```

**Packer (image builds):**
```bash
packer init .       # Initialize Packer plugins
packer build .      # Build Windows 11 Multiuser image
```

**Build order for Terraform modules:**
1. `base/` — Core resource group, VNet, subnets
2. `aadds/` — Azure AD Domain Services
3. `files/` — Azure Files (FSLogix storage)
4. `management/` — Management VM, Bastion
5. `avd/` — AVD host pool, app groups, session hosts

### Terraform Training (Azure Networking)
**Path:** `~/OneDrive - FUSION5 Business Solutions/Documents/Terraform`
- Pluralsight course files: "Implementing Terraform on Microsoft Azure"
- Modules: VNets, peering, remote state, Azure DevOps, app deployments, ARM templates

### PowerShell Scripts
**Path:** `~/OneDrive - FUSION5 Business Solutions/Documents/Scripts`
- AD bulk user creation, GPO management, Office 365 admin, Windows update utilities, AVD image customization

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Cloud | Microsoft Azure |
| IaC | Terraform (HCL), Bicep/ARM |
| Image building | HashiCorp Packer |
| Web backend | PHP 8.2+, Yii 2 |
| Scripting | PowerShell |
| Package mgmt | Composer (PHP) |
| Source control | Git (multiple repos) |

## Azure Context

- **Organization:** Fusion5 Business Solutions (NZ)
- **Primary cloud:** Microsoft Azure
- **Key services used:** Azure Virtual Desktop, Azure AD Domain Services, Azure Files, Azure Storage, Azure DevOps, Bastion Host, Virtual Networks

## Git Repositories

Multiple independent git repos exist under the Documents directory:
- `Documents/CAF/salab-caf` — Cloud Adoption Framework lab
- `Documents/GitHub/F5-BF-Transfer` — Transfer project
- `Documents/GitHub/Vnet-HubandSpoke` — Hub-and-spoke networking
- `Documents/VSS/` — Visual Studio solutions (ARM, Bicep, various labs)
- `Documents/VSS/salab` — Lab environment
