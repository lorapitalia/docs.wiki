![](https://miro.medium.com/v2/resize:fit:720/0*A1RCAgxC76q-wfvH.png)
###### by [Renjith Ravindranathan](https://faun.pub/building-a-multi-region-kubernetes-worker-nodes-cluster-with-tailscale-vpn-646f6767bda6)

Tailscale VPN is a mesh VPN solution that leverages modern encryption and networking protocols to create a secure and seamless network fabric. It allows users to connect their devices and networks across different locations, regardless of network boundaries or firewalls. Tailscale is built on WireGuard, a high-performance VPN protocol, and uses a unique cryptographic key-based authentication system.

So in this article, I will take you through the steps to install and configure Tailscale agent and also illustrate the usage, with my usecase of setting up Kubernetes Cluster with worker nodes from different Geos.

### Setup & Installation
1. The first step is to create a free account in Tailscale site (https://login.tailscale.com/start)
2. Once you have created the account, next step is to install the Tailscale agents on the devices where you want the connectivity. Below is the command used to install agents on Linux Devices. You can find the link for the download for rest of OS flavors [here](https://tailscale.com/download/linux)

 ```sh
curl -fsSL https://tailscale.com/install.sh | sh
```

3. Towards the end of the installation, you would be asked to login to the portal and authenticate. Once authenticated, your device      would be connected and assigned an IP
4. To check the status of the Tailscale VPN
```sh
tailscale status
```

## Setup Kubernetes Workers Nodes on Tailscale VPN
As per design, the worker nodes should be on the same network as the control in order to register and communicate. This criteria makes a bit challenging to build a Kubernetes Cluster if you have worker nodes on different Geos that is also on different network. For my case, I had a requirement to build K3s Kubernetes Cluster on multiple edge devices situated in EU and Asia. Thanks to Tailscale VPN, I was able to build one :)

Now lets look at the steps for creating the cluster. Please note the below steps are created based on the assumption that you have Tailscale configured in the devices, which will be candidate for the worker nodes

### Steps
1. Initialize K3s Control plane in the main node. Also ensure that Tailscale agent is running by checking the status command
```sh
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="server --write-kubeconfig-mode 644 --snapshotter=native --kubelet-arg=runtime-request-timeout=15m --cluster-cidr=10.10.0.0/16" INSTALL_K3S_VERSION="v1.26.6+k3s1" sh -s -
```

2. Once the cluster is up, get the agent token from the cluster
```sh
sudo cat /var/lib/rancher/k3s/server/token
```

3. Remote into the worker node configured with Tailscale and execute the below command
```sh
TOKEN="<Tokenfrommainnode>"
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="agent" INSTALL_K3S_VERSION="v1.26.3+k3s1" K3S_URL=https://<TailescaleIPMainNode>:6443 K3S_TOKEN=$TOKEN sh -s - --snapshotter=native --kubelet-arg=runtime-request-timeout=15m"
```

4. After execution, please do a reboot of the worker node. Slowly this node would join the control plan
![](https://miro.medium.com/v2/resize:fit:720/1*dhBEfYi1cxmiaEg_6hJayA.png)

So convenient right? With Tailscale, I was able to solve the most pressing problem with Kubernetes networking and create a stable and low latency path for the worker nodes.

## Conclusion
Tailscale VPN offers a modern and user-friendly approach to secure network connectivity. Its simplicity, zero-trust security model, mesh networking, and cross-platform support make it an attractive choice for individuals and businesses alike. By leveraging Tailscale, users can establish secure connections effortlessly, enabling remote work, multi-site connectivity, and IoT deployments while ensuring the privacy and integrity of their data. As digital connectivity continues to evolve, Tailscale VPN stands at the forefront, providing a reliable and efficient solution for secure network communication.

#### References
* [Tailscale](https://tailscale.com/kb/)
* [K3s](https://docs.k3s.io/)