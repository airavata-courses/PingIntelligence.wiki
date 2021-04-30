# TASKS:
* Deploying our services across both the IU and TACC instances of Jetstream.
* Switching between TACC and IU VMs with no disruption of services over Network Failure.
* Using TACC and IU for “blue-green” deployments.
----------------------------------------------------------------------------------------

## Service Mesh
1. Injected sidecar proxy
2. Connects Control plane (istiod) with the data plane (pods with sidecar proxy)

#### Challenges:
*  Running Kiali Dashboard (CusterIP -> LoadBalancer)

## Blue - Green Deployment

Used HAProxy Server for managing TACC and IU VMs for blue-green deployments.

Assumption: IU/TACC clusters may go down but HAProxy Server won’t fail.
#### Advantages of using HA proxy Server
* Free, Open-source.
* Provides high-availability load balancer and proxy server across multiple servers.

#### Challenges faced:
* Configuring HAproxy (port conflicts with nginx)
* Extracting & loading DB states
* Identifying reasons of failover
* Building shell script for continuous monitoring using
HAProxy Server
