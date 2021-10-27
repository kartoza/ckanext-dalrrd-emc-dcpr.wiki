This page lists the requirements that we expect the production environment to meet in order to be able to deploy the EMC/DCPR system. It is being generated in scope of [issue #46](https://github.com/kartoza/ckanext-dalrrd-emc-dcpr/issues/46) 

## Compute nodes

{Please list here the number of nodes and their minimum specs (cpu, RAM)}

For k8s based deployment, we recommend 3 Kubernetes nodes at minimum for High Availability setup.

For CPU computes, total minimum required:
- 1 for ckan-web
- 1 for ckan-db
- 1 for datastore-db
- 3 for solr (anticipate HA replicas)
- 3 for redis (anticipate HA replicas)
- 3 reserved cpus to anticipate HA setup for the main web+database stack

Since k8s runs on top of VM on top of Windows, for each nodes we need:
- 2 cpus at minimum for host services (the windows kernel, linux vm, and k8s daemon).

Total minimum CPU computes: 14 vCPU.

You can distribute these CPU computes across 3 nodes or more as long as each nodes have at minimum 2 CPU.
For example:

3 nodes of: 4 vCPU + 4 vCPU + 8 vCPU (because usually physical server cores is a multiple of 2).

If in the future the production env needs more replicas/sharding instance, it is easier to just add more nodes to it with 4 or 8 vCPU. The decision depends on the load to the production instance (user traffics or background spatial processing/indexing jobs).

For RAM requirements, 8GB is minimum for each node. One node needs to have 16GB at minimum for dedicated solr pod/job.

Note that these are the compute and RAM requirements that needs to be given to the WLS 2 instance or Hyper-V VM in each node.

As a rule of thumb, we reserved 5 GB RAM and 2 physical cores for the host.
The minimum physical server configuration if we are using Windows becomes:

3 nodes of: 6 CPU/ 13 GB RAM + 6 CPU/ 13 GB RAM + 10 CPU / 21 GB RAM

## Storage nodes

{Please list here the capacity of the storage nodes, if any}

Preferably all nodes uses SSDs.
Runtime images uses 40GB at minimum for each node in the main partition/volume.
Secondary partition/volumes can be used as the application data storage, which sizes depends on the dataset used.

## Software components

{List the base software that is required, including specific versions or other particularities\

### OS

If we are using Windows, preferably use Windows OS for cloud native application, which is semi-annual channel (SAC release) with WSL2 support. Currently available versions are 1909, 2004, and 20H2 Standard Code Edition (it will be without GUI), with the later version being the latest.

If this is not possible, Windows Server Long Term Servicing Channel (LTSC) 2019 or 2022 is the next best option in Windows Server. Hyper-V VM must be enabled with nested virtualization.

If Linux OS is possible, we recommend Ubuntu Server 20.04 LTS.

### Host Applications/Software

In the case of Windows Server Standard Core Edition SAC release:
- WSL2
- Ubuntu/Debian in WSL2
- k3s/microk8s in WSL2

In the case of Windows Server Standard Edition LTSC release:
- Hyper-V VM with nested virtualization
- Ubuntu 20.04 LTS in Hyper-V
- k3s/microk8s in Ubuntu Hyper-V VM

In the case of Linux OS
- k3s

### VM setup

In each node, if we use Windows Server, we only need either one WSL2 instance if it is available, or one Hyper-V VM instance.
The VM instance need to have maximum resources available from the host.
Reserve 2 CPU and 5 GB RAM for the host. 

### Helper Application

This application is installed so that the server maintainer can have easier access to the application/k8s production environment:
- Visual Studio Code
- Firefox Browser

## Network

{Please list here the network configuration that will be required, if any}

With HA setup, we need network configuration such that each node can access other node via private subnet address (internal address).
By default each node needs to be able to have outgoing traffic to the internet.
One Ingress/Load Balancer/Application Gateway (with public IP address) must exists that serves as a gateway to route incoming traffic to the k8s cluster nodes in these private subnet.


## Summary

For a Windows Server based deployment with k8s in a VM, the following table is the minimum physical configuration for High Availability setup

|Server|CPU|RAM|
|---|---|---|
|Server 1 | 6 | 13 GB |
|Server 2 | 6 | 13 GB |
|Processing-heavy server | 10 | 21 GB |

It is best to rounded up to the nearest available spec so we have more headroom for High Availability, in case further pod scaling/sharding is needed.

For each VM in the server, allocate 40 GB at minimum for the main partition, preferably using physical SSD.
Take into account size of storage needed to store application data and multiply by 2 (for fail-over replicas). Attach this as secondary storage in the VM.

Network Storage might be needed as a backup target for the cluster and application data.

Physical network setup should be arranged in a way that all these servers are in one co-located private subnet with static IP address for fast connection. One Load Balancer/Ingress/Application Gateway with public IP address is needed to route the traffic from the internet to the Kubernetes cluster nodes.