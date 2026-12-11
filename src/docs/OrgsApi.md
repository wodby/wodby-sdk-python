# wodby.OrgsApi

All URIs are relative to */v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_alert_destination**](OrgsApi.md#create_alert_destination) | **POST** /alert-destinations | Create alert destination
[**delete_alert_destination**](OrgsApi.md#delete_alert_destination) | **DELETE** /alert-destinations/{id} | Delete alert destination
[**export_org_usage_csv**](OrgsApi.md#export_org_usage_csv) | **GET** /orgs/{id}/usage/csv | Export org usage by project as CSV
[**get_alert_recipients**](OrgsApi.md#get_alert_recipients) | **GET** /alert-recipients | Get alert recipients
[**get_org**](OrgsApi.md#get_org) | **GET** /orgs/{id} | Get org
[**get_org_subscription**](OrgsApi.md#get_org_subscription) | **GET** /orgs/{id}/subscription | Get org subscription
[**get_org_usage**](OrgsApi.md#get_org_usage) | **GET** /orgs/{id}/usage | Get org usage by project
[**list_alert_destinations**](OrgsApi.md#list_alert_destinations) | **GET** /alert-destinations | List alert destinations
[**list_org_usage_periods**](OrgsApi.md#list_org_usage_periods) | **GET** /orgs/{id}/usage/periods | List org usage periods
[**list_orgs**](OrgsApi.md#list_orgs) | **GET** /orgs | List orgs
[**preflight_app_service_capacity**](OrgsApi.md#preflight_app_service_capacity) | **POST** /orgs/{id}/actions/preflight-app-service-capacity | Preflight app-service capacity
[**resend_alert_destination_confirmation**](OrgsApi.md#resend_alert_destination_confirmation) | **POST** /alert-destinations/{id}/actions/resend-confirmation | Resend alert destination confirmation
[**set_alert_recipients**](OrgsApi.md#set_alert_recipients) | **PUT** /alert-recipients | Set alert recipients
[**update_org**](OrgsApi.md#update_org) | **PUT** /orgs/{id} | Update org
[**update_org_settings**](OrgsApi.md#update_org_settings) | **PUT** /orgs/{id}/settings | Update organization settings


# **create_alert_destination**
> AlertDestination create_alert_destination(alert_destination_input)

Create alert destination

Adds a member or an email address to the organization's alert destinations, up to 20. An email address receives a confirmation email and gets no alert until its owner confirms it. Organization owners and admins only.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.alert_destination import AlertDestination
from wodby.models.alert_destination_input import AlertDestinationInput
from wodby.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /v1
# See configuration.py for a list of all supported configuration parameters.
configuration = wodby.Configuration(
    host = "/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: apiKeyHeader
configuration.api_key['apiKeyHeader'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['apiKeyHeader'] = 'Bearer'

# Enter a context with an instance of the API client
with wodby.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wodby.OrgsApi(api_client)
    alert_destination_input = wodby.AlertDestinationInput() # AlertDestinationInput | 

    try:
        # Create alert destination
        api_response = api_instance.create_alert_destination(alert_destination_input)
        print("The response of OrgsApi->create_alert_destination:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrgsApi->create_alert_destination: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **alert_destination_input** | [**AlertDestinationInput**](AlertDestinationInput.md)|  | 

### Return type

[**AlertDestination**](AlertDestination.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created destination |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_alert_destination**
> OperationResult delete_alert_destination(id)

Delete alert destination

Removes a destination from the organization and from every recipients list. A list left empty falls back to the wider one. Organization owners and admins only.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.operation_result import OperationResult
from wodby.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /v1
# See configuration.py for a list of all supported configuration parameters.
configuration = wodby.Configuration(
    host = "/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: apiKeyHeader
configuration.api_key['apiKeyHeader'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['apiKeyHeader'] = 'Bearer'

# Enter a context with an instance of the API client
with wodby.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wodby.OrgsApi(api_client)
    id = 56 # int | 

    try:
        # Delete alert destination
        api_response = api_instance.delete_alert_destination(id)
        print("The response of OrgsApi->delete_alert_destination:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrgsApi->delete_alert_destination: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**OperationResult**](OperationResult.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Deleted |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **export_org_usage_csv**
> str export_org_usage_csv(id, period_start=period_start)

Export org usage by project as CSV

Returns the usage report as CSV with one row per project and billing item and the columns period_start, period_end, project_id, project_name, project_title, item, quantity, unit, amount_usd, and invoice_share_usd, which is empty while the invoiced amount is unknown. Requires billing-view access to the organization.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /v1
# See configuration.py for a list of all supported configuration parameters.
configuration = wodby.Configuration(
    host = "/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: apiKeyHeader
configuration.api_key['apiKeyHeader'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['apiKeyHeader'] = 'Bearer'

# Enter a context with an instance of the API client
with wodby.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wodby.OrgsApi(api_client)
    id = 56 # int | 
    period_start = '2013-10-20T19:20:30+01:00' # datetime | Start of the billing period as listed by listOrgUsagePeriods. Defaults to the current period. (optional)

    try:
        # Export org usage by project as CSV
        api_response = api_instance.export_org_usage_csv(id, period_start=period_start)
        print("The response of OrgsApi->export_org_usage_csv:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrgsApi->export_org_usage_csv: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **period_start** | **datetime**| Start of the billing period as listed by listOrgUsagePeriods. Defaults to the current period. | [optional] 

### Return type

**str**

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/csv, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Usage per project as CSV |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_alert_recipients**
> AlertRecipients get_alert_recipients(notification, scope, org_id=org_id, scope_id=scope_id)

Get alert recipients

Returns who receives a notification in a scope, its own list, else the organization's, else the organization's owners and admins. Needs organization-wide view access, and view access to a domain's environment.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.alert_recipients import AlertRecipients
from wodby.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /v1
# See configuration.py for a list of all supported configuration parameters.
configuration = wodby.Configuration(
    host = "/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: apiKeyHeader
configuration.api_key['apiKeyHeader'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['apiKeyHeader'] = 'Bearer'

# Enter a context with an instance of the API client
with wodby.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wodby.OrgsApi(api_client)
    notification = 'notification_example' # str | 
    scope = 'scope_example' # str | 
    org_id = 56 # int | Optional for API-key requests; defaults to the API key's organization. If provided, it must match the key's organization. (optional)
    scope_id = 56 # int | The uptime check's ID for scope UPTIME_CHECK. (optional)

    try:
        # Get alert recipients
        api_response = api_instance.get_alert_recipients(notification, scope, org_id=org_id, scope_id=scope_id)
        print("The response of OrgsApi->get_alert_recipients:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrgsApi->get_alert_recipients: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **notification** | **str**|  | 
 **scope** | **str**|  | 
 **org_id** | **int**| Optional for API-key requests; defaults to the API key&#39;s organization. If provided, it must match the key&#39;s organization. | [optional] 
 **scope_id** | **int**| The uptime check&#39;s ID for scope UPTIME_CHECK. | [optional] 

### Return type

[**AlertRecipients**](AlertRecipients.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Recipients |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_org**
> Org get_org(id)

Get org

Returns the org identified by the request path.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.org import Org
from wodby.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /v1
# See configuration.py for a list of all supported configuration parameters.
configuration = wodby.Configuration(
    host = "/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: apiKeyHeader
configuration.api_key['apiKeyHeader'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['apiKeyHeader'] = 'Bearer'

# Enter a context with an instance of the API client
with wodby.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wodby.OrgsApi(api_client)
    id = 56 # int | 

    try:
        # Get org
        api_response = api_instance.get_org(id)
        print("The response of OrgsApi->get_org:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrgsApi->get_org: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**Org**](Org.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Org |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_org_subscription**
> OrgSubscriptionDetails get_org_subscription(id)

Get org subscription

Returns usage and pricing details for callers with billing-view access to the organization.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.org_subscription_details import OrgSubscriptionDetails
from wodby.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /v1
# See configuration.py for a list of all supported configuration parameters.
configuration = wodby.Configuration(
    host = "/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: apiKeyHeader
configuration.api_key['apiKeyHeader'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['apiKeyHeader'] = 'Bearer'

# Enter a context with an instance of the API client
with wodby.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wodby.OrgsApi(api_client)
    id = 56 # int | 

    try:
        # Get org subscription
        api_response = api_instance.get_org_subscription(id)
        print("The response of OrgsApi->get_org_subscription:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrgsApi->get_org_subscription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**OrgSubscriptionDetails**](OrgSubscriptionDetails.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Organization subscription details |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_org_usage**
> OrgUsageReport get_org_usage(id, period_start=period_start)

Get org usage by project

Returns the organization's usage per project and billing item in one billing period, for internal chargeback. Amounts are public list prices in USD before included usage and discounts, so they show each project's share of usage. For a past period whose invoices are final, invoiceShare splits what the invoices charged per item between projects in proportion to their amounts. Usage of organization-owned resources and usage without a project is reported in one row without a project ID. Requires billing-view access to the organization.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.org_usage_report import OrgUsageReport
from wodby.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /v1
# See configuration.py for a list of all supported configuration parameters.
configuration = wodby.Configuration(
    host = "/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: apiKeyHeader
configuration.api_key['apiKeyHeader'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['apiKeyHeader'] = 'Bearer'

# Enter a context with an instance of the API client
with wodby.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wodby.OrgsApi(api_client)
    id = 56 # int | 
    period_start = '2013-10-20T19:20:30+01:00' # datetime | Start of the billing period as listed by listOrgUsagePeriods. Defaults to the current period. (optional)

    try:
        # Get org usage by project
        api_response = api_instance.get_org_usage(id, period_start=period_start)
        print("The response of OrgsApi->get_org_usage:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrgsApi->get_org_usage: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **period_start** | **datetime**| Start of the billing period as listed by listOrgUsagePeriods. Defaults to the current period. | [optional] 

### Return type

[**OrgUsageReport**](OrgUsageReport.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Usage per project |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_alert_destinations**
> List[AlertDestination] list_alert_destinations(org_id=org_id)

List alert destinations

Returns the members and email addresses the organization can send alerts to, oldest first. Needs organization-wide view access.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.alert_destination import AlertDestination
from wodby.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /v1
# See configuration.py for a list of all supported configuration parameters.
configuration = wodby.Configuration(
    host = "/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: apiKeyHeader
configuration.api_key['apiKeyHeader'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['apiKeyHeader'] = 'Bearer'

# Enter a context with an instance of the API client
with wodby.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wodby.OrgsApi(api_client)
    org_id = 56 # int | Optional for API-key requests; defaults to the API key's organization. If provided, it must match the key's organization. (optional)

    try:
        # List alert destinations
        api_response = api_instance.list_alert_destinations(org_id=org_id)
        print("The response of OrgsApi->list_alert_destinations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrgsApi->list_alert_destinations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **org_id** | **int**| Optional for API-key requests; defaults to the API key&#39;s organization. If provided, it must match the key&#39;s organization. | [optional] 

### Return type

[**List[AlertDestination]**](AlertDestination.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Alert destinations |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_org_usage_periods**
> List[OrgUsagePeriod] list_org_usage_periods(id)

List org usage periods

Returns the billing periods available in the usage report, newest first, including the current period. Requires billing-view access to the organization.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.org_usage_period import OrgUsagePeriod
from wodby.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /v1
# See configuration.py for a list of all supported configuration parameters.
configuration = wodby.Configuration(
    host = "/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: apiKeyHeader
configuration.api_key['apiKeyHeader'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['apiKeyHeader'] = 'Bearer'

# Enter a context with an instance of the API client
with wodby.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wodby.OrgsApi(api_client)
    id = 56 # int | 

    try:
        # List org usage periods
        api_response = api_instance.list_org_usage_periods(id)
        print("The response of OrgsApi->list_org_usage_periods:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrgsApi->list_org_usage_periods: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**List[OrgUsagePeriod]**](OrgUsagePeriod.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Billing periods |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_orgs**
> List[Org] list_orgs()

List orgs

Returns orgs matching the request filters.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.org import Org
from wodby.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /v1
# See configuration.py for a list of all supported configuration parameters.
configuration = wodby.Configuration(
    host = "/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: apiKeyHeader
configuration.api_key['apiKeyHeader'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['apiKeyHeader'] = 'Bearer'

# Enter a context with an instance of the API client
with wodby.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wodby.OrgsApi(api_client)

    try:
        # List orgs
        api_response = api_instance.list_orgs()
        print("The response of OrgsApi->list_orgs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrgsApi->list_orgs: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**List[Org]**](Org.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of orgs |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **preflight_app_service_capacity**
> AppServiceCapacityPreflight preflight_app_service_capacity(id, app_service_capacity_preflight_request)

Preflight app-service capacity

Evaluates whether the organization can add the requested number of enabled app services under the backend's effective billing policy.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_service_capacity_preflight import AppServiceCapacityPreflight
from wodby.models.app_service_capacity_preflight_request import AppServiceCapacityPreflightRequest
from wodby.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /v1
# See configuration.py for a list of all supported configuration parameters.
configuration = wodby.Configuration(
    host = "/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: apiKeyHeader
configuration.api_key['apiKeyHeader'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['apiKeyHeader'] = 'Bearer'

# Enter a context with an instance of the API client
with wodby.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wodby.OrgsApi(api_client)
    id = 56 # int | 
    app_service_capacity_preflight_request = wodby.AppServiceCapacityPreflightRequest() # AppServiceCapacityPreflightRequest | 

    try:
        # Preflight app-service capacity
        api_response = api_instance.preflight_app_service_capacity(id, app_service_capacity_preflight_request)
        print("The response of OrgsApi->preflight_app_service_capacity:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrgsApi->preflight_app_service_capacity: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **app_service_capacity_preflight_request** | [**AppServiceCapacityPreflightRequest**](AppServiceCapacityPreflightRequest.md)|  | 

### Return type

[**AppServiceCapacityPreflight**](AppServiceCapacityPreflight.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Effective app-service capacity decision |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **resend_alert_destination_confirmation**
> AlertDestination resend_alert_destination_confirmation(id)

Resend alert destination confirmation

Sends an email destination a new confirmation link, at most once every 5 minutes, also after its owner stopped alerts. Organization owners and admins only.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.alert_destination import AlertDestination
from wodby.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /v1
# See configuration.py for a list of all supported configuration parameters.
configuration = wodby.Configuration(
    host = "/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: apiKeyHeader
configuration.api_key['apiKeyHeader'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['apiKeyHeader'] = 'Bearer'

# Enter a context with an instance of the API client
with wodby.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wodby.OrgsApi(api_client)
    id = 56 # int | 

    try:
        # Resend alert destination confirmation
        api_response = api_instance.resend_alert_destination_confirmation(id)
        print("The response of OrgsApi->resend_alert_destination_confirmation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrgsApi->resend_alert_destination_confirmation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**AlertDestination**](AlertDestination.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Destination |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_alert_recipients**
> AlertRecipients set_alert_recipients(alert_recipients_input)

Set alert recipients

Sets who receives a notification in a scope. An empty list removes the scope's own list, so the wider one applies again. The organization's list needs an owner or admin; a domain's list needs permission to change its environment.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.alert_recipients import AlertRecipients
from wodby.models.alert_recipients_input import AlertRecipientsInput
from wodby.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /v1
# See configuration.py for a list of all supported configuration parameters.
configuration = wodby.Configuration(
    host = "/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: apiKeyHeader
configuration.api_key['apiKeyHeader'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['apiKeyHeader'] = 'Bearer'

# Enter a context with an instance of the API client
with wodby.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wodby.OrgsApi(api_client)
    alert_recipients_input = wodby.AlertRecipientsInput() # AlertRecipientsInput | 

    try:
        # Set alert recipients
        api_response = api_instance.set_alert_recipients(alert_recipients_input)
        print("The response of OrgsApi->set_alert_recipients:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrgsApi->set_alert_recipients: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **alert_recipients_input** | [**AlertRecipientsInput**](AlertRecipientsInput.md)|  | 

### Return type

[**AlertRecipients**](AlertRecipients.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Recipients |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_org**
> Org update_org(id, update_org_request)

Update org

Updates the org and returns the updated resource.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.org import Org
from wodby.models.update_org_request import UpdateOrgRequest
from wodby.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /v1
# See configuration.py for a list of all supported configuration parameters.
configuration = wodby.Configuration(
    host = "/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: apiKeyHeader
configuration.api_key['apiKeyHeader'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['apiKeyHeader'] = 'Bearer'

# Enter a context with an instance of the API client
with wodby.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wodby.OrgsApi(api_client)
    id = 56 # int | 
    update_org_request = wodby.UpdateOrgRequest() # UpdateOrgRequest | 

    try:
        # Update org
        api_response = api_instance.update_org(id, update_org_request)
        print("The response of OrgsApi->update_org:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrgsApi->update_org: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **update_org_request** | [**UpdateOrgRequest**](UpdateOrgRequest.md)|  | 

### Return type

[**Org**](Org.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Updated org |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_org_settings**
> Org update_org_settings(id, org_settings_input)

Update organization settings

Updates organization defaults and returns the organization. A new build image retention also applies to every app environment that still uses the previous organization value; environments with their own value keep it, and new environments inherit the new value.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.org import Org
from wodby.models.org_settings_input import OrgSettingsInput
from wodby.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /v1
# See configuration.py for a list of all supported configuration parameters.
configuration = wodby.Configuration(
    host = "/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: apiKeyHeader
configuration.api_key['apiKeyHeader'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['apiKeyHeader'] = 'Bearer'

# Enter a context with an instance of the API client
with wodby.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wodby.OrgsApi(api_client)
    id = 56 # int | 
    org_settings_input = wodby.OrgSettingsInput() # OrgSettingsInput | 

    try:
        # Update organization settings
        api_response = api_instance.update_org_settings(id, org_settings_input)
        print("The response of OrgsApi->update_org_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrgsApi->update_org_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **org_settings_input** | [**OrgSettingsInput**](OrgSettingsInput.md)|  | 

### Return type

[**Org**](Org.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Updated organization |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

