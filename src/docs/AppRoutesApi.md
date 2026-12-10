# wodby.AppRoutesApi

All URIs are relative to */v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**bulk_operate_app_routes**](AppRoutesApi.md#bulk_operate_app_routes) | **POST** /app-routes/actions/bulk | Enable, disable or delete app routes
[**create_app_route**](AppRoutesApi.md#create_app_route) | **POST** /app-routes | Create app route
[**delete_app_route**](AppRoutesApi.md#delete_app_route) | **DELETE** /app-routes/{id} | Delete app route
[**delete_app_route_setting**](AppRoutesApi.md#delete_app_route_setting) | **DELETE** /app-routes/{id}/settings/{name} | Delete app route setting
[**get_app_route**](AppRoutesApi.md#get_app_route) | **GET** /app-routes/{id} | Get app route
[**get_uptime_check**](AppRoutesApi.md#get_uptime_check) | **GET** /uptime-checks/{id} | Get an uptime check
[**list_app_environment_route_settings**](AppRoutesApi.md#list_app_environment_route_settings) | **GET** /app-environments/route-settings/{id} | List app environment default route settings
[**list_app_route_settings**](AppRoutesApi.md#list_app_route_settings) | **GET** /app-routes/{id}/settings | List app route settings
[**list_app_routes**](AppRoutesApi.md#list_app_routes) | **GET** /app-routes | List app routes
[**list_effective_app_route_settings**](AppRoutesApi.md#list_effective_app_route_settings) | **GET** /app-routes/{id}/effective-settings | List effective app route settings
[**list_uptime_checks**](AppRoutesApi.md#list_uptime_checks) | **GET** /uptime-checks | List uptime checks
[**replace_app_environment_route_settings**](AppRoutesApi.md#replace_app_environment_route_settings) | **PUT** /app-environments/route-settings/{id} | Replace app environment default route settings
[**replace_app_route_settings**](AppRoutesApi.md#replace_app_route_settings) | **PUT** /app-routes/{id}/settings | Replace app route settings
[**retry_app_route_certificate**](AppRoutesApi.md#retry_app_route_certificate) | **POST** /app-routes/{id}/actions/retry-certificate | Retry app route certificate
[**set_app_route_setting**](AppRoutesApi.md#set_app_route_setting) | **PUT** /app-routes/{id}/settings/{name} | Set app route setting
[**update_app_route**](AppRoutesApi.md#update_app_route) | **PUT** /app-routes/{id} | Update app route
[**update_app_route_uptime_check**](AppRoutesApi.md#update_app_route_uptime_check) | **PUT** /app-routes/{id}/uptime-check | Update the uptime check of a domain


# **bulk_operate_app_routes**
> OperationResult bulk_operate_app_routes(bulk_app_route_operation_input)

Enable, disable or delete app routes

Applies one operation to several routes of an app environment in one task.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.bulk_app_route_operation_input import BulkAppRouteOperationInput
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
    api_instance = wodby.AppRoutesApi(api_client)
    bulk_app_route_operation_input = wodby.BulkAppRouteOperationInput() # BulkAppRouteOperationInput | 

    try:
        # Enable, disable or delete app routes
        api_response = api_instance.bulk_operate_app_routes(bulk_app_route_operation_input)
        print("The response of AppRoutesApi->bulk_operate_app_routes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppRoutesApi->bulk_operate_app_routes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulk_app_route_operation_input** | [**BulkAppRouteOperationInput**](BulkAppRouteOperationInput.md)|  | 

### Return type

[**OperationResult**](OperationResult.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Route operation started |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_app_route**
> AppRoute create_app_route(new_app_route_input)

Create app route

Creates an app route and returns the created resource.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_route import AppRoute
from wodby.models.new_app_route_input import NewAppRouteInput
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
    api_instance = wodby.AppRoutesApi(api_client)
    new_app_route_input = wodby.NewAppRouteInput() # NewAppRouteInput | 

    try:
        # Create app route
        api_response = api_instance.create_app_route(new_app_route_input)
        print("The response of AppRoutesApi->create_app_route:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppRoutesApi->create_app_route: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **new_app_route_input** | [**NewAppRouteInput**](NewAppRouteInput.md)|  | 

### Return type

[**AppRoute**](AppRoute.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created app route |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_app_route**
> OperationResult delete_app_route(id)

Delete app route

Deletes a customer route and returns the operation result. Wodby-managed technical routes cannot be deleted; disable them instead.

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
    api_instance = wodby.AppRoutesApi(api_client)
    id = 56 # int | 

    try:
        # Delete app route
        api_response = api_instance.delete_app_route(id)
        print("The response of AppRoutesApi->delete_app_route:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppRoutesApi->delete_app_route: %s\n" % e)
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
**200** | Delete result |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_app_route_setting**
> OperationResult delete_app_route_setting(id, name)

Delete app route setting

Deletes a named app route setting and restores any applicable default.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_route_setting_name import AppRouteSettingName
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
    api_instance = wodby.AppRoutesApi(api_client)
    id = 56 # int | 
    name = wodby.AppRouteSettingName() # AppRouteSettingName | 

    try:
        # Delete app route setting
        api_response = api_instance.delete_app_route_setting(id, name)
        print("The response of AppRoutesApi->delete_app_route_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppRoutesApi->delete_app_route_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **name** | [**AppRouteSettingName**](.md)|  | 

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
**200** | Delete result |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_app_route**
> AppRoute get_app_route(id)

Get app route

Returns the app route identified by the request path.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_route import AppRoute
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
    api_instance = wodby.AppRoutesApi(api_client)
    id = 56 # int | 

    try:
        # Get app route
        api_response = api_instance.get_app_route(id)
        print("The response of AppRoutesApi->get_app_route:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppRoutesApi->get_app_route: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**AppRoute**](AppRoute.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | App route |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_uptime_check**
> UptimeCheckDetail get_uptime_check(id)

Get an uptime check

Returns one uptime check of a custom domain with its outages of the last 30 days, newest first. Like the list, it needs organization-wide view access, and the check's app environment must be one the caller can view. Change its settings through the update endpoint of its route.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.uptime_check_detail import UptimeCheckDetail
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
    api_instance = wodby.AppRoutesApi(api_client)
    id = 56 # int | 

    try:
        # Get an uptime check
        api_response = api_instance.get_uptime_check(id)
        print("The response of AppRoutesApi->get_uptime_check:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppRoutesApi->get_uptime_check: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**UptimeCheckDetail**](UptimeCheckDetail.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Uptime check |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_app_environment_route_settings**
> List[AppRouteSetting] list_app_environment_route_settings(id)

List app environment default route settings

Returns the app environment's default route settings. Every route inherits them unless it overrides them.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_route_setting import AppRouteSetting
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
    api_instance = wodby.AppRoutesApi(api_client)
    id = 56 # int | 

    try:
        # List app environment default route settings
        api_response = api_instance.list_app_environment_route_settings(id)
        print("The response of AppRoutesApi->list_app_environment_route_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppRoutesApi->list_app_environment_route_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**List[AppRouteSetting]**](AppRouteSetting.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Default route settings |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_app_route_settings**
> List[AppRouteSetting] list_app_route_settings(id)

List app route settings

Returns route-specific setting overrides. Inherited app-environment defaults are not included.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_route_setting import AppRouteSetting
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
    api_instance = wodby.AppRoutesApi(api_client)
    id = 56 # int | 

    try:
        # List app route settings
        api_response = api_instance.list_app_route_settings(id)
        print("The response of AppRoutesApi->list_app_route_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppRoutesApi->list_app_route_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**List[AppRouteSetting]**](AppRouteSetting.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of app route settings |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_app_routes**
> List[AppRoute] list_app_routes(app_instance_id)

List app routes

Returns app routes matching the request filters.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_route import AppRoute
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
    api_instance = wodby.AppRoutesApi(api_client)
    app_instance_id = 56 # int | 

    try:
        # List app routes
        api_response = api_instance.list_app_routes(app_instance_id)
        print("The response of AppRoutesApi->list_app_routes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppRoutesApi->list_app_routes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **app_instance_id** | **int**|  | 

### Return type

[**List[AppRoute]**](AppRoute.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of app routes |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_effective_app_route_settings**
> List[EffectiveAppRouteSetting] list_effective_app_route_settings(id)

List effective app route settings

Returns the resolved route settings together with whether each value came from the app defaults, active service manifest, or route override.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.effective_app_route_setting import EffectiveAppRouteSetting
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
    api_instance = wodby.AppRoutesApi(api_client)
    id = 56 # int | 

    try:
        # List effective app route settings
        api_response = api_instance.list_effective_app_route_settings(id)
        print("The response of AppRoutesApi->list_effective_app_route_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppRoutesApi->list_effective_app_route_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**List[EffectiveAppRouteSetting]**](EffectiveAppRouteSetting.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of effective app route settings |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_uptime_checks**
> UptimeCheckOverview list_uptime_checks(org_id=org_id, project_ids=project_ids)

List uptime checks

Returns the uptime checks of the custom domains in the app environments the caller can view, with the organization's usage of its included checks. Needs organization-wide view access, so members limited to some projects are refused.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.uptime_check_overview import UptimeCheckOverview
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
    api_instance = wodby.AppRoutesApi(api_client)
    org_id = 56 # int | Optional for API-key requests; defaults to the API key's organization. If provided, it must match the key's organization. (optional)
    project_ids = 'project_ids_example' # str | Comma-separated project ids (optional)

    try:
        # List uptime checks
        api_response = api_instance.list_uptime_checks(org_id=org_id, project_ids=project_ids)
        print("The response of AppRoutesApi->list_uptime_checks:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppRoutesApi->list_uptime_checks: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **org_id** | **int**| Optional for API-key requests; defaults to the API key&#39;s organization. If provided, it must match the key&#39;s organization. | [optional] 
 **project_ids** | **str**| Comma-separated project ids | [optional] 

### Return type

[**UptimeCheckOverview**](UptimeCheckOverview.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Uptime checks |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **replace_app_environment_route_settings**
> List[AppRouteSetting] replace_app_environment_route_settings(id, app_route_settings_input)

Replace app environment default route settings

Replaces all default route settings of the app environment. A setting left out is removed, so routes fall back to the service default. Returns the stored settings.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_route_setting import AppRouteSetting
from wodby.models.app_route_settings_input import AppRouteSettingsInput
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
    api_instance = wodby.AppRoutesApi(api_client)
    id = 56 # int | 
    app_route_settings_input = wodby.AppRouteSettingsInput() # AppRouteSettingsInput | 

    try:
        # Replace app environment default route settings
        api_response = api_instance.replace_app_environment_route_settings(id, app_route_settings_input)
        print("The response of AppRoutesApi->replace_app_environment_route_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppRoutesApi->replace_app_environment_route_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **app_route_settings_input** | [**AppRouteSettingsInput**](AppRouteSettingsInput.md)|  | 

### Return type

[**List[AppRouteSetting]**](AppRouteSetting.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Stored default route settings |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **replace_app_route_settings**
> List[AppRouteSetting] replace_app_route_settings(id, app_route_settings_input)

Replace app route settings

Replaces all setting overrides of the route. A setting left out is removed, so the route inherits the app environment or service default. Returns the stored overrides.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_route_setting import AppRouteSetting
from wodby.models.app_route_settings_input import AppRouteSettingsInput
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
    api_instance = wodby.AppRoutesApi(api_client)
    id = 56 # int | 
    app_route_settings_input = wodby.AppRouteSettingsInput() # AppRouteSettingsInput | 

    try:
        # Replace app route settings
        api_response = api_instance.replace_app_route_settings(id, app_route_settings_input)
        print("The response of AppRoutesApi->replace_app_route_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppRoutesApi->replace_app_route_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **app_route_settings_input** | [**AppRouteSettingsInput**](AppRouteSettingsInput.md)|  | 

### Return type

[**List[AppRouteSetting]**](AppRouteSetting.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Stored route setting overrides |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **retry_app_route_certificate**
> OperationResult retry_app_route_certificate(id)

Retry app route certificate

Starts certificate reconciliation again for a route whose managed certificate issuance failed or stalled.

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
    api_instance = wodby.AppRoutesApi(api_client)
    id = 56 # int | 

    try:
        # Retry app route certificate
        api_response = api_instance.retry_app_route_certificate(id)
        print("The response of AppRoutesApi->retry_app_route_certificate:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppRoutesApi->retry_app_route_certificate: %s\n" % e)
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
**200** | Certificate retry result |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_app_route_setting**
> AppRouteSetting set_app_route_setting(id, name, set_string_value_input)

Set app route setting

Creates or updates a named app route setting.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_route_setting import AppRouteSetting
from wodby.models.app_route_setting_name import AppRouteSettingName
from wodby.models.set_string_value_input import SetStringValueInput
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
    api_instance = wodby.AppRoutesApi(api_client)
    id = 56 # int | 
    name = wodby.AppRouteSettingName() # AppRouteSettingName | 
    set_string_value_input = wodby.SetStringValueInput() # SetStringValueInput | 

    try:
        # Set app route setting
        api_response = api_instance.set_app_route_setting(id, name, set_string_value_input)
        print("The response of AppRoutesApi->set_app_route_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppRoutesApi->set_app_route_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **name** | [**AppRouteSettingName**](.md)|  | 
 **set_string_value_input** | [**SetStringValueInput**](SetStringValueInput.md)|  | 

### Return type

[**AppRouteSetting**](AppRouteSetting.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Updated app route setting |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_app_route**
> AppRoute update_app_route(id, update_app_route_input)

Update app route

Updates the app route and returns the updated resource.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_route import AppRoute
from wodby.models.update_app_route_input import UpdateAppRouteInput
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
    api_instance = wodby.AppRoutesApi(api_client)
    id = 56 # int | 
    update_app_route_input = wodby.UpdateAppRouteInput() # UpdateAppRouteInput | 

    try:
        # Update app route
        api_response = api_instance.update_app_route(id, update_app_route_input)
        print("The response of AppRoutesApi->update_app_route:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppRoutesApi->update_app_route: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **update_app_route_input** | [**UpdateAppRouteInput**](UpdateAppRouteInput.md)|  | 

### Return type

[**AppRoute**](AppRoute.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Updated app route |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_app_route_uptime_check**
> AppRoute update_app_route_uptime_check(id, app_route_uptime_check_input)

Update the uptime check of a domain

Changes the uptime check of the route's domain. A domain has one check, so this applies to all of its routes, and omitted fields keep their value. Turning a check on requires a paid plan and one of the organization's included checks. Wodby-managed routes, wildcard domains and routes behind App Access have no uptime check.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_route import AppRoute
from wodby.models.app_route_uptime_check_input import AppRouteUptimeCheckInput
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
    api_instance = wodby.AppRoutesApi(api_client)
    id = 56 # int | 
    app_route_uptime_check_input = wodby.AppRouteUptimeCheckInput() # AppRouteUptimeCheckInput | 

    try:
        # Update the uptime check of a domain
        api_response = api_instance.update_app_route_uptime_check(id, app_route_uptime_check_input)
        print("The response of AppRoutesApi->update_app_route_uptime_check:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppRoutesApi->update_app_route_uptime_check: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **app_route_uptime_check_input** | [**AppRouteUptimeCheckInput**](AppRouteUptimeCheckInput.md)|  | 

### Return type

[**AppRoute**](AppRoute.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Updated app route |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

