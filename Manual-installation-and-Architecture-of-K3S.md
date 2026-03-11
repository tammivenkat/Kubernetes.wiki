### ### ### We’ll do a manual, verified installation of K3s, maintained by Rancher Labs.

We will:
Pin exact version
Download binary
Verify SHA256 checksum
Install manually
Create systemd service ourselves
Start and inspect deeply

### ✅ Step 1 — Decide Version (Pin It)
In my previous lab ran which is stable: v1.34.4+k3s1

We’ll install the same version for consistency.
Set version variable: VERSION="v1.34.4+k3s1"

### ✅ Step 2 — Download Binary
curl -LO https://github.com/k3s-io/k3s/releases/download/${VERSION}/k3s

### ✅ Step 3 — Download SHA256 Checksum
curl -LO https://github.com/k3s-io/k3s/releases/download/${VERSION}/sha256sum-amd64.txt

### ✅ Step 4 — Verify Integrity

Get expected checksum:

grep k3s sha256sum-amd64.txt

Now calculate local checksum: sha256sum k3s
⚠️ These two hashes MUST match exactly.

If they do → integrity verified.

We have to proceed if Checksum matched.

### ✅ Step 5 — Install Binary
chmod +x k3s
sudo mv k3s /usr/local/bin/

Verify:
k3s --version

You should see: k3s version v1.34.4+k3s1

### 🚀 Step 6 — Create Systemd Service (Manual Way)

Now we create service file:

sudo vi /etc/systemd/system/k3s.service

Paste below content:
[Unit]
Description=Lightweight Kubernetes
Documentation=https://k3s.io
After=network.target

[Service]
Type=exec
ExecStart=/usr/local/bin/k3s server
Restart=always
RestartSec=5
LimitNOFILE=1048576
LimitNPROC=1048576

[Install]
WantedBy=multi-user.target

Save the file and exit.

### ✅ Step 7 — Start Service
sudo systemctl daemon-reload
sudo systemctl enable k3s
sudo systemctl start k3s

Check status:

systemctl status k3s --no-pager

🧠 What We’ll Study Next

After it starts, we inspect:

What processes are running
What ports opened (6443 etc.)
What directories were created
What network interfaces appeared (cni0, flannel.1)
What system pods exist

You will understand how k3s bundles:

API Server
Scheduler
Controller Manager
containerd
kubelet
flannel

All inside one binary.

👉 We can Download + verify as normal user (venkat) or root user
👉 Install + move to system paths + create service as root (sudo)
Note:- Binary should owned by root user

🧠 Principle: Least Privilege

Never do everything as root.

We divide into:

🟢 Normal User (venkat)

Safe to do:

curl -LO ...
sha256sum ...
grep ...
chmod +x k3s
chown root:root k3s

Why?

You're only downloading files to your home directory
No system modification
No security risk

🔴 Root (sudo required)

Only when modifying system-level things:

sudo mv k3s /usr/local/bin/
sudo vi /etc/systemd/system/k3s.service
sudo systemctl daemon-reload
sudo systemctl enable k3s
sudo systemctl start k3s

Why?

Because you're:

Writing to /usr/local/bin
Writing to /etc/systemd
Starting privileged daemon
Binding to port 6443

🚨 Important

Never do this as root:

sudo curl ... | sudo sh

That's exactly what we are avoiding.

🎯 Correct Order For You
As normal user venkat:
VERSION="v1.34.4+k3s1"
curl -LO https://github.com/k3s-io/k3s/releases/download/${VERSION}/k3s
curl -LO https://github.com/k3s-io/k3s/releases/download/${VERSION}/sha256sum-amd64.txt
grep k3s sha256sum-amd64.txt
sha256sum k3s

Verify checksum.

Then use sudo only when required:
sudo mv k3s /usr/local/bin/
sudo vi /etc/systemd/system/k3s.service

🔥 This Is Real Production Practice

Note:- In enterprise environments: Binary downloaded by CI pipeline

Verified
Stored in artifact repository
Installed with privilege separation

We are now learning proper operational hygiene.

Go ahead and perform download + checksum as venkat.

Tell me if checksum matched. 🔥

That single binary is running:

API Server
Controller Manager
Scheduler
Embedded datastore
containerd
kubelet
CNI
CoreDNS
kube-proxy

All bundled. This is why k3s is lightweight.

🚀 Next: Validate Cluster Properly

By default, kubeconfig is created at:

/etc/rancher/k3s/k3s.yaml

But your normal user cannot access it yet.

✅ Step 1 — Configure kubectl for venkat

Run:
sudo cat /etc/rancher/k3s/k3s.yaml

You’ll see cluster config.

Now copy it for your user:

