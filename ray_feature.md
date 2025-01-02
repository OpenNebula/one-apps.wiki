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

### PCI-passthrough


### SR-IOV vGPUs

