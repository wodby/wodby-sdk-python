# UptimeCheckOverview


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**included** | **int** | How many domains the organization&#39;s checks can cover. Null means no limit. | 
**used** | **int** | How many of the organization&#39;s checks are on, in all of its projects. | 
**price_per_extra_domain** | **float** | The monthly price in USD of each check beyond the included ones. Null when the organization can&#39;t have more checks than included. | 
**checks** | [**List[UptimeCheck]**](UptimeCheck.md) |  | 

## Example

```python
from wodby.models.uptime_check_overview import UptimeCheckOverview

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeCheckOverview from a JSON string
uptime_check_overview_instance = UptimeCheckOverview.from_json(json)
# print the JSON string representation of the object
print(UptimeCheckOverview.to_json())

# convert the object into a dict
uptime_check_overview_dict = uptime_check_overview_instance.to_dict()
# create an instance of UptimeCheckOverview from a dict
uptime_check_overview_from_dict = UptimeCheckOverview.from_dict(uptime_check_overview_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


