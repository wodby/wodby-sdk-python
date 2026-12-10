# SecretStoreRef

The key in the app environment's secret store an environment variable reads its value from.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **str** |  | 
**key** | **str** |  | 
**var_property** | **str** |  | [optional] 

## Example

```python
from wodby.models.secret_store_ref import SecretStoreRef

# TODO update the JSON string below
json = "{}"
# create an instance of SecretStoreRef from a JSON string
secret_store_ref_instance = SecretStoreRef.from_json(json)
# print the JSON string representation of the object
print(SecretStoreRef.to_json())

# convert the object into a dict
secret_store_ref_dict = secret_store_ref_instance.to_dict()
# create an instance of SecretStoreRef from a dict
secret_store_ref_from_dict = SecretStoreRef.from_dict(secret_store_ref_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


