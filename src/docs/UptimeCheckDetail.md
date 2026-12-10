# UptimeCheckDetail


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** |  | 
**path** | **str** | The path, optionally with a query, requested instead of the route&#39;s own path. Null requests the route&#39;s path. | [optional] 
**require_success** | **bool** | Whether only 2xx and 3xx answers count as up. Otherwise any answer below 500 does. | 
**state** | **str** | UNKNOWN until the domain has passed a check. PAUSED means the domain has been down for 7 days and is checked once an hour. | 
**inactive_reason** | **str** | Why the domain isn&#39;t checked right now, null while it is. When several apply, the one most directly in the customer&#39;s hands is given. | [optional] 
**resolved_at** | **datetime** | When the domain was first seen pointing somewhere. Checks start after this. | [optional] 
**last_checked_at** | **datetime** |  | [optional] 
**last_status_code** | **int** |  | [optional] 
**last_error_kind** | **str** |  | [optional] 
**last_response_ms** | **int** |  | [optional] 
**down_since** | **datetime** |  | [optional] 
**id** | **int** |  | 
**host** | **str** |  | 
**app_instance_id** | **int** |  | 
**route_id** | **int** | The domain&#39;s route to link to, the main or primary one, otherwise the one with the shortest path. | 
**uptime30d** | **float** | The percentage of the last 30 days the domain answered, counted from when it first resolved. Null until it has been checked. | [optional] 
**incidents30d** | **int** | How many outages started or continued in the last 30 days. | 
**incidents** | [**List[UptimeCheckIncident]**](UptimeCheckIncident.md) | The outages that started or continued in the last 30 days, newest first. | 

## Example

```python
from wodby.models.uptime_check_detail import UptimeCheckDetail

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeCheckDetail from a JSON string
uptime_check_detail_instance = UptimeCheckDetail.from_json(json)
# print the JSON string representation of the object
print(UptimeCheckDetail.to_json())

# convert the object into a dict
uptime_check_detail_dict = uptime_check_detail_instance.to_dict()
# create an instance of UptimeCheckDetail from a dict
uptime_check_detail_from_dict = UptimeCheckDetail.from_dict(uptime_check_detail_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


