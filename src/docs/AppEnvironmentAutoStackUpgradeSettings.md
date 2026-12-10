# AppEnvironmentAutoStackUpgradeSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** |  | 
**upgrade_settings** | [**AppEnvironmentStackUpgradeSettings**](AppEnvironmentStackUpgradeSettings.md) |  | [optional] 
**time_window** | [**AutomationTimeWindow**](AutomationTimeWindow.md) |  | [optional] 
**rollout** | [**AppStackAutoUpgradeRollout**](AppStackAutoUpgradeRollout.md) |  | 
**max_deferral_days** | **int** | With the next_deployment rollout, how many days changes may wait for a deployment before the upgrade window deploys them. | 
**rebuild** | **bool** | Whether services whose build inputs changed are built before they are deployed. When false, they keep their last deployed image until their next build, unless the upgrade moved them to another runtime version. | 

## Example

```python
from wodby.models.app_environment_auto_stack_upgrade_settings import AppEnvironmentAutoStackUpgradeSettings

# TODO update the JSON string below
json = "{}"
# create an instance of AppEnvironmentAutoStackUpgradeSettings from a JSON string
app_environment_auto_stack_upgrade_settings_instance = AppEnvironmentAutoStackUpgradeSettings.from_json(json)
# print the JSON string representation of the object
print(AppEnvironmentAutoStackUpgradeSettings.to_json())

# convert the object into a dict
app_environment_auto_stack_upgrade_settings_dict = app_environment_auto_stack_upgrade_settings_instance.to_dict()
# create an instance of AppEnvironmentAutoStackUpgradeSettings from a dict
app_environment_auto_stack_upgrade_settings_from_dict = AppEnvironmentAutoStackUpgradeSettings.from_dict(app_environment_auto_stack_upgrade_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


