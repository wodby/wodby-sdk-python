# AlertRecipients


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**inherited** | **bool** | Whether the scope has no list of its own. Then the organization&#39;s list applies, and without one the organization&#39;s owners and admins. | 
**destinations** | [**List[AlertDestination]**](AlertDestination.md) | The destinations that receive the notification. Empty when the owners and admins receive it. | 

## Example

```python
from wodby.models.alert_recipients import AlertRecipients

# TODO update the JSON string below
json = "{}"
# create an instance of AlertRecipients from a JSON string
alert_recipients_instance = AlertRecipients.from_json(json)
# print the JSON string representation of the object
print(AlertRecipients.to_json())

# convert the object into a dict
alert_recipients_dict = alert_recipients_instance.to_dict()
# create an instance of AlertRecipients from a dict
alert_recipients_from_dict = AlertRecipients.from_dict(alert_recipients_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


