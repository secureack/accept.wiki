# v1.0 - stable

Setup steps were created for Ubuntu 22.04, some commands may vary on alternative distributions

## Recommendations

For installs not using service increase maximum number of file descriptions
```
edit /etc/security/limits.conf

----------------------------
root soft nofile 65536
root hard nofile 65536
* soft nofile 65536
* hard nofile 65536
----------------------------

reboot - to apply changes
```

For installs using service include `LimitNOFILE` option in the service file

High volume environments require adjustment to optimize network performance
```
edit /etc/sysctl.conf

----------------------------
net.core.somaxconn = 1024
net.core.netdev_max_backlog = 5000
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.ipv4.tcp_wmem = 4096 12582912 16777216
net.ipv4.tcp_rmem = 4096 12582912 16777216
net.ipv4.tcp_max_syn_backlog = 8096
net.ipv4.tcp_slow_start_after_idle = 0
net.ipv4.tcp_tw_reuse = 1
net.ipv4.ip_local_port_range = 10240 65535
# If forward uses port 24224, reserve that port number for use as an ephemeral port.
# If another port, e.g., monitor_agent uses port 24220, add a comma-separated list of port numbers.
# net.ipv4.ip_local_reserved_ports = 24220,24224
net.ipv4.ip_local_reserved_ports = 24224
----------------------------

sysctl -p - to apply changes
```



## Step 1 - Install

```
sudo apt-get install python3 python3-pip python3-venv
wget https://github.com/secureack/accept/archive/refs/tags/v1.0.tar.gz
tar -xvf accept-1.0.tar.gz
cd accept-1.0
mkdir cache
python3 -m venv .venv
source .venv/bin/activate
pip3 install -r requirements.txt
for file in plugins/*; do
pip3 install -r $file/requirements.txt
done
```

## Step 2 - Config

```
mkdir config.d
```

Either create a new config file or move an existing config file from samples. Samples can be found within the samples directory that come with the v1.0 download

## Step 3 - Create Service

Create an enable the accept service file, ensure you replace `--config <config>` and `--pipeline <pipeline>` with your config path and pipeline name.

_Note - Pipeline name is just a name to identify the pipeline, its used to reference buffer files and should not be reused across multiple accept processes_

```
useradd accept
chown accept:accept -R ../accept-1.0
cat <<EOF > /etc/systemd/system/accept.service
[Unit]
Description=accept

[Service]
Type=simple
User=accept
Group=accept
LimitNOFILE=65536
WorkingDirectory=$DIR
ExecStart=$DIR/.venv/bin/python3 $DIR/run.py accept --config <config> --pipeline <pipeline>

[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload
systemctl enable accept
```

## Scaling

Main process is designed to minimise overheads by simply taking data sent and committing it to disk. Being single threaded the main process make use of a single CPU core, if the main process consistently sits at 100% usage then there is likely a CPU bottleneck. Apply horizontal scaling whereby multiple instances of the main process are placed behind a load balancer.

Pipeline processes are again single threaded but are designed to maximize the available CPU core to flush the buffer as fast as possible. Monitoring of the pipeline process should be done by checking the duration vs flush interval, if the duration exceeds the flush interval then you will likely see an increase cache files building. Apply vertical scaling by increasing the number of flush_threads permitted, you may need to increase the number of CPUs on the given instance to prevent a CPU bottleneck.