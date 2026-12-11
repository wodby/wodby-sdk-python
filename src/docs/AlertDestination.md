# AlertDestination


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**kind** | **str** |  | 
**name** | **str** | The member&#39;s name, or an optional label for an email address. | 
**user_id** | **int** | The member, for a MEMBER destination. | 
**email** | **str** | Where alerts go, the member&#39;s primary email address or the email destination&#39;s address. | 
**active** | **bool** | Whether alerts are sent to it, always for a member, and for an email address once confirmed and until it unsubscribes. | 
**confirmed_at** | **datetime** |  | 
**unsubscribed_at** | **datetime** |  | 
**confirmation_sent_at** | **datetime** | When the last confirmation email was sent. Another can be sent 5 minutes later. | 
**created_at** | **datetime** |  | 

## Example

```python
from wodby.models.alert_destination import AlertDestination

# TODO update the JSON string below
json = "{}"
# create an instance of AlertDestination from a JSON string
alert_destination_instance = AlertDestination.from_json(json)
# print the JSON string representation of the object
print(AlertDestination.to_json())

# convert the object into a dict
alert_destination_dict = alert_destination_instance.to_dict()
# create an instance of AlertDestination from a dict
alert_destination_from_dict = AlertDestination.from_dict(alert_destination_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


