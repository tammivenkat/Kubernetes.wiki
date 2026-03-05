Step 4 — Fresh Install (We Do It Properly)

We will install k3s in a controlled way and observe:

What processes start
What ports open
What network interfaces appear
What directories are created

Install command (standard single node):

### curl -sfL https://get.k3s.io | sh -

After install:

Run:
sudo kubectl get nodes

🔥 What We Will Learn During install
While installing, we’ll analyze:

API Server process
Embedded scheduler
Controller manager
containerd
flannel
etcd/sqlite

You will understand" How k3s bundles everything in one binary

🚀 Step 1 — Install k3s (Controlled Way)

Run:

### curl -sfL https://get.k3s.io | sh -

Wait until installation completes.

🚀 Step 2 — Immediately Observe System

1️⃣ Check service
systemctl status k3s --no-pager

2️⃣ Check processes
ps aux | grep k3s

3️⃣ Check listening ports
sudo ss -lntp

Look for:
6443 (API Server)

4️⃣ Check network interfaces
ip a

Now you should see:

flannel.1

cni0

We will analyze exactly when they appear.

5️⃣ Check node status
sudo kubectl get nodes


🧠 What You Are About To Learn

In k3s:

API Server

Scheduler

Controller Manager

containerd

kubelet

flannel

All run inside one binary

Unlike kubeadm clusters, k3s is compact.

You will now understand:

What components are bundled
What components are external
What changes in single-node setup

⚡ Do NOT Create Any Pod Yet

We first study:

Control plane internals

System pods

Network creation

Runtime architecture

