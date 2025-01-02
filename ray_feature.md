# Features and usage

This appliance comes with the [Ray framework](https://docs.ray.io/) installed and the [Ray Serve](https://docs.ray.io/en/latest/serve/index.html) model serving library for building inference APIs. With the Ray AI appliance you will be able to easily deploy model serving applications. The appliance also integrates with models from Hugging Face (a Hugging Face account and token may be required for some models).

## Contextualization

The contextualization parameters ([Context Section](https://docs.opennebula.io/stable/management_and_operations/references/template.html#template-context)) in the VM template controls several aspects of the service configuration:

### Ray Application

The Ray appliance includes a simple model serving application for testing purposes (see [config.rb here](https://github.com/OpenNebula/one-apps/blob/master/appliances/Ray/config.rb#L46). You can provide the application to deploy in Ray with the following parameters:

| Parameter                         | Default    | Description                                                                     |
| --------------------------------- | ---------- | ------------------------------------------------------------------------------- |
| ``ONEAPP_RAY_APPLICATION_URL``    | -          | URL to download the Python application                                          |
| ``ONEAPP_RAY_APPLICATION_FILE64`` | -          | Python application to be deployed in the RAY framework (base64 encoded).        |

### API endpoint

| Parameter                         | Default    | Description                                                                     |
| --------------------------------- | ---------- | ------------------------------------------------------------------------------- |
| ``ONEAPP_RAY_API_PORT``           | 8000       | Port number for the API endpoint.                                               |
| ``ONEAPP_RAY_API_ROUTE``          | "/chat"    | Route path for the REST API exposed by the RAY application.                     |

### Application Model

| Parameter                         | Default    | Description                                                                       
| --------------------------------- | ---------- | --------------------------------------------------------------------------------- |
| ``ONEAPP_RAY_MODEL_ID``           | meta-llama/Llama-3.2-1B-Instruct | Determines the AI model(s) to use for inference.            |
| ``ONEAPP_RAY_MODEL_TEMPERATURE``  | 0.1                              | Temperature parameter for model outputs, controlling the randomness of generated text. |
| ``ONEAPP_RAY_MODEL_TOKEN``  | -                              | Provides the authentication token required to access the specified AI model. |

### Configuration Files

You can provide the configuration file for the Serve application to have full control over the application configuration (check [Ray Serve documentation for a full description](https://docs.ray.io/en/latest/serve/production-guide/config.html)):
 
| Parameter                         | Default    | Description                                                                     |
| --------------------------------- | ---------- | ------------------------------------------------------------------------------- |
| ``ONEAPP_RAY_CONFIG_FILE64``      | -          | Serve application configuration file, base64 encoded.                           |                                               


# Using GPUs

By default, the appliance will configure itself to use all CPU and GPU resources available in the VM. However it is not configured with any GPU drivers. These drivers need to be installed if you are planning to use GPU for the Ray applications. You can add GPU cards to the VM using:

* PCI passthrough

* SR-IOV vGPUs

For some of this configurations you may need to download proprietary versions for the guest OS and configure the associated license. *Note*: when using NVIDIA cards make sure to select a profile that supports OpenCL and CUDA applications (e.g. Q-series vGPU types). When the application is deployed you should be able to see the serve application process using the vGPU:

```bash
root@ray-app-28245:~# nvidia-smi
Tue Dec 31 15:28:25 2024
+---------------------------------------------------------------------------------------+
| NVIDIA-SMI 535.216.01             Driver Version: 535.216.01   CUDA Version: 12.2     |
|-----------------------------------------+----------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |         Memory-Usage | GPU-Util  Compute M. |
|                                         |                      |               MIG M. |
|=========================================+======================+======================|
|   0  NVIDIA A10-24Q                 On  | 00000000:01:01.0 Off |                    0 |
| N/A   N/A    P8              N/A /  N/A |   6259MiB / 24576MiB |      0%      Default |
|                                         |                      |             Disabled |
+-----------------------------------------+----------------------+----------------------+

+---------------------------------------------------------------------------------------+
| Processes:                                                                            |
|  GPU   GI   CI        PID   Type   Process name                            GPU Memory |
|        ID   ID                                                             Usage      |
|=======================================================================================|
|    0   N/A  N/A      2286      C   ray::ServeReplica:app1:ChatBot             6257MiB |
+---------------------------------------------------------------------------------------+
```

