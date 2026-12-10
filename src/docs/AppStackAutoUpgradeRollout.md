# AppStackAutoUpgradeRollout

When an automatic stack upgrade deploys the app services it changes. in_window deploys them right after the upgrade. next_deployment applies the upgrade without deploying; the environment's next deployment from a build deploys the changed stateless services, and services that keep data, or anything still waiting after maxDeferralDays, are deployed in the next upgrade window or by a manual deployment. Omitted in input keeps the current rollout.

## Enum

* `IN_WINDOW` (value: `'in_window'`)

* `NEXT_DEPLOYMENT` (value: `'next_deployment'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


