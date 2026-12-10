# AppRouteUptimeCheckInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** | Switching a check on needs a paid plan and one of the organization&#39;s included checks. | [optional] 
**path** | **str** | A path, optionally with a query, to request instead of the route&#39;s own path. An empty string goes back to the route&#39;s path. | [optional] 
**require_success** | **bool** | Whether only 2xx and 3xx answers count as up. Otherwise any answer below 500 does. | [optional] 

## Example

```python
from wodby.models.app_route_uptime_check_input import AppRouteUptimeCheckInput

# TODO update the JSON string below
json = "{}"
# create an instance of AppRouteUptimeCheckInput from a JSON string
app_route_uptime_check_input_instance = AppRouteUptimeCheckInput.from_json(json)
# print the JSON string representation of the object
print(AppRouteUptimeCheckInput.to_json())

# convert the object into a dict
app_route_uptime_check_input_dict = app_route_uptime_check_input_instance.to_dict()
# create an instance of AppRouteUptimeCheckInput from a dict
app_route_uptime_check_input_from_dict = AppRouteUptimeCheckInput.from_dict(app_route_uptime_check_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


