# NewAppInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**execution_mode** | **str** |  | [optional] [default to 'standard']
**workspace** | [**NewWorkspaceInput**](NewWorkspaceInput.md) |  | [optional] 
**org_id** | **int** | Optional for API-key requests; defaults to the API key&#39;s organization. | [optional] 
**name** | **str** |  | 
**title** | **str** | Defaults to name when omitted. | [optional] 
**environment_name** | **str** | Required for the canonical app environment contract. | 
**environment_title** | **str** | Defaults to environmentName when omitted. | [optional] 
**environment_type** | **str** | Required for the canonical app environment contract. | 
**domain** | **str** | Defaults to environmentName.name.orgDomain. | [optional] 
**project_id** | **int** |  | [optional] 
**stack_rev_id** | **int** |  | 
**services** | [**List[NewAppServiceInput]**](NewAppServiceInput.md) | Defaults to the stack revision&#39;s service defaults when omitted. | [optional] 
**service_overrides** | [**List[NewAppServiceOverrideInput]**](NewAppServiceOverrideInput.md) | Changes to the stack revision&#39;s service defaults. Use it instead of services to set only what differs, such as the repository of a workspace. Not allowed with services. | [optional] 
**cluster_id** | **int** |  | [optional] 
**ci_integration_id** | **int** | Omit or use null to inherit the organization default, use 0 for the built-in CI service, or use an accessible CI integration ID. A project-owned integration must be shared with the app&#39;s project. | [optional] 
**registry_integration_id** | **int** | Omit or use null to inherit the organization default, use 0 for the built-in registry, or use an accessible registry integration ID. A project-owned integration must be shared with the app&#39;s project. | [optional] 
**secret_store_integration_id** | **int** | Omit, use null or 0 to keep all secrets in Wodby, or use an accessible secret store integration ID. A project-owned integration must be shared with the app&#39;s project. | [optional] 
**defer_initial_deployment** | **bool** | Defers the automatic initial build and deployment while preserving app environment initialization. Intended for automation that configures the environment before explicitly starting its first build. | [optional] [default to False]
**settings** | [**AppEnvironmentSettingsInput**](AppEnvironmentSettingsInput.md) |  | [optional] 
**access** | [**NewAppEnvironmentAccessInput**](NewAppEnvironmentAccessInput.md) |  | [optional] 
**basic_auth** | **bool** | Protect the whole new environment with basic auth, by default with the username wodby and a generated password revealed in Wodby. Cannot be combined with access (Private App Access). | [optional] 
**basic_auth_username** | **str** | Username of the environment&#39;s basic auth. Requires basicAuth. Defaults to wodby. | [optional] 
**basic_auth_password** | **str** | Password of the environment&#39;s basic auth. Requires basicAuth. Omit to let Wodby generate one. | [optional] 

## Example

```python
from wodby.models.new_app_input import NewAppInput

# TODO update the JSON string below
json = "{}"
# create an instance of NewAppInput from a JSON string
new_app_input_instance = NewAppInput.from_json(json)
# print the JSON string representation of the object
print(NewAppInput.to_json())

# convert the object into a dict
new_app_input_dict = new_app_input_instance.to_dict()
# create an instance of NewAppInput from a dict
new_app_input_from_dict = NewAppInput.from_dict(new_app_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


