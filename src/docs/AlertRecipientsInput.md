# AlertRecipientsInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**org_id** | **int** |  | 
**notification** | **str** |  | 
**scope** | **str** |  | 
**scope_id** | **int** | The uptime check&#39;s ID for scope UPTIME_CHECK. | [optional] 
**destination_ids** | **List[int]** | The destinations that receive the notification. An empty list removes the scope&#39;s own list. | 

## Example

```python
from wodby.models.alert_recipients_input import AlertRecipientsInput

# TODO update the JSON string below
json = "{}"
# create an instance of AlertRecipientsInput from a JSON string
alert_recipients_input_instance = AlertRecipientsInput.from_json(json)
# print the JSON string representation of the object
print(AlertRecipientsInput.to_json())

# convert the object into a dict
alert_recipients_input_dict = alert_recipients_input_instance.to_dict()
# create an instance of AlertRecipientsInput from a dict
alert_recipients_input_from_dict = AlertRecipientsInput.from_dict(alert_recipients_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