mkdir -p ~/.kube

sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config

sudo chown venkat:venkat ~/.kube/config

Very important: The file contains 127.0.0.1, so no modification needed since this is local server.


✅ Step 2 — Test Cluster
kubectl get nodes

You should see:

NAME             STATUS   ROLES                  AGE   VERSION
ubuntu-srelab    Ready    control-plane,master   ...   v1.34.4+k3s1

Then:

kubectl get pods -A

You should see system pods like:

coredns
metrics-server
local-path-provisioner
traefik
helm-install-traefik


🔎 Now We Inspect Like SRE

After you run kubectl get pods -A, we will analyze:

What namespaces exist
What CNI is used
What datastore is used
What service CIDR is
What pod CIDR is

Run:

kubectl get nodes
kubectl get pods -A

Paste output.

Now the real Kubernetes deep dive begins. 🔥

🧠 What Will Happen Internally

When you start it, k3s will:

Create /var/lib/rancher/k3s
Start containerd
Start API server (port 6443)
Start embedded etcd (or SQLite)
Deploy CoreDNS
Deploy flannel CNI
Deploy metrics-server

All from one binary.

venkat@ubuntu-srelab:~$ sudo systemctl stop k3s 
venkat@ubuntu-srelab:~$ sudo systemctl start k3s 
venkat@ubuntu-srelab:~$ systemctl status k3s --no-pager 
● k3s.service - Lightweight Kubernetes Loaded: loaded (/etc/systemd/system/k3s.service; enabled; vendor preset: enabled) Active: active (running) since Wed 2026-03-04 18:36:04 IST; 8s ago Docs: https://k3s.io Main PID: 27339 (k3s-server) Tasks: 52 (limit: 2226) Memory: 405.1M CPU: 9.793s CGroup: /system.slice/k3s.service ├─27339 "/usr/local/bin/k3s server" ├─27357 "containerd " "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" ""… ├─27937 /var/lib/rancher/k3s/data/cni/portmap ├─27986 /var/lib/rancher/k3s/data/4a9584f4b72a328dc77a958636e91442257c1890aaa66f0508b3604bf676dbdd/bin/containerd-shim-runc-v2 -name… ├─28013 /var/lib/rancher/k3s/data/cni/flannel ├─28020 runc --root /run/containerd/runc/k8s.io --log /run/k3s/containerd/io.containerd.runtime.v2.task/k8s.io/74f2be18e942fec0c4dfd… └─28031 /usr/sbin/iptables -t nat -C CNI-DN-57862f3b94cc161557ee3 -p tcp --dport 80 -s 10.42.0.10/24 -j CNI-HOSTPORT-SETMARK --wait Mar 04 18:36:12 ubuntu-srelab k3s[27339]: I0304 18:36:12.216289 27339 controllermanager.go:781] "Started controller" controller="repl…ontroller" Mar 04 18:36:12 ubuntu-srelab k3s[27339]: I0304 18:36:12.220824 27339 replica_set.go:243] "Starting controller" name="replicationcontroller" Mar 04 18:36:12 ubuntu-srelab k3s[27339]: I0304 18:36:12.220898 27339 shared_informer.go:349] "Waiting for caches to sync" controller…ontroller" Mar 04 18:36:12 ubuntu-srelab k3s[27339]: I0304 18:36:12.242450 27339 controllermanager.go:781] "Started controller" controller="cron…ontroller" Mar 04 18:36:12 ubuntu-srelab k3s[27339]: I0304 18:36:12.243177 27339 controllermanager.go:733] "Controller is disabled by a feature …stBundle"] Mar 04 18:36:12 ubuntu-srelab k3s[27339]: I0304 18:36:12.243443 27339 cronjob_controllerv2.go:145] "Starting cronjob controller v2" Mar 04 18:36:12 ubuntu-srelab k3s[27339]: I0304 18:36:12.243453 27339 shared_informer.go:349] "Waiting for caches to sync" controller="cronjob" Mar 04 18:36:12 ubuntu-srelab k3s[27339]: I0304 18:36:12.332475 27339 controllermanager.go:781] "Started controller" controller="pod-…ontroller" Mar 04 18:36:12 ubuntu-srelab k3s[27339]: I0304 18:36:12.333754 27339 gc_controller.go:99] "Starting GC controller" Mar 04 18:36:12 ubuntu-srelab k3s[27339]: I0304 18:36:12.333780 27339 shared_informer.go:349] "Waiting for caches to sync" controller="GC" Hint: Some lines were ellipsized, use -l to show in full. 
venkat@ubuntu-srelab:~$

### 🧠 First Important Observation

From status:

Main PID: 27339 (k3s-server)
Memory: 405.1M

