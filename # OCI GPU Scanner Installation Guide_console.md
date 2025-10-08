# OCI GPU Scanner Installation Guide

❗❗**IMPORTANT:** The instructions below are for installing to an existing OKE cluster. If you'd like to install OCI GPU Scanner as a standalone service, follow the steps here: [Install OCI GPU Scanner to an Existing OKE Cluster](#)

## Product Components

OCI GPU Scanner has 2 main components:
* **OCI GPU Scanner Control Plane** - A single installation on one OKE cluster that manages and monitors multiple OKE clusters
* **OCI GPU Data Plane Client Plugin** - Deployed as a Kubernetes DaemonSet on each monitored OKE cluster, running on every GPU compute node

With control plane installation, you also have the option to bring your own Prometheus server and Grafana server instead of using the provided instances.

## Installation Methods

You can install the OCI GPU Scanner Control Plane using one of the following methods:

### Method 1: Install via OKE Console (Recommended)

The OKE Console provides a streamlined installation experience through a guided interface to install the Control Plane Management Component.

**Steps:**

1. Navigate to your OKE cluster in the OCI Console
   
   <img src="images/deploy1.png" alt="OKE cluster list page" width="600">

2. Select the cluster where you want to install OCI GPU Scanner

   ![Screenshot Placeholder: OKE cluster details page]

3. Access the Add-ons or Extensions section

   ![Screenshot Placeholder: Add-ons/Extensions menu]

4. Locate OCI GPU Scanner in the available add-ons list and click "Install" or "Enable"

   ![Screenshot Placeholder: OCI GPU Scanner add-on tile]

5. Configure the installation options:
   - Choose whether to use dedicated Prometheus and Grafana instances or bring your own
   - Configure any additional settings as needed

   ![Screenshot Placeholder: Installation configuration page]

6. Review your configuration and confirm the installation

   ![Screenshot Placeholder: Installation confirmation page]

7. Monitor the installation progress

   ![Screenshot Placeholder: Installation progress/status page]

### Method 2: Install via Command Line/Kubernetes Manifests

[Existing installation method - detailed steps to be provided]

## What You'll Get After Installation

Once the installation steps are complete, you will have access to:

1. **OCI GPU Scanner Control Plane** - UI to help manage and monitor GPU nodes or OKE clusters
2. **OCI GPU Scanner Control Plane REST API Backend** - Manage operations programmatically through REST endpoints
3. **Dedicated OCI Scanner Prometheus Server** (open-source version) instance & Prometheus push gateway
4. **Dedicated OCI Scanner Grafana** (open-source version) for advanced monitoring, visualization, and alerting