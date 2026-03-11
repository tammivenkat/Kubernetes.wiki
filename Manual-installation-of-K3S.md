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