That single binary is running:

API Server
Controller Manager
Scheduler
Embedded datastore
containerd
kubelet
CNI
CoreDNS
kube-proxy

All bundled, This is why k3s is lightweight.

🚀 Next: Validate Cluster Properly

### By default, kubeconfig is created at:

/etc/rancher/k3s/k3s.yaml

But your normal user cannot access it yet.

### ✅ Step 1 — Configure kubectl for normal user venkat

Run:

sudo cat /etc/rancher/k3s/k3s.yaml

You’ll see cluster config.

Now copy it for your user:

mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown venkat:venkat ~/.kube/config

Very important:

The file contains 127.0.0.1, so no modification needed since this is local server.

Also, we may get below error message while running below command.

venkat@ubuntu-srelab:~$ kubectl get nodes 
Command 'kubectl' not found, but can be installed with: sudo snap install kubectl 
venkat@ubuntu-srelab:~$

👌 this is expected.

Because we manually installed K3s, it does NOT install kubectl globally.

But here is something important:

👉 k3s already includes kubectl inside the binary.

instead we can use below command:

k3s kubectl

OR we can configure alias:

echo 'alias kubectl="k3s kubectl"' >> ~/.bashrc

source ~/.bashrc

✅ Step 2 — Test Cluster
kubectl get nodes

You should see:
venkat@ubuntu-srelab:~$ kubectl get nodes
NAME            STATUS   ROLES           AGE     VERSION
ubuntu-srelab   Ready    control-plane   6d15h   v1.34.4+k3s1

venkat@ubuntu-srelab:~$ kubectl get pods -A
NAMESPACE     NAME                                      READY   STATUS      RESTARTS      AGE
kube-system   coredns-695cbbfcb9-mm9nf                  1/1     Running     2 (13m ago)   6d15h
kube-system   helm-install-traefik-crd-wm886            0/1     Completed   0             6d15h
kube-system   helm-install-traefik-h7ps5                0/1     Completed   2             6d15h
kube-system   local-path-provisioner-546dfc6456-nr74b   1/1     Running     2 (13m ago)   6d15h
kube-system   metrics-server-c8774f4f4-4x2th            1/1     Running     2 (13m ago)   6d15h
kube-system   svclb-traefik-b1cc2035-774qs              2/2     Running     4 (13m ago)   6d15h
kube-system   traefik-55db578d67-qtkct                  1/1     Running     2 (13m ago)   6d15h
venkat@ubuntu-srelab:~$

🔥 Beautiful. Clean cluster. Fresh control plane. Exactly what we want.

You now have a fully working K3s cluster.

Let’s dissect it like an SRE.

### 🧠 1️⃣ Node Analysis
ubuntu-srelab   Ready   control-plane   v1.34.4+k3s1

Observations:

Single node cluster

Node is both: Control Plane and Worker

Version matches installed binary

Node is Ready → kubelet healthy

### 🧠 2️⃣ System Pods Breakdown

From kube-system namespace:

✅ DNS
coredns-695cbbfcb9-mm9nf

👉 CoreDNS

Handles:

Service discovery
Internal DNS resolution
pod-to-service communication

✅ Metrics
metrics-server-c8774f4f4-4x2th

👉 Metrics Server

Provides:

CPU/memory usage
Required for kubectl top
Used by HPA (Horizontal Pod Autoscaler)

✅ Storage
local-path-provisioner

👉 Default lightweight dynamic storage provisioner

Creates:

/var/lib/rancher/k3s/storage

This is why PVCs work out-of-box.

✅ Ingress Controller
traefik
helm-install-traefik
svclb-traefik

👉 Traefik

k3s automatically installs Traefik as:

Ingress Controller
Load balancer (for NodePort simulation)

That svclb-traefik pod is k3s internal service load balancer.

🔎 3️⃣ What Is NOT Visible?

You don’t see:

kube-apiserver
kube-scheduler
kube-controller-manager
etcd

Because in k3s:

👉 They run inside the single k3s process.

Check with:

ps aux | grep k3s

You’ll see everything bundled.

