# AlertDestinationInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**org_id** | **int** |  | 
**kind** | **str** |  | 
**name** | **str** | A label for an email address. A member destination uses the member&#39;s name when it is empty. | [optional] 
**user_id** | **int** | The member, for kind MEMBER. | [optional] 
**email** | **str** | The address, for kind EMAIL. It receives a confirmation email. | [optional] 

## Example

```python
from wodby.models.alert_destination_input import AlertDestinationInput

# TODO update the JSON string below
json = "{}"
# create an instance of AlertDestinationInput from a JSON string
alert_destination_input_instance = AlertDestinationInput.from_json(json)
# print the JSON string representation of the object
print(AlertDestinationInput.to_json())

# convert the object into a dict
alert_destination_input_dict = alert_destination_input_instance.to_dict()
# create an instance of AlertDestinationInput from a dict
alert_destination_input_from_dict = AlertDestinationInput.from_dict(alert_destination_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


