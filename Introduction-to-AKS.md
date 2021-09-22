# Introduction to AKS

Azure Kubernetes Service (AKS) is a managed container orchestration service based on the open-source Kubernetes system, which is available on the Microsoft Azure public cloud. AKS is designed for organizations that want to build scalable applications with Docker and Kubernetes while using the Azure architecture. AKS helps manage much of the overhead involved, reducing the complexity of deployment and management tasks. 

## Benefits of AKS

The primary benefits of AKS are flexibility, automation, and reduced management overhead for administrators and developers. For example, AKS automatically configures all of the Kubernetes nodes that control and manage the worker nodes during the deployment process and handles a range of other tasks, including Azure Active Directory (AD) integration, connections to monitoring services, and configuration of advanced networking features such as HTTP application routing. Users can monitor a cluster directly or view all clusters with Azure Monitor.
Because AKS is a managed service, Microsoft handles all Kubernetes upgrades for the service as new versions become available. Users can decide whether and when to upgrade the Kubernetes version in their own AKS cluster to reduce the possibility of accidental workload disruption.

## Architecture of AKS

When a user creates an AKS cluster, a control plane is automatically created and configured. The control plane is a managed Azure resource the user cannot access directly. The control plane contains resources that:

- provide interaction for management tools
- maintain the state and configuration of the Kubernetes cluster
- schedule and specify which nodes run the workload 
- oversee smaller actions, such as replicating Kubernetes pods or handling node operations.

The user defines the size and number of nodes, and the Azure platform configures a secure communication between the nodes and the control plane.

An AKS cluster has at least one node. Central processing unit and memory are the node resources used to help the node function as part of a cluster. Nodes with similar configurations are grouped together into node pools.

AKS deployments also cover two resource groups. One group is only the Kubernetes service resource, while the other is the node resource group. The node resource group contains all of the infrastructure resources associated with the cluster. A service principal or managed identity is needed to create and manage other Azure resources.