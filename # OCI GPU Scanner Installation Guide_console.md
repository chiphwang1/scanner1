# OCI GPU Scanner Installation Guide

❗❗**IMPORTANT:** This guide focuses on installing the **OCI GPU Scanner Control Plane** through the **OKE Console**, which provides a simplified, guided workflow for deploying the control plane. This method is the **recommended approach** for most users, as it automates resource creation and configuration within your OCI Console.

## Product Components

OCI GPU Scanner has 2 main components:
* **OCI GPU Scanner Control Plane** -Installed on a single OKE cluster to manage and monitor multiple OKE clusters.  
* **OCI GPU Data Plane Client Plugin** - Deployed as a Kubernetes DaemonSet on each monitored OKE cluster, running on every GPU compute node.

### Deploying OCI Scanner to an Existing OKE Cluster
**Steps:**

1. In the OCI Console, go to Developer Services > Kubernetes Clusters (OKE) > [Cluster Name] > Cluster Details, then select Deploy OCI GPU Scanner.

   <a href="images/deploy1.png" target="_blank">
     <img src="images/deploy1.png" alt="OKE cluster list page" width="700" style="border: 1px solid #ddd; border-radius: 4px;">
   </a>

2. This will redirect to the Oracle Resource Manager (ORM) page. Select "I have reviewed and accept the Oracle Terms of Use" and click Next.

   <a href="images/orm.png" target="_blank">
     <img src="images/orm.png" alt="OKE cluster list page" width="700" style="border: 1px solid #ddd; border-radius: 4px;">
   </a>

3. If deploying to an existing cluster, clear the "Create new OKE cluster?" option, then select the cluster where you want to deploy OCI GPU Scanner.

   <a href="images/unselect.png" target="_blank">
     <img src="images/unselect.png" alt="OKE cluster list page" width="700" style="border: 1px solid #ddd; border-radius: 4px;">
   </a>

4. **Configure the installation options:**

   - Specify the **namespace** for deploying **OCI GPU Scanner** (default: `lens`).  
   - Select **Create IAM Policy** if an IAM policy needs to be created.  
   - Enter a **Grafana Admin Password** (default: `admin123`).  
   - (Optional) Provide a **Superuser Email**.  
   - Enter a **Superuser Username** (default: `admin`).  
   - Click **Next** to continue.

   <a href="images/config_options.png" target="_blank">
     <img src="images/config_options.png" alt="OKE cluster list page" width="700" style="border: 1px solid #ddd; border-radius: 4px;">
   </a>


5. Review your configuration and confirm the installation and click created

   <a href="images/confirm.png" target="_blank">
     <img src="images/confirm.png" alt="OKE cluster list page" width="700" style="border: 1px solid #ddd; border-radius: 4px;">
   </a>


### Deploy the OCI GPU Scanner to a New OKE Cluster
**Steps:**

1. In the OCI Console, go to Developer Services > Kubernetes Clusters (OKE) > [Cluster Name] > Cluster Details, then select Deploy OCI GPU Scanner.

   <a href="images/deploy1.png" target="_blank">
     <img src="images/deploy1.png" alt="OKE cluster list page" width="700" style="border: 1px solid #ddd; border-radius: 4px;">
   </a>

2. This will redirect to the Oracle Resource Manager (ORM) page. Select "I have reviewed and accept the Oracle Terms of Use" and click Next.

   <a href="images/orm.png" target="_blank">
     <img src="images/orm.png" alt="OKE cluster list page" width="700" style="border: 1px solid #ddd; border-radius: 4px;">
   </a>   


3.Ensure the Create new OKE cluster? option remains selected to provision a new OKE cluster for this deployment.

   <a href="images/new_cluster.png" target="_blank">
     <img src="images/new_cluster.png" alt="OKE cluster list page" width="700" style="border: 1px solid #ddd; border-radius: 4px;">
   </a>

4. **Configure the installation options:**

   - Specify the **namespace** for deploying **OCI GPU Scanner** (default: `lens`).  
   - Select **Create IAM Policy** if an IAM policy needs to be created.  
   - Enter a **Grafana Admin Password** (default: `admin123`).  
   - (Optional) Provide a **Superuser Email**.  
   - Enter a **Superuser Username** (default: `admin`).  
   - Click **Next** to continue.

   <a href="images/config_options.png" target="_blank">
     <img src="images/config_options.png" alt="OKE cluster list page" width="700" style="border: 1px solid #ddd; border-radius: 4px;">
   </a>

5. Review your configuration and confirm the installation and click created

   <a href="images/confirm.png" target="_blank">
     <img src="images/confirm.png" alt="OKE cluster list page" width="700" style="border: 1px solid #ddd; border-radius: 4px;">
   </a>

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