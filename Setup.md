# v1.0

Setup steps were created for Ubuntu 22.04, some commands may vary on alternative distributions

## Step 1 - Install

```
sudo apt-get install python3 python3-pip python3-venv
wget https://github.com/secureack/accept/archive/refs/tags/v1.0.tar.gz
tar -xvf accept-1.0.tar.gz
cd accept-1.0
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
WorkingDirectory=$DIR
ExecStart=/usr/bin/python3 $DIR/run.py accept --config <config> --pipeline <pipeline>

[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload
systemctl enable accept
```