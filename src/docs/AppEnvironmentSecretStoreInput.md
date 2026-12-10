# AppEnvironmentSecretStoreInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**secret_store_integration_id** | **int** | Secret store integration ID. Set to zero to remove the secret store. | 

## Example

```python
from wodby.models.app_environment_secret_store_input import AppEnvironmentSecretStoreInput

# TODO update the JSON string below
json = "{}"
# create an instance of AppEnvironmentSecretStoreInput from a JSON string
app_environment_secret_store_input_instance = AppEnvironmentSecretStoreInput.from_json(json)
# print the JSON string representation of the object
print(AppEnvironmentSecretStoreInput.to_json())

# convert the object into a dict
app_environment_secret_store_input_dict = app_environment_secret_store_input_instance.to_dict()
# create an instance of AppEnvironmentSecretStoreInput from a dict
app_environment_secret_store_input_from_dict = AppEnvironmentSecretStoreInput.from_dict(app_environment_secret_store_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


