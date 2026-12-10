# NewAppEnvironmentInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**execution_mode** | **str** |  | [optional] [default to 'standard']
**workspace** | [**NewWorkspaceInput**](NewWorkspaceInput.md) |  | [optional] 
**app_id** | **int** |  | 
**environment_name** | **str** |  | 
**environment_title** | **str** | Defaults to environmentName when omitted. | [optional] 
**environment_type** | **str** |  | 
**domain** | **str** | Defaults to environmentName.appName.orgDomain when omitted. | [optional] 
**stack_rev_id** | **int** |  | 
**services** | [**List[NewAppServiceInput]**](NewAppServiceInput.md) | Defaults to the stack revision&#39;s service defaults when omitted. | [optional] 
**service_overrides** | [**List[NewAppServiceOverrideInput]**](NewAppServiceOverrideInput.md) | Changes to the stack revision&#39;s service defaults. Use it instead of services to set only what differs, such as the repository of a workspace. Not allowed with services. | [optional] 
**cluster_id** | **int** |  | [optional] 
**ci_integration_id** | **int** |  | [optional] 
**registry_integration_id** | **int** |  | [optional] 
**secret_store_integration_id** | **int** |  | [optional] 
**defer_initial_deployment** | **bool** |  | [optional] [default to False]
**settings** | [**AppEnvironmentSettingsInput**](AppEnvironmentSettingsInput.md) |  | [optional] 
**access** | [**NewAppEnvironmentAccessInput**](NewAppEnvironmentAccessInput.md) |  | [optional] 
**basic_auth** | **bool** | Protect the whole new environment with basic auth, by default with the username wodby and a generated password revealed in Wodby. Cannot be combined with access (Private App Access). | [optional] 
**basic_auth_username** | **str** | Username of the environment&#39;s basic auth. Requires basicAuth. Defaults to wodby. | [optional] 
**basic_auth_password** | **str** | Password of the environment&#39;s basic auth. Requires basicAuth. Omit to let Wodby generate one. | [optional] 

## Example

```python
from wodby.models.new_app_environment_input import NewAppEnvironmentInput

# TODO update the JSON string below
json = "{}"
# create an instance of NewAppEnvironmentInput from a JSON string
new_app_environment_input_instance = NewAppEnvironmentInput.from_json(json)
# print the JSON string representation of the object
print(NewAppEnvironmentInput.to_json())

# convert the object into a dict
new_app_environment_input_dict = new_app_environment_input_instance.to_dict()
# create an instance of NewAppEnvironmentInput from a dict
new_app_environment_input_from_dict = NewAppEnvironmentInput.from_dict(new_app_environment_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