venkat@ubuntu-srelab:~$ ps aux | grep k3s
root         608 14.2 12.1 1836632 518032 ?      Ssl  10:33   6:25 /usr/local/bin/k3s server
root        1908  0.1  0.2 1239852 10392 ?       Sl   10:33   0:03 /var/lib/rancher/k3s/data/4a9584f4b72a328dc77a958636e91442257c1890aaa66f0508b3604bf676dbdd/bin/containerd-shim-runc-v2 -namespace k8s.io -id a26a2959a266c76dfed52156e52730993d1739e55a9e165511894594358f74c9 -address /run/k3s/containerd/containerd.sock
root        1967  0.0  0.2 1239852 10812 ?       Sl   10:33   0:02 /var/lib/rancher/k3s/data/4a9584f4b72a328dc77a958636e91442257c1890aaa66f0508b3604bf676dbdd/bin/containerd-shim-runc-v2 -namespace k8s.io -id 10293cbbe5451e5fa3b6c1c490946f961cb64d9fdc3821560510ec87b9628f40 -address /run/k3s/containerd/containerd.sock
root        2065  0.0  0.1 1239852 8548 ?        Sl   10:33   0:02 /var/lib/rancher/k3s/data/4a9584f4b72a328dc77a958636e91442257c1890aaa66f0508b3604bf676dbdd/bin/containerd-shim-runc-v2 -namespace k8s.io -id d43d531ae9252bfb7da96a90a1f5f24a7f779cc29c55a033ea615c1937508d23 -address /run/k3s/containerd/containerd.sock
root        2090  0.0  0.2 1239852 10496 ?       Sl   10:33   0:02 /var/lib/rancher/k3s/data/4a9584f4b72a328dc77a958636e91442257c1890aaa66f0508b3604bf676dbdd/bin/containerd-shim-runc-v2 -namespace k8s.io -id 75d765f335f70188e1e8eab829dc13244e31b61f21a96e864c50feb01592c95f -address /run/k3s/containerd/containerd.sock
root        2341  0.0  0.2 1239852 8824 ?        Sl   10:33   0:02 /var/lib/rancher/k3s/data/4a9584f4b72a328dc77a958636e91442257c1890aaa66f0508b3604bf676dbdd/bin/containerd-shim-runc-v2 -namespace k8s.io -id 354e4346e932b2795741bcbdcb374847f71381630abfc6c4cb3380c40eb8d33a -address /run/k3s/containerd/containerd.sock
venkat      6725  0.0  0.0   9212  2432 pts/1    S+   11:18   0:00 grep --color=auto k3s
venkat@ubuntu-srelab:~$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:15:5d:01:07:03 brd ff:ff:ff:ff:ff:ff
    inet 172.19.16.156/20 brd 172.19.31.255 scope global dynamic noprefixroute eth0
       valid_lft 83585sec preferred_lft 83585sec
    inet6 fe80::1935:4859:47f7:5760/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
3: flannel.1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue state UNKNOWN group default
    link/ether 86:e6:99:46:f6:58 brd ff:ff:ff:ff:ff:ff
    inet 10.42.0.0/32 scope global flannel.1
       valid_lft forever preferred_lft forever
    inet6 fe80::84e6:99ff:fe46:f658/64 scope link
       valid_lft forever preferred_lft forever
4: cni0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue state UP group default qlen 1000
    link/ether b2:f0:b7:76:4a:c5 brd ff:ff:ff:ff:ff:ff
    inet 10.42.0.1/24 brd 10.42.0.255 scope global cni0
       valid_lft forever preferred_lft forever
    inet6 fe80::b0f0:b7ff:fe76:4ac5/64 scope link
       valid_lft forever preferred_lft forever
5: vethbd0a8ebf@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master cni0 state UP group default
    link/ether 52:ef:06:72:c3:53 brd ff:ff:ff:ff:ff:ff link-netns cni-b0e6a261-788d-14bb-1db1-cc897e4bf361
    inet6 fe80::50ef:6ff:fe72:c353/64 scope link
       valid_lft forever preferred_lft forever
6: veth39ce2e7e@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master cni0 state UP group default
    link/ether 6e:09:9e:cc:6e:cd brd ff:ff:ff:ff:ff:ff link-netns cni-0e67b8dd-1276-e8c7-ad65-f3283b49aa9a
    inet6 fe80::6c09:9eff:fecc:6ecd/64 scope link
       valid_lft forever preferred_lft forever
7: veth72d26cb0@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master cni0 state UP group default
    link/ether 56:ad:a0:85:e4:21 brd ff:ff:ff:ff:ff:ff link-netns cni-30dd987b-178d-a991-6e32-4ce46653f80b
    inet6 fe80::54ad:a0ff:fe85:e421/64 scope link
       valid_lft forever preferred_lft forever
8: veth07a65c99@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master cni0 state UP group default
    link/ether 7e:34:eb:20:f7:fb brd ff:ff:ff:ff:ff:ff link-netns cni-7c58fb2c-0391-72d0-9166-44bebfb42b60
    inet6 fe80::7c34:ebff:fe20:f7fb/64 scope link
       valid_lft forever preferred_lft forever
