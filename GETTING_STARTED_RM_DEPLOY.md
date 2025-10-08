# Getting Started with OCI GPU Scanner Quickstart

**❗❗Important: The instructions below are for creating a new standalone deployment. To install OCI GPU Scanner on an existing OKE cluster, please refer to the [Install OCI GPU Scanner to an Existing OKE Cluster](GETTING_STARTED_HELM_DEPLOY.md)**

## Solution Components

- **OCI GPU Scanner Control Plane:** Install one per tenancy.
- **OCI GPU Data Plane Plugin:** Runs on each monitored GPU compute machine.


## Installing OCI GPU Scanner as a Standalone Service

This guide walks you through installing and using OCI GPU Scanner in your OCI Tenancy.

The quick start resource manager/terraform template installs everything in one deployment in your OCI tenancy. Below is the breakdown of the services deployed:

- **VCN** with required networking and security for OKE.
- **OKE Cluster** with 3 VM Flex E3 instances (10 OCPU, 100GB each - recommended)
- **OCI GPU Scanner Application** including:
   - OCI GPU Scanner Portal (Control Plane/UI)
   - OCI GPU Scanner Backend API
   - Prometheus Server (metrics collection)
   - Grafana Server (dashboards and visualization)
   - PostgreSQL Database (internal use)
- **IAM Policies** required for the scanner (automatically created).
See the [Oracle IAM policies documentation for more information.](https://docs.oracle.com/en-us/iaas/Content/Identity/policieshow/Policy_Basics.htm)

### Step 1: Deploy OCI GPU Scanner Package

1. Click the **Deploy to Oracle Cloud** button below:

[![Deploy to Oracle Cloud](https://oci-resourcemanager-plugin.plugins.oci.oraclecloud.com/latest/deploy-to-oracle-cloud.svg)](https://cloud.oracle.com/resourcemanager/stacks/create?zipUrl=https://github.com/gablyu-oci/oci-lens-quickstart-test/releases/latest/download/oci-lens-quickstart.zip)

1. In **Create Stack:**

1. Click **Deploy to Oracle Cloud** above.
2. In **Create Stack**:
   - Accept the Oracle Terms of Use.
   - Name your stack (e.g., oci-lens-stack) or use the default.- 
   - Select the desired compartment and region. 
   - Configure parameters:
      - **Create IAM Policy:** Enable if you wish to create the workload identity IAM policy for the backend service account.
      - **IAM Policy Name:** Default is `corrino-lens-backend-workload-policy`
3. Click **Next**, then **Create**, and finally choose **Run apply** to provision the OCI GPU Scanner environment.
4. Monitor deployment progress in **Resource Manager → Stacks.** Once the status is Succeeded, the deployment is ready. Deployment may take up to 10 minutes. 

---

## Step 2: Access OCI GPU Scanner Portal

After deployment, retrieve external IPs/Domain names from the OKE cluster to access services:

Under Application Information in the resource manager tab, you will see the Portal URL and API URL. You may also see generated admin credentials (if you didn't supply your own).


## Step 3: Install OCI GPU Data Plane Plugin on GPU Nodes

This step is only 

1. **Navigate to Dashboards**: Go to the dashboard section
2. **Go to Tab - OCI GPU Scanner Install Script**:
   - You can use the script there and deploy the oci-scanner plugin on to your gpus nodes manually. 
   - Embed them into a slurm script if you run a slurm cluster.
   - Use the kubernetes objects for the plugin under the `oci_scanner_plugin` folder for a Kubernetes cluster. Refer to [Readme](oci_scanner_plugin/README.md).
   - use the same scripts to be added as part of your new GPU compute deployments through cloud-init scripts.
---

## Step 4: Explore Monitoring Dashboards

1. **Navigate to Dashboards**: Go to the dashboard section
2. **View Available Dashboards**:
   - **Standalone Nodes**: Monitor individual GPU instances
   - **OKE Clusters**: Monitor Kubernetes cluster health
   - **Cluster Networks**: Monitor RDMA network performance
3. **Create Monitoring Rings**: Select specific resources to create custom monitoring groups
4. **Access Grafana**: Go to "View Dashboard" under the Grafana URL
5. **Log in to Grafana**: Use default credentials. Username: `admin`; Password: `admin123`
6. **Access Additional Features**:
   - **Custom Queries**: Use Prometheus queries to create custom visualizations
   - **Alerting**: Set up alerts for critical GPU or cluster issues

---

## Cleanup

You can remove all resources in **one step**:

1. **Destroy the OCI GPU Scanner Stack**
   - Go to **Resource Manager → Stacks** in the OCI Console.
   - Select your **OCI GPU Scanner stack**.
   - Click **Destroy**, confirm, and wait until the job succeeds.

This will remove:
- The OKE cluster and all nodes
- The VCN and networking components
- All OCI GPU Scanner application components
- Associated storage and IAM policies (if created)

Once the stack is destroyed, your tenancy will be free of any OCI GPU Scanner-related resources.
