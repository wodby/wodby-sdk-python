# AppEnvironmentSecretStore


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**app_environment_id** | **int** |  | 
**secret_store_integration_id** | **int** | Secret store integration ID, or zero when the environment has none. | 

## Example

```python
from wodby.models.app_environment_secret_store import AppEnvironmentSecretStore

# TODO update the JSON string below
json = "{}"
# create an instance of AppEnvironmentSecretStore from a JSON string
app_environment_secret_store_instance = AppEnvironmentSecretStore.from_json(json)
# print the JSON string representation of the object
print(AppEnvironmentSecretStore.to_json())

# convert the object into a dict
app_environment_secret_store_dict = app_environment_secret_store_instance.to_dict()
# create an instance of AppEnvironmentSecretStore from a dict
app_environment_secret_store_from_dict = AppEnvironmentSecretStore.from_dict(app_environment_secret_store_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