9: veth7fecc8a6@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master cni0 state UP group default
    link/ether 5e:02:f3:d7:f4:c2 brd ff:ff:ff:ff:ff:ff link-netns cni-41f47682-23f7-50c5-e5b7-0449893d1e26
    inet6 fe80::5c02:f3ff:fed7:f4c2/64 scope link
       valid_lft forever preferred_lft forever
venkat@ubuntu-srelab:~$

## 🧠 Architecture Summary (Your Current Lab)
Linux Host
  └── systemd
        └── k3s.service
              ├── API Server
              ├── Controller Manager
              ├── Scheduler
              ├── containerd
              ├── kubelet
              ├── flannel
              └── embedded datastore

Single binary. Full Kubernetes.

You’re not seeing:

kube-apiserver
kube-scheduler
kube-controller-manager
etcd

Because in K3s they are embedded inside the single k3s process.

### 🧠 Why You Don’t See Separate Processes

In standard Kubernetes (kubeadm setup), you would see:

kube-apiserver
kube-scheduler
kube-controller-manager
etcd

Each as a separate process or static pod.

But in k3s:

👉 All control plane components are compiled into one Go binary.

That binary internally starts:

API Server
Scheduler
Controller Manager
Cloud Controller
Embedded datastore
kubelet
containerd

So Linux only shows:
/usr/local/bin/k3s server

Everything is running as goroutines inside that process.

### 🧠 How to Prove API Server Is Running

Check port 6443:

sudo ss -lntp | grep 6443

You’ll see:

venkat@ubuntu-srelab:~$ sudo ss -lntp | grep 6443
LISTEN 0      4096               *:6443             *:*    users:(("k3s-server",pid=608,fd=12))
venkat@ubuntu-srelab:~$

That confirms:

👉 kube-apiserver is running inside k3s process.



### 🧠 What About etcd?

Important detail:

By default, single-node k3s does NOT use etcd.

It uses:

👉 SQLite (embedded datastore)

That’s why you don’t see etcd process.

Check datastore location:

sudo ls /var/lib/rancher/k3s/server/db/

You’ll likely see:
venkat@ubuntu-srelab:~$ sudo ls /var/lib/rancher/k3s/server/db/
etcd  state.db  state.db-shm  state.db-wal
venkat@ubuntu-srelab:~$


That is SQLite.

If you run k3s in HA mode (--cluster-init), then it runs embedded etcd.

### 🧠 Your Pod CIDR Observation

You saw:

podCIDR: 10.42.0.0/24

Earlier it was mentioned /16.

Here’s the subtle detail:

Cluster-wide Pod CIDR pool: 10.42.0.0/16

Per-node allocation: /24

Since you have only one node:

10.42.0.0/24

is allocated to that node.

That is correct behavior


### 🧠 Why containerd-shim Processes Are Visible

These processes:

containerd-shim-runc-v2

Represent running containers for:

CoreDNS
metrics-server
traefik
local-path-provisioner

Each pod → container → shim process.

That’s normal container runtime behavior.



## 🧠 Architecture Comparison
🔹 kubeadm (Traditional)
kube-apiserver (process)
kube-scheduler (process)
kube-controller-manager (process)
etcd (process)
kubelet (process)
containerd (process)
🔹 k3s
k3s (single process)
 ├── apiserver
 ├── scheduler
 ├── controller-manager
 ├── sqlite (default)
 ├── kubelet
 └── containerd

That’s why k3s is lightweight.

### 🔎 Want to See Internal Components?

Run:

sudo journalctl -u k3s | grep "Starting"

You’ll see log lines like:

Starting kube-apiserver
Starting kube-scheduler
Starting kube-controller-manager

They are there — just embedded.

## ### A️⃣ Inspect Kubernetes Networking (CNI + iptables)

Your cluster uses Flannel CNI, which is the default in K3s.

### Step A1 — Check network interfaces

Run:

ip a

You should now see something like:

cni0
flannel.1

Explanation:

Interface	Purpose
cni0	        Bridge connecting all pods
flannel.1	VXLAN overlay network
eth0	        Node network
lo	        Loopback

Pod traffic flow:

Pod → veth → cni0 → flannel → eth0 → other nodes

### Step A2 — Check pod network

Run:

kubectl get pods -A -o wide

