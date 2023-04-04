# The OCI Newsletter S2E3

### Welcome to a new edition of the OCI Newsletter. 

In this release, we'll be checking out some new additions to Cloud Native services like Container Engine for Kubernetes and OCI Functions, as well as the biggest news from the month of March.


[![The Latest and Greatest in OCI - Episode 2, March 2023](https://i.postimg.cc/xCBSTB30/Screenshot-2023-04-04-at-11-29-32.png)](https://youtu.be/VT7MI6SDx2c)

### **Let's get started!**

## 1. NVIDIA Chooses Oracle Cloud Infrastructure for AI Services

Oracle has extended its collaboration with NVIDIA to include running strategic NVIDIA AI applications on the new Oracle Cloud Infrastructure (OCI) Supercluster™. NVIDIA has selected OCI as the first hyperscale cloud provider to offer NVIDIA DGX Cloud™, an AI supercomputing service, at massive scale. 

In addition, NVIDIA is running NVIDIA AI Foundations, its new generative AI cloud services, which are available through DGX Cloud, on OCI.

[Read all about it](https://social.ora.cl/60103C46a)

 
## 2. Java 20 is here

Oracle is proud to announce the general availability of JDK 20. This release is the 11th Feature Release delivered on time through the six-month release cadence. 

Along with thousands of performance, stability and security updates, Java 20 delivers dozens of new features and enhancements, including updates to Project Amber, Project Loom and Project Panama.

>Oracle JDK 20 is not a long-term support (LTS) release, therefore it will receive updates only until it is superseded in six months by JDK 21.

[Read all about it](https://social.ora.cl/60113fFAW)

## 3. GraalVM JDK 20 dev builds are now available

To celebrate the release of Java 20, we prepared GraalVM JDK 20 dev builds, so you can use the latest Java and GraalVM features together.

[Try the new version out](https://t.co/ajdALlm3zi)

## 4. OCI Functions now offer support for pre-built functions

Pre-Built Functions provide you with a catalog of ready-to-use tasks or actions implemented using Oracle Cloud Infrastructure Functions. 

You don't need to write, build, package, and maintain function code. 

>Pre-Built functions can leverage the existing integration between Functions and various OCI services like Event Rules, and Service Connector Hub to offer a seamless integration experience.

[Read more](https://medium.com/@liana.lixandru/pre-built-functions-are-now-available-in-oracle-cloud-infrastructure-functions-406ceb094209) about it from our expert or check out the [official documentation](https://docs.oracle.com/en-us/iaas/Content/Functions/Tasks/functions_pbf_creating_prebuilt.htm).


## 5. Updates to Oracle Container Engine for Kubernetes

### a. Enhanced clusters now available

- Simplify node management through the use of virtual nodes.
- Deploy and configure cluster add-ons in a more granular way.
- Strengthen cluster security through the use of workload identity.
- Provision more worker nodes per cluster.
- Rely on a financially-backed service level agreement (SLA) tied to Kubernetes API server uptime and availability.

>You can continue to create basic clusters as before. Basic clusters support all the core functionality provided by Kubernetes and Container Engine for Kubernetes. You can also upgrade existing basic clusters to enhanced clusters.

For more information, see [Working with Enhanced Clusters and Basic Clusters](https://docs.oracle.com/iaas/Content/ContEng/Tasks/contengworkingwithenhancedclusters.htm).

### b. Support for virtual node pools and virtual nodes

Virtual nodes provide a serverless Kubernetes experience, enabling you to run containerized applications at scale without the operational overhead of managing, scaling, upgrading, and troubleshooting the node infrastructure. Virtual nodes provide granular pod-level elasticity and pay-per-use pricing. 

>Virtual node pools and virtual nodes are only available with enhanced clusters.

For more information, see [Working with Virtual Nodes](https://docs.oracle.com/iaas/Content/ContEng/Tasks/contengworkingwithvirtualnodes.htm).

### c. Support for additional GPU shapes

Container Engine for Kubernetes now supports the following additional GPU shapes:

- BM.GPU.A100-v2.8
- BM.GPU.GM4.8
- BM.GPU.A10.4
- BM.GPU.GU1.4
- VM.GPU.A10.1
- VM.GPU.GU1.1
- VM.GPU.A10.2
- VM.GPU.GU1.2

For more information, see [GPU shapes supported by Container Engine for Kubernetes](https://docs.oracle.com/iaas/Content/ContEng/Tasks/contengrunninggpunodes.htm#contengrunninggpunodes_topic-supportedgpushapes).


## 6. Other announcements

### DevOps now supports validating external connection
DevOps now includes the ability to validate connections to external code repositories to ensure that personal access tokens are active. This new feature will help users ensure that their DevOps pipeline is working correctly, and that their code is being accessed securely. 

Read more about this new feature [here](https://docs.oracle.com/en-us/iaas/Content/devops/using/validate_connection.htm)

### Independently manage instances in a cluster network by using compute clusters
A new type of cluster network called a compute cluster is now available in Oracle Cloud Infrastructure. Compute clusters allow users to independently manage instances in a cluster network, providing greater flexibility and control over infrastructure. 
A compute cluster is an empty remote direct memory access (RDMA) network group. After the RDMA group is created, you can add instances to the group, or delete instances from the group. 

Learn more about compute clusters and how to use them [here ](https://docs.oracle.com/iaas/Content/Compute/Tasks/compute-clusters.htm) and [here](https://docs.oracle.com/iaas/Content/Compute/Concepts/cluster-networks.htm).

### New Release for Data Integration
Oracle Cloud Infrastructure Data Integration has received a new release, featuring several new capabilities.  The new release includes several new features, such as copying a project and its design artifacts within a workspace or from one workspace to another, creating an application from a pre-built template, enabling public logging, saving a copy of the integration task, and using higher-order functions with data flow operators. The update also includes bug fixes related to issues with JSON output, parameterized request body, and downstream SQL task run failure.

Learn more about the new features in [Data Integration](https://docs.oracle.com/iaas/data-integration/home.htm).