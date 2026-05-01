## SETTING UP A K8S CLUSTER ON A UBUNTU MACHINE VER 26.04 WITH t3.medium INSTANCE TYPE ON AWS. 

## The setup includes:

### 1 Control Plane (Master) Node

### 1 or more Worker Nodes

### Default AWS VPC (CIDR: 172.31.0.0/16)

### Containerd runtime

### Calico CNI (VXLAN mode)

### kubeadm, kubelet, kubectl installation

### Secure cluster bootstrap from the command line




# Enviroment has been set up and its expected setting up instance and shh into instance should not be a big problem


### AWS CLI is installed and configured

### EC2 instances are already launched

### You can SSH into all nodes

### Environment variables (e.g., instance IPs) are ready


![alt text](screenshots/running-instances.png)



## Note on the master Node the following port where opened: (Also note that just opening port 6443 will work)

#### port 6443 for Kubernetes API server (default k8s port) 

#### (2379 for etcd server client API, 


#### 10250 for Kubelet API, 

#### 10259 for kube-scheduler,


#### 10257 for kube-controller-manager)

## On worker node the following pods where opened

### TCP Inbound rule 10250 for Kubelet API

### TCP Inbound rule 10256 for kube-proxy incase of load-balancing


### TCP Inbound rule 10256 for kube-proxy incase of load-balancing


### UDP Inbound rule 10256 for kube-proxy incase of load-balancing


![alt text](screenshots/SG-on-masternode.png)

![alt text](screenshots/SG-on-workernode.png)




# Architecture


# components                         Description

### Control Plane        Runs API server, scheduler, controller manager, etcd

### Worker Nodes         Run application workloads (pods)

### CNI (Calico VXLAN)   Provides pod networking without BGP

### Container Runtime     containerd

### Pod CIDR             192.168.0.0/16 (non‑overlapping with AWS VPC)


# Disable Source/Dest Check on all nodes

## EC2 → Instance → Actions → Networking → Change Source/Dest Check → Disable



# 1. Prepare All Nodes (Master + Workers)


## Disable Swap

sudo swapoff -a

sudo sed -i '/ swap / s/^/#/' /etc/fstab



## Load Kernel Modules

cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter


## Configure Sysctl


cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF

sudo sysctl --system


# 2. Install and Configure containerd

sudo apt update

sudo apt install -y containerd


## Generate config:

sudo mkdir -p /etc/containerd

containerd config default | sudo tee /etc/containerd/config.toml


## Enable systemd cgroup:

sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml


![alt text](screenshots/containerd-installed-on-bothvm.png)

![alt text](screenshots/containerd-configured.png)

![alt text](screenshots/containerd-configured&&confirmed-running.png)


## Restart:

sudo systemctl restart containerd

sudo systemctl enable containerd


# 3. Install Kubernetes Components

sudo apt update

sudo apt install -y apt-transport-https ca-certificates curl gpg



## Add repo:

sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg


echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] \
https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /" \
| sudo tee /etc/apt/sources.list.d/kubernetes.list


## Install:


sudo apt update

sudo apt install -y kubelet kubeadm kubectl

sudo apt-mark hold kubelet kubeadm kubectl


# 4. Initialize the Control Plane (Master Node)


## Use a non-overlapping pod CIDR:


sudo kubeadm init \

--pod-network-cidr=192.168.0.0/16 \

--cri-socket unix:///run/containerd/containerd.sock


![alt text](screenshots/initialising-kubadm-on-masternode.png)

![alt text](screenshots/kubeadm-complet-initialised-with-the-join-command-outputed.png)




# 5. Configure kubectl on Master


mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config


# 6. Install Calico CNI (VXLAN Mode)


kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.2/manifests/calico-vxlan.yaml


## Check:


kubectl get pods -n kube-system


# 7. Join Worker Nodes


## On the master:


## run:

 `kubeadm token create --print-join-command` 


 ![alt text](screenshots/kubeadm-complet-initialised-with-the-join-command-outputed.png)
 
 ![alt text](screenshots/joining-workertomaster-node.png)


 ## or you copy from your terminal as it will displayed when you initialised your contol or master plan


# 8. Verify the Cluster


## run:

kubectl get nodes -o wide

kubectl get pods -A

![alt text](screenshots/both-nodes-ruunin-allpods-running-cluster-ready.png)


## Expected:

### All nodes: Ready

### All kube-system pods: Running

![alt text](screenshots/all-pods-running.png)





# k8s_kubeadm