venkat@ubuntu-srelab:~$ kubectl get pods -A -o wide
NAMESPACE     NAME                                      READY   STATUS      RESTARTS       AGE     IP           NODE            NOMINATED NODE   READINESS GATES
kube-system   coredns-695cbbfcb9-mm9nf                  1/1     Running     2 (110m ago)   6d17h   10.42.0.18   ubuntu-srelab   <none>           <none>
kube-system   helm-install-traefik-crd-wm886            0/1     Completed   0              6d17h   <none>       ubuntu-srelab   <none>           <none>
kube-system   helm-install-traefik-h7ps5                0/1     Completed   2              6d17h   <none>       ubuntu-srelab   <none>           <none>
kube-system   local-path-provisioner-546dfc6456-nr74b   1/1     Running     2 (110m ago)   6d17h   10.42.0.15   ubuntu-srelab   <none>           <none>
kube-system   metrics-server-c8774f4f4-4x2th            1/1     Running     2 (110m ago)   6d17h   10.42.0.17   ubuntu-srelab   <none>           <none>
kube-system   svclb-traefik-b1cc2035-774qs              2/2     Running     4 (110m ago)   6d17h   10.42.0.14   ubuntu-srelab   <none>           <none>
kube-system   traefik-55db578d67-qtkct                  1/1     Running     2 (110m ago)   6d17h   10.42.0.16   ubuntu-srelab   <none>           <none>
venkat@ubuntu-srelab:~$

You should see Pod IPs like:

10.42.0.x

This matches your Pod CIDR:

10.42.0.0/24

### Step A3 — Inspect iptables rules

Run:

sudo iptables -t nat -L -n | head -30
venkat@ubuntu-srelab:~$ sudo iptables -t nat -L -n | head -30
Chain PREROUTING (policy ACCEPT)
target     prot opt source               destination
KUBE-SERVICES  all  --  0.0.0.0/0            0.0.0.0/0            /* kubernetes service portals */
CNI-HOSTPORT-DNAT  all  --  0.0.0.0/0            0.0.0.0/0            ADDRTYPE match dst-type LOCAL

Chain INPUT (policy ACCEPT)
target     prot opt source               destination

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination
KUBE-SERVICES  all  --  0.0.0.0/0            0.0.0.0/0            /* kubernetes service portals */
CNI-HOSTPORT-DNAT  all  --  0.0.0.0/0            0.0.0.0/0            ADDRTYPE match dst-type LOCAL

Chain POSTROUTING (policy ACCEPT)
target     prot opt source               destination
CNI-HOSTPORT-MASQ  all  --  0.0.0.0/0            0.0.0.0/0            /* CNI portfwd requiring masquerade */
KUBE-POSTROUTING  all  --  0.0.0.0/0            0.0.0.0/0            /* kubernetes postrouting rules */
FLANNEL-POSTRTG  all  --  0.0.0.0/0            0.0.0.0/0            /* flanneld masq */

Chain CNI-DN-896cb4943d0b3a9896dc1 (1 references)
target     prot opt source               destination
CNI-HOSTPORT-SETMARK  tcp  --  10.42.0.0/24         0.0.0.0/0            tcp dpt:80
CNI-HOSTPORT-SETMARK  tcp  --  127.0.0.1            0.0.0.0/0            tcp dpt:80
DNAT       tcp  --  0.0.0.0/0            0.0.0.0/0            tcp dpt:80 to:10.42.0.14:80
CNI-HOSTPORT-SETMARK  tcp  --  10.42.0.0/24         0.0.0.0/0            tcp dpt:443
CNI-HOSTPORT-SETMARK  tcp  --  127.0.0.1            0.0.0.0/0            tcp dpt:443
DNAT       tcp  --  0.0.0.0/0            0.0.0.0/0            tcp dpt:443 to:10.42.0.14:443

Chain CNI-HOSTPORT-DNAT (2 references)
target     prot opt source               destination
venkat@ubuntu-srelab:~$


Important chains created by Kubernetes:

Chain	Purpose
KUBE-SERVICES	Service routing
KUBE-NODEPORTS	NodePort handling
KUBE-POSTROUTING	SNAT for pods
CNI-*	CNI networking

This is how kube-proxy implements services.

### B️⃣ Inspect Datastore (SQLite)

By default, k3s does NOT run etcd.

Check:

ls /var/lib/rancher/k3s/server/db/

You should see:

state.db

That is SQLite.

### Inspect database

Install sqlite tool:

sudo apt install sqlite3

Then:
sudo sqlite3 /var/lib/rancher/k3s/server/db/state.db
List tables:
.tables
You will see Kubernetes objects stored there.
Exit:
.quit

This replaces etcd in small clusters.

venkat@ubuntu-srelab:~$ sudo apt install sqlite3
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
Suggested packages:
  sqlite3-doc
The following NEW packages will be installed:
  sqlite3
