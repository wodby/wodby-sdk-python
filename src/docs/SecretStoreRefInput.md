# SecretStoreRefInput

A key in the app environment's secret store for an environment variable to read its value from. The variable is available at runtime only.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **str** | Which secret store of the environment&#39;s integration to read, such as secrets-manager or parameter-store. Required when the integration has more than one. | [optional] 
**key** | **str** | The secret, parameter or 1Password item to read. | 
**var_property** | **str** | One property of a structured value, such as a JSON field or a 1Password item field. | [optional] 

## Example

```python
from wodby.models.secret_store_ref_input import SecretStoreRefInput

# TODO update the JSON string below
json = "{}"
# create an instance of SecretStoreRefInput from a JSON string
secret_store_ref_input_instance = SecretStoreRefInput.from_json(json)
# print the JSON string representation of the object
print(SecretStoreRefInput.to_json())

# convert the object into a dict
secret_store_ref_input_dict = secret_store_ref_input_instance.to_dict()
# create an instance of SecretStoreRefInput from a dict
secret_store_ref_input_from_dict = SecretStoreRefInput.from_dict(secret_store_ref_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


