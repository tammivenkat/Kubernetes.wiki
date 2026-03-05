### ### ### We’ll do a manual, verified installation of K3s, maintained by Rancher Labs.

We will:
Pin exact version
Download binary
Verify SHA256 checksum
Install manually
Create systemd service ourselves
Start and inspect deeply

✅ Step 1 — Decide Version (Pin It)
You previously ran:
v1.34.4+k3s1

We’ll install the same version for consistency.
Set version variable: VERSION="v1.34.4+k3s1"

✅ Step 2 — Download Binary
curl -LO https://github.com/k3s-io/k3s/releases/download/${VERSION}/k3s
✅ Step 3 — Download SHA256 Checksum
curl -LO https://github.com/k3s-io/k3s/releases/download/${VERSION}/sha256sum-amd64.txt
✅ Step 4 — Verify Integrity

Get expected checksum:

grep k3s sha256sum-amd64.txt

Now calculate local checksum: sha256sum k3s
⚠️ These two hashes MUST match exactly.

If they do → integrity verified.

Send me confirmation like:

Checksum matched ✅

Only then we proceed.

✅ Step 5 — Install Binary
chmod +x k3s
sudo mv k3s /usr/local/bin/

Verify:

k3s --version

You should see:

k3s version v1.34.4+k3s1

🚀 Step 6 — Create Systemd Service (Manual Way)

Now we create service file:

sudo vi /etc/systemd/system/k3s.service

Paste this:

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

Save and exit.

✅ Step 7 — Start Service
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

👉 Download + verify as normal user (venkat)
👉 Install + move to system paths + create service as root (sudo)

🧠 Principle: Least Privilege

Never do everything as root.

We divide into:

🟢 Normal User (venkat)

Safe to do:

curl -LO ...
sha256sum ...
grep ...
chmod +x k3s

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
As venkat:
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

In enterprise environments:

Binary downloaded by CI pipeline

Verified

Stored in artifact repository

Installed with privilege separation

You are now learning proper operational hygiene.

Go ahead and perform download + checksum as venkat.

Tell me if checksum matched. 🔥