0 upgraded, 1 newly installed, 0 to remove and 5 not upgraded.
Need to get 769 kB of archives.
After this operation, 1,874 kB of additional disk space will be used.
Get:1 http://archive.ubuntu.com/ubuntu jammy-updates/main amd64 sqlite3 amd64 3.37.2-2ubuntu0.5 [769 kB]
Fetched 769 kB in 3s (264 kB/s)
Selecting previously unselected package sqlite3.
(Reading database ... 216923 files and directories currently installed.)
Preparing to unpack .../sqlite3_3.37.2-2ubuntu0.5_amd64.deb ...
Unpacking sqlite3 (3.37.2-2ubuntu0.5) ...
Setting up sqlite3 (3.37.2-2ubuntu0.5) ...
Processing triggers for man-db (2.10.2-1) ...
venkat@ubuntu-srelab:~$ sudo sqlite3 /var/lib/rancher/k3s/server/db/state.db
SQLite version 3.37.2 2022-01-06 13:25:41
Enter ".help" for usage hints.
sqlite> .tables
kine
sqlite> .schema kine
CREATE TABLE kine
                        (
                                id INTEGER PRIMARY KEY AUTOINCREMENT,
                                name INTEGER,
                                created INTEGER,
                                deleted INTEGER,
                                create_revision INTEGER,
                                prev_revision INTEGER,
                                lease INTEGER,
                                value BLOB,
                                old_value BLOB
                        );
CREATE INDEX kine_name_index ON kine (name);
CREATE INDEX kine_name_id_index ON kine (name,id);
CREATE INDEX kine_id_deleted_index ON kine (id,deleted);
CREATE INDEX kine_prev_revision_index ON kine (prev_revision);
CREATE UNIQUE INDEX kine_name_prev_revision_uindex ON kine (name, prev_revision);
sqlite> SELECT name FROM kine LIMIT 20;
/bootstrap/8e6855c63c26
/registry/apiextensions.k8s.io/customresourcedefinitions/accesscontrolpolicies.hub.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/addons.k3s.cattle.io
/registry/apiextensions.k8s.io/customresourcedefinitions/aiservices.hub.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/apiauths.hub.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/apibundles.hub.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/apicatalogitems.hub.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/apiplans.hub.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/apiportalauths.hub.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/apiportals.hub.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/apiratelimits.hub.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/apis.hub.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/apiversions.hub.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/backendtlspolicies.gateway.networking.k8s.io
/registry/apiextensions.k8s.io/customresourcedefinitions/etcdsnapshotfiles.k3s.cattle.io
/registry/apiextensions.k8s.io/customresourcedefinitions/gatewayclasses.gateway.networking.k8s.io
/registry/apiextensions.k8s.io/customresourcedefinitions/gateways.gateway.networking.k8s.io
/registry/apiextensions.k8s.io/customresourcedefinitions/grpcroutes.gateway.networking.k8s.io
/registry/apiextensions.k8s.io/customresourcedefinitions/helmchartconfigs.helm.cattle.io
/registry/apiextensions.k8s.io/customresourcedefinitions/helmcharts.helm.cattle.io
sqlite> SELECT name FROM kine LIMIT 30;
/bootstrap/8e6855c63c26
/registry/apiextensions.k8s.io/customresourcedefinitions/accesscontrolpolicies.hub.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/addons.k3s.cattle.io
/registry/apiextensions.k8s.io/customresourcedefinitions/aiservices.hub.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/apiauths.hub.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/apibundles.hub.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/apicatalogitems.hub.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/apiplans.hub.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/apiportalauths.hub.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/apiportals.hub.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/apiratelimits.hub.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/apis.hub.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/apiversions.hub.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/backendtlspolicies.gateway.networking.k8s.io
/registry/apiextensions.k8s.io/customresourcedefinitions/etcdsnapshotfiles.k3s.cattle.io
/registry/apiextensions.k8s.io/customresourcedefinitions/gatewayclasses.gateway.networking.k8s.io
/registry/apiextensions.k8s.io/customresourcedefinitions/gateways.gateway.networking.k8s.io
/registry/apiextensions.k8s.io/customresourcedefinitions/grpcroutes.gateway.networking.k8s.io
/registry/apiextensions.k8s.io/customresourcedefinitions/helmchartconfigs.helm.cattle.io
/registry/apiextensions.k8s.io/customresourcedefinitions/helmcharts.helm.cattle.io
/registry/apiextensions.k8s.io/customresourcedefinitions/httproutes.gateway.networking.k8s.io
/registry/apiextensions.k8s.io/customresourcedefinitions/ingressroutes.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/ingressroutetcps.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/ingressrouteudps.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/managedapplications.hub.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/managedsubscriptions.hub.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/middlewares.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/middlewaretcps.traefik.io
/registry/apiextensions.k8s.io/customresourcedefinitions/referencegrants.gateway.networking.k8s.io
/registry/apiextensions.k8s.io/customresourcedefinitions/serverstransports.traefik.io
sqlite> SELECT name FROM kine WHERE name LIKE '%coredns%';
/registry/clusterrolebindings/system:coredns
/registry/clusterroles/system:coredns
/registry/configmaps/kube-system/coredns
/registry/deployments/kube-system/coredns
/registry/events/kube-system/coredns-695cbbfcb9-mm9nf.1899b1f196684d3f
/registry/events/kube-system/coredns-695cbbfcb9-mm9nf.1899b1f196684d3f
/registry/events/kube-system/coredns-695cbbfcb9-mm9nf.189baf5382174574
/registry/events/kube-system/coredns-695cbbfcb9-mm9nf.189baf5382174574
/registry/events/kube-system/coredns-695cbbfcb9-mm9nf.189baf53826144d0
/registry/events/kube-system/coredns-695cbbfcb9-mm9nf.189baf53826144d0
/registry/events/kube-system/coredns-695cbbfcb9-mm9nf.189baf540019ac3c
/registry/events/kube-system/coredns-695cbbfcb9-mm9nf.189baf540019ac3c
/registry/events/kube-system/coredns-695cbbfcb9-mm9nf.189baf543a2e70ec
/registry/events/kube-system/coredns-695cbbfcb9-mm9nf.189baf543a2e70ec
/registry/events/kube-system/coredns-695cbbfcb9-mm9nf.189baf5444b407e8
/registry/events/kube-system/coredns-695cbbfcb9-mm9nf.189baf5444b407e8
/registry/events/kube-system/coredns-695cbbfcb9-mm9nf.189baf5452efeca0
/registry/events/kube-system/coredns-695cbbfcb9-mm9nf.189baf5452efeca0
/registry/events/kube-system/coredns.189baf547368119c
/registry/events/kube-system/coredns.189baf547368119c
/registry/events/kube-system/coredns.189baf54ac1e97cc
/registry/events/kube-system/coredns.189baf54ac1e97cc
/registry/k3s.cattle.io/addons/kube-system/coredns
/registry/pods/kube-system/coredns-695cbbfcb9-mm9nf
/registry/replicasets/kube-system/coredns-695cbbfcb9
/registry/serviceaccounts/kube-system/coredns
sqlite>
sqlite> .quit
venkat@ubuntu-srelab:~$

