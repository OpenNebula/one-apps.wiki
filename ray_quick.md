# Quick Start

The Ray appliance comes with a built-in chat application, that can be easily deployed using a pre-trained model. In this example we will deploy serve this simple application:

1. Download the appliance from the marketplace
```bash
$ onemarketapp export 'Service Ray' Ray --datastore default
```

2. (Optional) Review and adjust the Ray VM template. For other applications you may need to adjust the VM capacity (`vCPU`, `MEMORY`...) or add GPU cards to serve the model.

3. Instantiate the template, you'll be asked for the model to use and temperature. Also you may need to input your HugingFace token. In this example we are using a simple `Qwen2.5-1.5B-Instruct` model, the associated ``CONTEXT`` and capacity attributes for the resulting VM is:

```bash
MEMORY="8192"
VCPU="4"
...
CONTEXT=[
  DISK_ID="1",
  ETH0_DNS="172.20.0.1",
  ...
  ONEAPP_RAY_API_PORT="8000",
  ONEAPP_RAY_CHATBOT_CPUS="4",
  ONEAPP_RAY_MODEL_ID="Qwen/Qwen2.5-1.5B-Instruct",
  ONEAPP_RAY_MODEL_TEMPERATURE="0.1",
  ONEAPP_RAY_MODEL_TOKEN="hf_rbmflxx*************",
  ...
  ]
```

_Note_: the allocated CPU's for the serve application is automatically derived from the available virtual CPUs

4. Wait for the serve application to be deployed, this may take several minutes as it needs to download the model and the required Python dependencies (e.g. Pytorch or FastAPI). You can check the ray and serve status login into the VM:
  * Login into the VM through SSH, for example:
```bash
$ onevm ssh 71
Warning: Permanently added '172.20.0.3' (ED25519) to the list of known hosts.
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 5.15.0-127-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Thu Jan  2 12:01:28 UTC 2025

  System load:  0.16               Processes:             130
  Usage of /:   10.5% of 96.73GB   Users logged in:       0
  Memory usage: 89%                IPv4 address for eth0: 172.20.0.3
  Swap usage:   0%


Expanded Security Maintenance for Applications is not enabled.

8 updates can be applied immediately.
To see these additional updates run: apt list --upgradable

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status
   ___   _ __    ___
  / _ \ | '_ \  / _ \   OpenNebula Service Appliance
 | (_) || | | ||  __/
  \___/ |_| |_| \___|


 All set and ready to serve 8)
```
  * Check the status of the Ray _cluster_:
```bash
root@chatbot-71:~# ray status
======== Autoscaler status: 2025-01-02 12:01:36.792794 ========
Node status
---------------------------------------------------------------
Active:
 1 node_4980ccc4dd76317acd4a9bab9f72a2507387f3bb10902bebc91de186
Pending:
 (no pending nodes)
Recent failures:
 (no failures)

Resources
---------------------------------------------------------------
Usage:
 4.0/4.0 CPU
 0B/4.42GiB memory
 0B/2.21GiB object_store_memory

Demands:
 (no resource demands)
```
  * Finally, the application should be also running:

```
root@chatbot-71:~# serve status
proxies:
  4980ccc4dd76317acd4a9bab9f72a2507387f3bb10902bebc91de186: HEALTHY
applications:
  app1:
    status: RUNNING
    message: ''
    last_deployed_time_s: 1735817946.9661372
    deployments:
      ChatBot:
        status: HEALTHY
        status_trigger: CONFIG_UPDATE_COMPLETED
        replica_states:
          RUNNING: 1
        message: ''
target_capacity: null
```

5. You can now test the inference endpoint. If one-gate is enabled in your OpenNebula installation it should have been added to the VM information (if not you can use the VM IP and 8000 port number):
```bash
$ onevm show 71 | grep RAY.*URL
ONEAPP_RAY_CHATBOT_URL="http://172.20.0.3:8000/chat"
```

There is a [simple client.py](https://github.com/OpenNebula/one-apps/blob/master/appliances/Ray/client.py) for testing the default application included in the appliance.

```bash
$python3 ./client.py http://172.20.0.3:8000/chat
Chat interface started. Type 'exit' to quit.
You: Hello
Server: Hello! How can I assist you today?
You: What is Cloud Computing?
Server: Cloud computing refers to the delivery of computing services over the internet, such as storage, servers, databases
```