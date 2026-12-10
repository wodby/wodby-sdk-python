# UptimeCheckIncident


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**started_at** | **datetime** |  | 
**resolved_at** | **datetime** | When the domain answered again. Null while the outage goes on. | 
**paused_at** | **datetime** | Since when the domain is checked once an hour, because the outage has lasted 7 days. | 
**error_kind** | **str** | Why the check failed when the outage started, such as dns, connect, tls, timeout, server_error or unexpected_status. | 
**status_code** | **int** | The HTTP status the domain answered with when the outage started, if it answered. | 
**down_task_id** | **int** | The automatic task recorded when the outage started. Its log shows why the check failed. | 
**recovered_task_id** | **int** | The automatic task recorded when the domain came back. Null while the outage goes on. | 

## Example

```python
from wodby.models.uptime_check_incident import UptimeCheckIncident

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeCheckIncident from a JSON string
uptime_check_incident_instance = UptimeCheckIncident.from_json(json)
# print the JSON string representation of the object
print(UptimeCheckIncident.to_json())

# convert the object into a dict
uptime_check_incident_dict = uptime_check_incident_instance.to_dict()
# create an instance of UptimeCheckIncident from a dict
uptime_check_incident_from_dict = UptimeCheckIncident.from_dict(uptime_check_incident_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