🧠 What You Just Saw (Very Important)

Normal Kubernetes:

kube-apiserver
        ↓
etcd
        ↓
/registry/pods
/registry/services

Your cluster:

k3s API server
        ↓
kine layer
        ↓
SQLite database
        ↓
state.db

So Kubernetes still believes it is talking to etcd.

But actually it is SQLite.


### 🚀 Next Step (Networking Deep Dive)

Now we move back to Step A networking inspection, which is one of the most important skills for debugging Kubernetes.

Run these commands and paste the output:

ip a | grep flannel -A2
ip a | grep cni -A2
kubectl get pods -A -o wide
sudo iptables -t nat -L -n | head -40

Then I will show you:

• how pod networking actually works
• how services route traffic
• how kube-proxy programs iptables

This is where most Kubernetes production debugging happens. 🔥
2️⃣ Why We Used -A2 with ip a

Command:

ip a

(from iproute2) prints network interfaces like this:

5: flannel.1: <BROADCAST,MULTICAST,UP>
    inet 10.42.0.0/32
    inet6 fe80::...

If we run only:

ip a | grep flannel

We would see only the first line:

5: flannel.1: <BROADCAST,MULTICAST,UP>

But we also want the IP address lines below it.

So we use:

grep flannel -A2

Output becomes:

5: flannel.1: <BROADCAST,MULTICAST,UP>
    inet 10.42.0.0/32
    inet6 fe80::...

That is why -A2 is used.

3️⃣ Other Useful grep Context Flags

These are extremely useful in SRE / troubleshooting.

Flag	Meaning	Example
-A	After lines	grep error -A5 logfile
-B	Before lines	grep error -B3 logfile
-C	Context (before + after)	grep error -C3 logfile

Example:

grep flannel -C2

Output:

previous line
flannel.1 interface
next line
4️⃣ Real Production Example

Example when debugging Kubernetes logs:

journalctl -u k3s | grep error -A10

This shows the error plus the next 10 lines, which usually contain the root cause.

5️⃣ Why SREs Use This Trick

Instead of reading thousands of lines, we quickly extract:

the relevant line

the surrounding context

Example debugging:

iptables rules
network interfaces
kubelet logs
container logs

✅ So in your command:

grep flannel -A2

means:

show flannel line + 2 lines after

If you want, I can also show you a very powerful Linux debugging trick most DevOps engineers miss:

grep -n
grep -r
grep -E
grep -v

These 4 options make troubleshooting 10× faster in production systems.