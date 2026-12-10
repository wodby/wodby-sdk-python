# wodby.AppEnvironmentsApi

All URIs are relative to */v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**cleanup_app_environment_migration**](AppEnvironmentsApi.md#cleanup_app_environment_migration) | **POST** /app-environment-migrations/{id}/actions/cleanup | Clean up app environment migration
[**create_app_access**](AppEnvironmentsApi.md#create_app_access) | **POST** /app-environment-accesses/{id} | Create Private App Access
[**create_app_annotation**](AppEnvironmentsApi.md#create_app_annotation) | **POST** /app-annotations | Create app annotation
[**create_app_environment**](AppEnvironmentsApi.md#create_app_environment) | **POST** /app-environments | Create app environment
[**delete_app_access**](AppEnvironmentsApi.md#delete_app_access) | **DELETE** /app-accesses/{id} | Delete Private App Access
[**delete_app_annotation**](AppEnvironmentsApi.md#delete_app_annotation) | **DELETE** /app-annotations/{id} | Delete app annotation
[**delete_app_environment**](AppEnvironmentsApi.md#delete_app_environment) | **DELETE** /app-environments/{id} | Delete app environment
[**get_app_access**](AppEnvironmentsApi.md#get_app_access) | **GET** /app-accesses/{id} | Get Private App Access
[**get_app_annotation**](AppEnvironmentsApi.md#get_app_annotation) | **GET** /app-annotations/{id} | Get app annotation
[**get_app_environment**](AppEnvironmentsApi.md#get_app_environment) | **GET** /app-environments/{id} | Get app environment
[**get_app_environment_access**](AppEnvironmentsApi.md#get_app_environment_access) | **GET** /app-environment-accesses/{id} | Get app environment Private App Access
[**get_app_environment_by_name**](AppEnvironmentsApi.md#get_app_environment_by_name) | **GET** /app-environments/by-name/{appName}/{environmentName} | Get app environment by name
[**get_app_environment_cicd_settings**](AppEnvironmentsApi.md#get_app_environment_cicd_settings) | **GET** /app-environments/cicd-settings/{id} | Get app environment CI/CD settings
[**get_app_environment_migration**](AppEnvironmentsApi.md#get_app_environment_migration) | **GET** /app-environment-migrations/{id} | Get app environment migration
[**get_app_environment_secret_store**](AppEnvironmentsApi.md#get_app_environment_secret_store) | **GET** /app-environments/secret-store/{id} | Get app environment secret store
[**get_app_environment_stack_upgrade_changelog**](AppEnvironmentsApi.md#get_app_environment_stack_upgrade_changelog) | **GET** /app-environment-stack-upgrade-changelogs/{id} | Preview app environment stack upgrade
[**get_workspace_connection**](AppEnvironmentsApi.md#get_workspace_connection) | **GET** /workspaces/{id}/connection | Get workspace SSH connection
[**get_workspace_git_diff**](AppEnvironmentsApi.md#get_workspace_git_diff) | **GET** /workspaces/{id}/git-diff | Get workspace file diff
[**get_workspace_git_status**](AppEnvironmentsApi.md#get_workspace_git_status) | **GET** /workspaces/{id}/git-status | Get workspace Git status
[**list_app_access_cleanups**](AppEnvironmentsApi.md#list_app_access_cleanups) | **GET** /app-access-cleanups | List Private App Access cleanups
[**list_app_annotations**](AppEnvironmentsApi.md#list_app_annotations) | **GET** /app-annotations | List app annotations
[**list_app_environment_events**](AppEnvironmentsApi.md#list_app_environment_events) | **GET** /app-environments/events/{id} | List app environment events
[**list_app_environment_migrations**](AppEnvironmentsApi.md#list_app_environment_migrations) | **GET** /app-environment-migrations | List app environment migrations
[**list_app_environment_vulnerability_scans**](AppEnvironmentsApi.md#list_app_environment_vulnerability_scans) | **GET** /app-environment-vulnerability-scans/{id} | List app environment vulnerability scans
[**list_app_environments**](AppEnvironmentsApi.md#list_app_environments) | **GET** /app-environments | List app environments
[**migrate_app_environment**](AppEnvironmentsApi.md#migrate_app_environment) | **POST** /app-environments/{id}/actions/migrate | Migrate app environment to another cluster
[**pause_workspace**](AppEnvironmentsApi.md#pause_workspace) | **POST** /workspaces/{id}/actions/pause | Pause workspace
[**preflight_app_access**](AppEnvironmentsApi.md#preflight_app_access) | **POST** /app-accesses/actions/preflight | Preflight Private App Access
[**prepare_workspace**](AppEnvironmentsApi.md#prepare_workspace) | **POST** /workspaces/{id}/actions/prepare | Prepare workspace
[**pull_workspace**](AppEnvironmentsApi.md#pull_workspace) | **POST** /workspaces/{id}/actions/pull | Pull workspace
[**reconcile_app_environment_stack**](AppEnvironmentsApi.md#reconcile_app_environment_stack) | **POST** /app-environments/{id}/actions/reconcile-stack | Reconcile app environment stack
[**restart_workspace**](AppEnvironmentsApi.md#restart_workspace) | **POST** /workspaces/{id}/actions/restart | Restart workspace
[**resume_workspace**](AppEnvironmentsApi.md#resume_workspace) | **POST** /workspaces/{id}/actions/resume | Resume workspace
[**retry_app_access_cleanup**](AppEnvironmentsApi.md#retry_app_access_cleanup) | **POST** /app-access-cleanups/{id}/actions/retry | Retry Private App Access cleanup
[**rollback_app_environment_migration**](AppEnvironmentsApi.md#rollback_app_environment_migration) | **POST** /app-environment-migrations/{id}/actions/rollback | Roll back app environment migration
[**update_app_access**](AppEnvironmentsApi.md#update_app_access) | **PUT** /app-accesses/{id} | Update Private App Access
[**update_app_annotation**](AppEnvironmentsApi.md#update_app_annotation) | **PUT** /app-annotations/{id} | Update app annotation
[**update_app_environment**](AppEnvironmentsApi.md#update_app_environment) | **PUT** /app-environments/{id} | Update app environment
[**update_app_environment_cicd_settings**](AppEnvironmentsApi.md#update_app_environment_cicd_settings) | **PUT** /app-environments/cicd-settings/{id} | Update app environment CI/CD settings
[**update_app_environment_maintenance_mode**](AppEnvironmentsApi.md#update_app_environment_maintenance_mode) | **PUT** /app-environments/{id}/actions/maintenance-mode | Update app environment maintenance mode
[**update_app_environment_secret_store**](AppEnvironmentsApi.md#update_app_environment_secret_store) | **PUT** /app-environments/secret-store/{id} | Update app environment secret store
[**update_app_environment_settings**](AppEnvironmentsApi.md#update_app_environment_settings) | **PUT** /app-environments/settings/{id} | Update app environment settings
[**upgrade_app_environment_stack**](AppEnvironmentsApi.md#upgrade_app_environment_stack) | **POST** /app-environments/{id}/actions/upgrade-stack | Upgrade app environment stack
[**workspace_eligibility**](AppEnvironmentsApi.md#workspace_eligibility) | **POST** /workspace-eligibility | Check workspace service eligibility


# **cleanup_app_environment_migration**
> AppEnvironmentMigrationOperationResult cleanup_app_environment_migration(id)

Clean up app environment migration

Removes the app environment's retained resources from the source cluster after a completed migration. The migration can no longer be rolled back afterwards.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_environment_migration_operation_result import AppEnvironmentMigrationOperationResult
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 

    try:
        # Clean up app environment migration
        api_response = api_instance.cleanup_app_environment_migration(id)
        print("The response of AppEnvironmentsApi->cleanup_app_environment_migration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->cleanup_app_environment_migration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**AppEnvironmentMigrationOperationResult**](AppEnvironmentMigrationOperationResult.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Cleanup started |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_app_access**
> AppAccessOperationResult create_app_access(id, new_app_access_input)

Create Private App Access

Creates Private App Access for the app environment identified by the path. An active paid subscription is required.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_access_operation_result import AppAccessOperationResult
from wodby.models.new_app_access_input import NewAppAccessInput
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 
    new_app_access_input = wodby.NewAppAccessInput() # NewAppAccessInput | 

    try:
        # Create Private App Access
        api_response = api_instance.create_app_access(id, new_app_access_input)
        print("The response of AppEnvironmentsApi->create_app_access:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->create_app_access: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **new_app_access_input** | [**NewAppAccessInput**](NewAppAccessInput.md)|  | 

### Return type

[**AppAccessOperationResult**](AppAccessOperationResult.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created Private App Access and provisioning task |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_app_annotation**
> AppAnnotation create_app_annotation(new_app_annotation_input)

Create app annotation

Adds an ingress annotation to the app environment, or to one of its services or routes.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_annotation import AppAnnotation
from wodby.models.new_app_annotation_input import NewAppAnnotationInput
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    new_app_annotation_input = wodby.NewAppAnnotationInput() # NewAppAnnotationInput | 

    try:
        # Create app annotation
        api_response = api_instance.create_app_annotation(new_app_annotation_input)
        print("The response of AppEnvironmentsApi->create_app_annotation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->create_app_annotation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **new_app_annotation_input** | [**NewAppAnnotationInput**](NewAppAnnotationInput.md)|  | 

### Return type

[**AppAnnotation**](AppAnnotation.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created app annotation |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_app_environment**
> AppEnvironment create_app_environment(new_app_environment_input)

Create app environment

Creates an app environment and returns the created resource.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_environment import AppEnvironment
from wodby.models.new_app_environment_input import NewAppEnvironmentInput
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    new_app_environment_input = wodby.NewAppEnvironmentInput() # NewAppEnvironmentInput | 

    try:
        # Create app environment
        api_response = api_instance.create_app_environment(new_app_environment_input)
        print("The response of AppEnvironmentsApi->create_app_environment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->create_app_environment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **new_app_environment_input** | [**NewAppEnvironmentInput**](NewAppEnvironmentInput.md)|  | 

### Return type

[**AppEnvironment**](AppEnvironment.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created app environment |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_app_access**
> OperationResult delete_app_access(id)

Delete Private App Access

Removes Private App Access and returns the cleanup task identifier.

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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 

    try:
        # Delete Private App Access
        api_response = api_instance.delete_app_access(id)
        print("The response of AppEnvironmentsApi->delete_app_access:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->delete_app_access: %s\n" % e)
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
**200** | Delete operation result |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_app_annotation**
> OperationResult delete_app_annotation(id)

Delete app annotation

Deletes an app annotation.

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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 

    try:
        # Delete app annotation
        api_response = api_instance.delete_app_annotation(id)
        print("The response of AppEnvironmentsApi->delete_app_annotation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->delete_app_annotation: %s\n" % e)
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
**200** | Deletion result |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_app_environment**
> OperationResult delete_app_environment(id, force=force)

Delete app environment

Deletes the app environment and returns the operation result.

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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 
    force = False # bool |  (optional) (default to False)

    try:
        # Delete app environment
        api_response = api_instance.delete_app_environment(id, force=force)
        print("The response of AppEnvironmentsApi->delete_app_environment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->delete_app_environment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **force** | **bool**|  | [optional] [default to False]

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

# **get_app_access**
> AppAccess get_app_access(id)

Get Private App Access

Returns one Private App Access configuration.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_access import AppAccess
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 

    try:
        # Get Private App Access
        api_response = api_instance.get_app_access(id)
        print("The response of AppEnvironmentsApi->get_app_access:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->get_app_access: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**AppAccess**](AppAccess.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Private App Access |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_app_annotation**
> AppAnnotation get_app_annotation(id)

Get app annotation

Returns one app annotation.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_annotation import AppAnnotation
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 

    try:
        # Get app annotation
        api_response = api_instance.get_app_annotation(id)
        print("The response of AppEnvironmentsApi->get_app_annotation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->get_app_annotation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**AppAnnotation**](AppAnnotation.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | App annotation |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_app_environment**
> AppEnvironment get_app_environment(id)

Get app environment

Returns the app environment identified by the request path, with the caller's permissions in it.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_environment import AppEnvironment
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 

    try:
        # Get app environment
        api_response = api_instance.get_app_environment(id)
        print("The response of AppEnvironmentsApi->get_app_environment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->get_app_environment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**AppEnvironment**](AppEnvironment.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | App environment |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_app_environment_access**
> AppAccess get_app_environment_access(id)

Get app environment Private App Access

Returns the Private App Access configuration of the app environment identified by the path.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_access import AppAccess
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 

    try:
        # Get app environment Private App Access
        api_response = api_instance.get_app_environment_access(id)
        print("The response of AppEnvironmentsApi->get_app_environment_access:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->get_app_environment_access: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**AppAccess**](AppAccess.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Private App Access configuration |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_app_environment_by_name**
> AppEnvironment get_app_environment_by_name(app_name, environment_name, org_id=org_id)

Get app environment by name

Returns the app environment identified by app and environment name, with the caller's permissions in it.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_environment import AppEnvironment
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    app_name = 'app_name_example' # str | 
    environment_name = 'environment_name_example' # str | 
    org_id = 56 # int | Optional for API-key requests; defaults to the API key's organization. If provided, it must match the key's organization. (optional)

    try:
        # Get app environment by name
        api_response = api_instance.get_app_environment_by_name(app_name, environment_name, org_id=org_id)
        print("The response of AppEnvironmentsApi->get_app_environment_by_name:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->get_app_environment_by_name: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **app_name** | **str**|  | 
 **environment_name** | **str**|  | 
 **org_id** | **int**| Optional for API-key requests; defaults to the API key&#39;s organization. If provided, it must match the key&#39;s organization. | [optional] 

### Return type

[**AppEnvironment**](AppEnvironment.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | App environment |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_app_environment_cicd_settings**
> AppEnvironmentCICDSettings get_app_environment_cicd_settings(id)

Get app environment CI/CD settings

Returns the CI and registry integrations used by future app environment builds. Integration ID 0 identifies the built-in Wodby service.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_environment_cicd_settings import AppEnvironmentCICDSettings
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 

    try:
        # Get app environment CI/CD settings
        api_response = api_instance.get_app_environment_cicd_settings(id)
        print("The response of AppEnvironmentsApi->get_app_environment_cicd_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->get_app_environment_cicd_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**AppEnvironmentCICDSettings**](AppEnvironmentCICDSettings.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | App environment CI/CD settings |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_app_environment_migration**
> AppEnvironmentMigration get_app_environment_migration(id)

Get app environment migration

Returns one cluster migration with the progress of each copied service.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_environment_migration import AppEnvironmentMigration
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 

    try:
        # Get app environment migration
        api_response = api_instance.get_app_environment_migration(id)
        print("The response of AppEnvironmentsApi->get_app_environment_migration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->get_app_environment_migration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**AppEnvironmentMigration**](AppEnvironmentMigration.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | App environment migration |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_app_environment_secret_store**
> AppEnvironmentSecretStore get_app_environment_secret_store(id)

Get app environment secret store

Returns the secret store integration the app environment reads its external secrets from. Integration ID 0 means it has none and Wodby keeps all of its secrets.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_environment_secret_store import AppEnvironmentSecretStore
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 

    try:
        # Get app environment secret store
        api_response = api_instance.get_app_environment_secret_store(id)
        print("The response of AppEnvironmentsApi->get_app_environment_secret_store:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->get_app_environment_secret_store: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**AppEnvironmentSecretStore**](AppEnvironmentSecretStore.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | App environment secret store |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_app_environment_stack_upgrade_changelog**
> AppEnvironmentStackUpgradeChangelog get_app_environment_stack_upgrade_changelog(id)

Preview app environment stack upgrade

Returns the stack and service revision changes that an app environment stack upgrade would apply.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_environment_stack_upgrade_changelog import AppEnvironmentStackUpgradeChangelog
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 

    try:
        # Preview app environment stack upgrade
        api_response = api_instance.get_app_environment_stack_upgrade_changelog(id)
        print("The response of AppEnvironmentsApi->get_app_environment_stack_upgrade_changelog:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->get_app_environment_stack_upgrade_changelog: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**AppEnvironmentStackUpgradeChangelog**](AppEnvironmentStackUpgradeChangelog.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Stack upgrade changelog |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_workspace_connection**
> WorkspaceConnection get_workspace_connection(id)

Get workspace SSH connection

Return the owner-only SSH endpoint, readiness and stable host fingerprint.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.workspace_connection import WorkspaceConnection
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 

    try:
        # Get workspace SSH connection
        api_response = api_instance.get_workspace_connection(id)
        print("The response of AppEnvironmentsApi->get_workspace_connection:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->get_workspace_connection: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**WorkspaceConnection**](WorkspaceConnection.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Owner SSH connection details without credentials |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_workspace_git_diff**
> WorkspaceGitDiff get_workspace_git_diff(id, path, original_path=original_path)

Get workspace file diff

Owner-only. Returns how one file in the workspace checkout differs from the last commit, with staged and unstaged changes together. An untracked file is shown as added. When the diff cannot be read, available is false and reason explains why.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.workspace_git_diff import WorkspaceGitDiff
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 
    path = 'path_example' # str | File path relative to the checkout, as listed by the workspace Git status.
    original_path = 'original_path_example' # str | Previous path of a renamed or copied file. (optional)

    try:
        # Get workspace file diff
        api_response = api_instance.get_workspace_git_diff(id, path, original_path=original_path)
        print("The response of AppEnvironmentsApi->get_workspace_git_diff:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->get_workspace_git_diff: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **path** | **str**| File path relative to the checkout, as listed by the workspace Git status. | 
 **original_path** | **str**| Previous path of a renamed or copied file. | [optional] 

### Return type

[**WorkspaceGitDiff**](WorkspaceGitDiff.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Diff of the file |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_workspace_git_status**
> WorkspaceGitStatus get_workspace_git_status(id)

Get workspace Git status

Owner-only. Run a read-only Git command in the workspace runner and return the current branch, HEAD commit and uncommitted changes. When the state cannot be read, available is false and reason explains why.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.workspace_git_status import WorkspaceGitStatus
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 

    try:
        # Get workspace Git status
        api_response = api_instance.get_workspace_git_status(id)
        print("The response of AppEnvironmentsApi->get_workspace_git_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->get_workspace_git_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**WorkspaceGitStatus**](WorkspaceGitStatus.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Live Git state of the workspace checkout |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_app_access_cleanups**
> List[AppAccessCleanup] list_app_access_cleanups(app_instance_id=app_instance_id, integration_id=integration_id)

List Private App Access cleanups

Returns cleanup records for exactly one app environment or integration.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_access_cleanup import AppAccessCleanup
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    app_instance_id = 56 # int |  (optional)
    integration_id = 56 # int |  (optional)

    try:
        # List Private App Access cleanups
        api_response = api_instance.list_app_access_cleanups(app_instance_id=app_instance_id, integration_id=integration_id)
        print("The response of AppEnvironmentsApi->list_app_access_cleanups:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->list_app_access_cleanups: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **app_instance_id** | **int**|  | [optional] 
 **integration_id** | **int**|  | [optional] 

### Return type

[**List[AppAccessCleanup]**](AppAccessCleanup.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Cleanup records |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_app_annotations**
> List[AppAnnotation] list_app_annotations(app_environment_id, types=types)

List app annotations

Returns the ingress annotations of an app environment, its services and routes.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_annotation import AppAnnotation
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    app_environment_id = 56 # int | 
    types = 'types_example' # str | Comma-separated annotation types, such as ingress. (optional)

    try:
        # List app annotations
        api_response = api_instance.list_app_annotations(app_environment_id, types=types)
        print("The response of AppEnvironmentsApi->list_app_annotations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->list_app_annotations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **app_environment_id** | **int**|  | 
 **types** | **str**| Comma-separated annotation types, such as ingress. | [optional] 

### Return type

[**List[AppAnnotation]**](AppAnnotation.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | App annotations |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_app_environment_events**
> List[KubernetesEvent] list_app_environment_events(id, app_service_id=app_service_id, warnings_only=warnings_only, limit=limit)

List app environment events

Returns recent Kubernetes events in the app environment, newest first: for example why a pod can't be scheduled, fails its health checks, can't pull its image or mount a volume. Kubernetes keeps events for about an hour. Repeats of the same event are merged, and known secret values in messages are masked.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.kubernetes_event import KubernetesEvent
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 
    app_service_id = 56 # int | Only events about this app service's workloads, pods and volume claims. (optional)
    warnings_only = True # bool | Only warnings (default true). Set to false to include normal events. (optional) (default to True)
    limit = 56 # int | At most this many events, 50 by default and 200 at most. (optional)

    try:
        # List app environment events
        api_response = api_instance.list_app_environment_events(id, app_service_id=app_service_id, warnings_only=warnings_only, limit=limit)
        print("The response of AppEnvironmentsApi->list_app_environment_events:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->list_app_environment_events: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **app_service_id** | **int**| Only events about this app service&#39;s workloads, pods and volume claims. | [optional] 
 **warnings_only** | **bool**| Only warnings (default true). Set to false to include normal events. | [optional] [default to True]
 **limit** | **int**| At most this many events, 50 by default and 200 at most. | [optional] 

### Return type

[**List[KubernetesEvent]**](KubernetesEvent.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | App environment events |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_app_environment_migrations**
> List[AppEnvironmentMigration] list_app_environment_migrations(app_environment_id)

List app environment migrations

Returns the cluster migrations of one app environment.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_environment_migration import AppEnvironmentMigration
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    app_environment_id = 56 # int | 

    try:
        # List app environment migrations
        api_response = api_instance.list_app_environment_migrations(app_environment_id)
        print("The response of AppEnvironmentsApi->list_app_environment_migrations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->list_app_environment_migrations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **app_environment_id** | **int**|  | 

### Return type

[**List[AppEnvironmentMigration]**](AppEnvironmentMigration.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | App environment migrations |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_app_environment_vulnerability_scans**
> List[AppServiceBuild] list_app_environment_vulnerability_scans(id)

List app environment vulnerability scans

Lists the build images an app environment currently runs, each with the summary of its latest vulnerability scan, ordered by the app service that built them. The ID is the app environment's. An image several app services run is listed once. Returns null when vulnerability scanning is unavailable for the organization.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_service_build import AppServiceBuild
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 

    try:
        # List app environment vulnerability scans
        api_response = api_instance.list_app_environment_vulnerability_scans(id)
        print("The response of AppEnvironmentsApi->list_app_environment_vulnerability_scans:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->list_app_environment_vulnerability_scans: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**List[AppServiceBuild]**](AppServiceBuild.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The images the app environment runs, or null when scanning is unavailable |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_app_environments**
> List[AppEnvironment] list_app_environments(org_id=org_id, project_ids=project_ids, app_id=app_id, cluster_id=cluster_id, cluster_app=cluster_app)

List app environments

Returns app environments matching the request filters.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_environment import AppEnvironment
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    org_id = 56 # int | Optional for API-key requests; defaults to the API key's organization. If provided, it must match the key's organization. (optional)
    project_ids = 'project_ids_example' # str | Comma-separated project ids (optional)
    app_id = 56 # int |  (optional)
    cluster_id = 56 # int |  (optional)
    cluster_app = True # bool |  (optional)

    try:
        # List app environments
        api_response = api_instance.list_app_environments(org_id=org_id, project_ids=project_ids, app_id=app_id, cluster_id=cluster_id, cluster_app=cluster_app)
        print("The response of AppEnvironmentsApi->list_app_environments:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->list_app_environments: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **org_id** | **int**| Optional for API-key requests; defaults to the API key&#39;s organization. If provided, it must match the key&#39;s organization. | [optional] 
 **project_ids** | **str**| Comma-separated project ids | [optional] 
 **app_id** | **int**|  | [optional] 
 **cluster_id** | **int**|  | [optional] 
 **cluster_app** | **bool**|  | [optional] 

### Return type

[**List[AppEnvironment]**](AppEnvironment.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of app environments |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **migrate_app_environment**
> AppEnvironmentMigrationOperationResult migrate_app_environment(id, app_environment_migration_input)

Migrate app environment to another cluster

Starts moving the app environment and its data to another cluster of the same organization. The source stays available for rollback until the migration is cleaned up or its retention ends.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_environment_migration_input import AppEnvironmentMigrationInput
from wodby.models.app_environment_migration_operation_result import AppEnvironmentMigrationOperationResult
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 
    app_environment_migration_input = wodby.AppEnvironmentMigrationInput() # AppEnvironmentMigrationInput | 

    try:
        # Migrate app environment to another cluster
        api_response = api_instance.migrate_app_environment(id, app_environment_migration_input)
        print("The response of AppEnvironmentsApi->migrate_app_environment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->migrate_app_environment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **app_environment_migration_input** | [**AppEnvironmentMigrationInput**](AppEnvironmentMigrationInput.md)|  | 

### Return type

[**AppEnvironmentMigrationOperationResult**](AppEnvironmentMigrationOperationResult.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Migration started |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pause_workspace**
> Task pause_workspace(id)

Pause workspace

Pause workspace. Workspace operations preserve the persistent checkout.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.task import Task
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 

    try:
        # Pause workspace
        api_response = api_instance.pause_workspace(id)
        print("The response of AppEnvironmentsApi->pause_workspace:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->pause_workspace: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**Task**](Task.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Workspace operation queued |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **preflight_app_access**
> ValidationResult preflight_app_access(new_app_environment_access_input)

Preflight Private App Access

Validates a proposed Private App Access configuration before an app environment or access resource is created. An active paid subscription is required.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.new_app_environment_access_input import NewAppEnvironmentAccessInput
from wodby.models.validation_result import ValidationResult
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    new_app_environment_access_input = wodby.NewAppEnvironmentAccessInput() # NewAppEnvironmentAccessInput | 

    try:
        # Preflight Private App Access
        api_response = api_instance.preflight_app_access(new_app_environment_access_input)
        print("The response of AppEnvironmentsApi->preflight_app_access:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->preflight_app_access: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **new_app_environment_access_input** | [**NewAppEnvironmentAccessInput**](NewAppEnvironmentAccessInput.md)|  | 

### Return type

[**ValidationResult**](ValidationResult.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Preflight result |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **prepare_workspace**
> Task prepare_workspace(id)

Prepare workspace

Prepare workspace. Workspace operations preserve the persistent checkout.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.task import Task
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 

    try:
        # Prepare workspace
        api_response = api_instance.prepare_workspace(id)
        print("The response of AppEnvironmentsApi->prepare_workspace:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->prepare_workspace: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**Task**](Task.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Workspace operation queued |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pull_workspace**
> Task pull_workspace(id, workspace_pull_input=workspace_pull_input)

Pull workspace

Owner-only. Fast-forwards the workspace checkout to its upstream branch, keeping uncommitted changes, then runs the environment's post-deployment scripts unless scripts is false.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.task import Task
from wodby.models.workspace_pull_input import WorkspacePullInput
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 
    workspace_pull_input = wodby.WorkspacePullInput() # WorkspacePullInput |  (optional)

    try:
        # Pull workspace
        api_response = api_instance.pull_workspace(id, workspace_pull_input=workspace_pull_input)
        print("The response of AppEnvironmentsApi->pull_workspace:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->pull_workspace: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **workspace_pull_input** | [**WorkspacePullInput**](WorkspacePullInput.md)|  | [optional] 

### Return type

[**Task**](Task.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Workspace pull queued |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **reconcile_app_environment_stack**
> OperationResult reconcile_app_environment_stack(id, app_environment_stack_reconciliation_input)

Reconcile app environment stack

Reapplies the app environment's assigned stack revision using the selected override sections without changing its stack revision.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_environment_stack_reconciliation_input import AppEnvironmentStackReconciliationInput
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 
    app_environment_stack_reconciliation_input = wodby.AppEnvironmentStackReconciliationInput() # AppEnvironmentStackReconciliationInput | 

    try:
        # Reconcile app environment stack
        api_response = api_instance.reconcile_app_environment_stack(id, app_environment_stack_reconciliation_input)
        print("The response of AppEnvironmentsApi->reconcile_app_environment_stack:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->reconcile_app_environment_stack: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **app_environment_stack_reconciliation_input** | [**AppEnvironmentStackReconciliationInput**](AppEnvironmentStackReconciliationInput.md)|  | 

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
**200** | Reconciliation result |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **restart_workspace**
> Task restart_workspace(id)

Restart workspace

Restart the SSH runner, ending existing sessions while preserving code and home volumes.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.task import Task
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 

    try:
        # Restart workspace
        api_response = api_instance.restart_workspace(id)
        print("The response of AppEnvironmentsApi->restart_workspace:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->restart_workspace: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**Task**](Task.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Workspace operation queued |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **resume_workspace**
> Task resume_workspace(id)

Resume workspace

Resume workspace. Workspace operations preserve the persistent checkout.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.task import Task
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 

    try:
        # Resume workspace
        api_response = api_instance.resume_workspace(id)
        print("The response of AppEnvironmentsApi->resume_workspace:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->resume_workspace: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**Task**](Task.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Workspace operation queued |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **retry_app_access_cleanup**
> OperationResult retry_app_access_cleanup(id)

Retry Private App Access cleanup

Retries a failed Private App Access cleanup and returns its task identifier.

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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 

    try:
        # Retry Private App Access cleanup
        api_response = api_instance.retry_app_access_cleanup(id)
        print("The response of AppEnvironmentsApi->retry_app_access_cleanup:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->retry_app_access_cleanup: %s\n" % e)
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
**200** | Retry operation result |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **rollback_app_environment_migration**
> AppEnvironmentMigrationOperationResult rollback_app_environment_migration(id)

Roll back app environment migration

Moves the app environment back to its source cluster while the source is still retained.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_environment_migration_operation_result import AppEnvironmentMigrationOperationResult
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 

    try:
        # Roll back app environment migration
        api_response = api_instance.rollback_app_environment_migration(id)
        print("The response of AppEnvironmentsApi->rollback_app_environment_migration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->rollback_app_environment_migration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**AppEnvironmentMigrationOperationResult**](AppEnvironmentMigrationOperationResult.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Rollback started |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_app_access**
> AppAccessOperationResult update_app_access(id, update_app_access_input)

Update Private App Access

Updates an existing Private App Access configuration and starts its reconciliation task. An active paid subscription is required.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_access_operation_result import AppAccessOperationResult
from wodby.models.update_app_access_input import UpdateAppAccessInput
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 
    update_app_access_input = wodby.UpdateAppAccessInput() # UpdateAppAccessInput | 

    try:
        # Update Private App Access
        api_response = api_instance.update_app_access(id, update_app_access_input)
        print("The response of AppEnvironmentsApi->update_app_access:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->update_app_access: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **update_app_access_input** | [**UpdateAppAccessInput**](UpdateAppAccessInput.md)|  | 

### Return type

[**AppAccessOperationResult**](AppAccessOperationResult.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Updated Private App Access and reconciliation task |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_app_annotation**
> AppAnnotation update_app_annotation(id, update_app_annotation_input)

Update app annotation

Changes an app annotation and returns it.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_annotation import AppAnnotation
from wodby.models.update_app_annotation_input import UpdateAppAnnotationInput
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 
    update_app_annotation_input = wodby.UpdateAppAnnotationInput() # UpdateAppAnnotationInput | 

    try:
        # Update app annotation
        api_response = api_instance.update_app_annotation(id, update_app_annotation_input)
        print("The response of AppEnvironmentsApi->update_app_annotation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->update_app_annotation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **update_app_annotation_input** | [**UpdateAppAnnotationInput**](UpdateAppAnnotationInput.md)|  | 

### Return type

[**AppAnnotation**](AppAnnotation.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Updated app annotation |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_app_environment**
> AppEnvironment update_app_environment(id, update_title_request)

Update app environment

Updates the app environment and returns the updated resource.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_environment import AppEnvironment
from wodby.models.update_title_request import UpdateTitleRequest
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 
    update_title_request = wodby.UpdateTitleRequest() # UpdateTitleRequest | 

    try:
        # Update app environment
        api_response = api_instance.update_app_environment(id, update_title_request)
        print("The response of AppEnvironmentsApi->update_app_environment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->update_app_environment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **update_title_request** | [**UpdateTitleRequest**](UpdateTitleRequest.md)|  | 

### Return type

[**AppEnvironment**](AppEnvironment.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Updated app environment |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_app_environment_cicd_settings**
> AppEnvironmentCICDSettings update_app_environment_cicd_settings(id, app_environment_cicd_settings_input)

Update app environment CI/CD settings

Updates the CI and registry integrations used by future app environment builds. Integration ID 0 selects the built-in Wodby service.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_environment_cicd_settings import AppEnvironmentCICDSettings
from wodby.models.app_environment_cicd_settings_input import AppEnvironmentCICDSettingsInput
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 
    app_environment_cicd_settings_input = wodby.AppEnvironmentCICDSettingsInput() # AppEnvironmentCICDSettingsInput | 

    try:
        # Update app environment CI/CD settings
        api_response = api_instance.update_app_environment_cicd_settings(id, app_environment_cicd_settings_input)
        print("The response of AppEnvironmentsApi->update_app_environment_cicd_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->update_app_environment_cicd_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **app_environment_cicd_settings_input** | [**AppEnvironmentCICDSettingsInput**](AppEnvironmentCICDSettingsInput.md)|  | 

### Return type

[**AppEnvironmentCICDSettings**](AppEnvironmentCICDSettings.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Updated app environment CI/CD settings |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_app_environment_maintenance_mode**
> OperationResult update_app_environment_maintenance_mode(id, app_environment_maintenance_mode_input)

Update app environment maintenance mode

Enables or disables the fixed maintenance response on all public HTTP routes while application workloads continue running.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_environment_maintenance_mode_input import AppEnvironmentMaintenanceModeInput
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 
    app_environment_maintenance_mode_input = wodby.AppEnvironmentMaintenanceModeInput() # AppEnvironmentMaintenanceModeInput | 

    try:
        # Update app environment maintenance mode
        api_response = api_instance.update_app_environment_maintenance_mode(id, app_environment_maintenance_mode_input)
        print("The response of AppEnvironmentsApi->update_app_environment_maintenance_mode:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->update_app_environment_maintenance_mode: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **app_environment_maintenance_mode_input** | [**AppEnvironmentMaintenanceModeInput**](AppEnvironmentMaintenanceModeInput.md)|  | 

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
**200** | Maintenance mode update result |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_app_environment_secret_store**
> AppEnvironmentSecretStore update_app_environment_secret_store(id, app_environment_secret_store_input)

Update app environment secret store

Changes the secret store integration the app environment reads its external secrets from. Integration ID 0 removes it. The environment reads from the new store on its next deployment.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_environment_secret_store import AppEnvironmentSecretStore
from wodby.models.app_environment_secret_store_input import AppEnvironmentSecretStoreInput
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 
    app_environment_secret_store_input = wodby.AppEnvironmentSecretStoreInput() # AppEnvironmentSecretStoreInput | 

    try:
        # Update app environment secret store
        api_response = api_instance.update_app_environment_secret_store(id, app_environment_secret_store_input)
        print("The response of AppEnvironmentsApi->update_app_environment_secret_store:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->update_app_environment_secret_store: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **app_environment_secret_store_input** | [**AppEnvironmentSecretStoreInput**](AppEnvironmentSecretStoreInput.md)|  | 

### Return type

[**AppEnvironmentSecretStore**](AppEnvironmentSecretStore.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Updated app environment secret store |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_app_environment_settings**
> AppEnvironment update_app_environment_settings(id, app_environment_settings_input)

Update app environment settings

Updates app environment settings and returns the updated app environment.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_environment import AppEnvironment
from wodby.models.app_environment_settings_input import AppEnvironmentSettingsInput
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 
    app_environment_settings_input = wodby.AppEnvironmentSettingsInput() # AppEnvironmentSettingsInput | 

    try:
        # Update app environment settings
        api_response = api_instance.update_app_environment_settings(id, app_environment_settings_input)
        print("The response of AppEnvironmentsApi->update_app_environment_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->update_app_environment_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **app_environment_settings_input** | [**AppEnvironmentSettingsInput**](AppEnvironmentSettingsInput.md)|  | 

### Return type

[**AppEnvironment**](AppEnvironment.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Updated app environment |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **upgrade_app_environment_stack**
> OperationResult upgrade_app_environment_stack(id, app_environment_stack_upgrade_input)

Upgrade app environment stack

Upgrades an app environment stack using the selected upgrade sections.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.app_environment_stack_upgrade_input import AppEnvironmentStackUpgradeInput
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    id = 56 # int | 
    app_environment_stack_upgrade_input = wodby.AppEnvironmentStackUpgradeInput() # AppEnvironmentStackUpgradeInput | 

    try:
        # Upgrade app environment stack
        api_response = api_instance.upgrade_app_environment_stack(id, app_environment_stack_upgrade_input)
        print("The response of AppEnvironmentsApi->upgrade_app_environment_stack:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->upgrade_app_environment_stack: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **app_environment_stack_upgrade_input** | [**AppEnvironmentStackUpgradeInput**](AppEnvironmentStackUpgradeInput.md)|  | 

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
**200** | Upgrade result |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **workspace_eligibility**
> WorkspaceEligibility200Response workspace_eligibility(workspace_eligibility_request)

Check workspace service eligibility

Check the selected stack service graph. Creation separately validates repository, shared storage, access and resource limits.

### Example

* Api Key Authentication (apiKeyHeader):

```python
import wodby
from wodby.models.workspace_eligibility200_response import WorkspaceEligibility200Response
from wodby.models.workspace_eligibility_request import WorkspaceEligibilityRequest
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
    api_instance = wodby.AppEnvironmentsApi(api_client)
    workspace_eligibility_request = wodby.WorkspaceEligibilityRequest() # WorkspaceEligibilityRequest | 

    try:
        # Check workspace service eligibility
        api_response = api_instance.workspace_eligibility(workspace_eligibility_request)
        print("The response of AppEnvironmentsApi->workspace_eligibility:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AppEnvironmentsApi->workspace_eligibility: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_eligibility_request** | [**WorkspaceEligibilityRequest**](WorkspaceEligibilityRequest.md)|  | 

### Return type

[**WorkspaceEligibility200Response**](WorkspaceEligibility200Response.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Service capability result |  -  |
**4XX** | Error response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

