# \ProjectAPI

All URIs are relative to *https://api.notefile.net*

| Method                                                                                 | HTTP request                                                                                | Description                                              |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| [**AddDeviceToFleets**](ProjectAPI.md#AddDeviceToFleets)                               | **Put** /v1/projects/{projectOrProductUID}/devices/{deviceUID}/fleets                       | Add a device to fleets                                   |
| [**CloneProject**](ProjectAPI.md#CloneProject)                                         | **Post** /v1/projects/{projectOrProductUID}/clone                                           | Clone a project                                          |
| [**CreateFleet**](ProjectAPI.md#CreateFleet)                                           | **Post** /v1/projects/{projectOrProductUID}/fleets                                          | Create a fleet                                           |
| [**CreateProduct**](ProjectAPI.md#CreateProduct)                                       | **Post** /v1/projects/{projectOrProductUID}/products                                        | Create a product                                         |
| [**CreateProject**](ProjectAPI.md#CreateProject)                                       | **Post** /v1/projects                                                                       | Create a project                                         |
| [**CreateProjectSecret**](ProjectAPI.md#CreateProjectSecret)                           | **Post** /v1/projects/{projectOrProductUID}/secrets                                         | Create a project secret                                  |
| [**DeleteDeviceFromFleets**](ProjectAPI.md#DeleteDeviceFromFleets)                     | **Delete** /v1/projects/{projectOrProductUID}/devices/{deviceUID}/fleets                    | Remove a device from fleets                              |
| [**DeleteFirmware**](ProjectAPI.md#DeleteFirmware)                                     | **Delete** /v1/projects/{projectOrProductUID}/firmware/{firmwareType}/{filename}            | Delete host firmware                                     |
| [**DeleteFleet**](ProjectAPI.md#DeleteFleet)                                           | **Delete** /v1/projects/{projectOrProductUID}/fleets/{fleetUID}                             | Delete a fleet                                           |
| [**DeleteFleetEnvironmentVariable**](ProjectAPI.md#DeleteFleetEnvironmentVariable)     | **Delete** /v1/projects/{projectOrProductUID}/fleets/{fleetUID}/environment_variables/{key} | Delete a fleet environment variable                      |
| [**DeleteProduct**](ProjectAPI.md#DeleteProduct)                                       | **Delete** /v1/projects/{projectOrProductUID}/products/{productUID}                         | Delete a product                                         |
| [**DeleteProject**](ProjectAPI.md#DeleteProject)                                       | **Delete** /v1/projects/{projectOrProductUID}                                               | Delete a project                                         |
| [**DeleteProjectEnvironmentVariable**](ProjectAPI.md#DeleteProjectEnvironmentVariable) | **Delete** /v1/projects/{projectOrProductUID}/environment_variables/{key}                   | Delete a project environment variable                    |
| [**DeleteProjectSecret**](ProjectAPI.md#DeleteProjectSecret)                           | **Delete** /v1/projects/{projectOrProductUID}/secrets/{secretName}                          | Delete a project secret                                  |
| [**DisableGlobalEventTransformation**](ProjectAPI.md#DisableGlobalEventTransformation) | **Post** /v1/projects/{projectOrProductUID}/global-transformation/disable                   | Disable the global event transformation                  |
| [**DownloadFirmware**](ProjectAPI.md#DownloadFirmware)                                 | **Get** /v1/projects/{projectOrProductUID}/firmware/{firmwareType}/{filename}               | Download host firmware                                   |
| [**EnableGlobalEventTransformation**](ProjectAPI.md#EnableGlobalEventTransformation)   | **Post** /v1/projects/{projectOrProductUID}/global-transformation/enable                    | Enable the global event transformation                   |
| [**GetAWSRoleConfig**](ProjectAPI.md#GetAWSRoleConfig)                                 | **Get** /v1/projects/{projectOrProductUID}/aws-role-config                                  | Get AWS role configuration for role-based authentication |
| [**GetDeviceDfuHistory**](ProjectAPI.md#GetDeviceDfuHistory)                           | **Get** /v1/projects/{projectOrProductUID}/devices/{deviceUID}/dfu/{firmwareType}/history   | Get a device&#39;s firmware update history               |
| [**GetDeviceDfuStatus**](ProjectAPI.md#GetDeviceDfuStatus)                             | **Get** /v1/projects/{projectOrProductUID}/devices/{deviceUID}/dfu/{firmwareType}/status    | Get a device&#39;s firmware update status                |
| [**GetDeviceFleets**](ProjectAPI.md#GetDeviceFleets)                                   | **Get** /v1/projects/{projectOrProductUID}/devices/{deviceUID}/fleets                       | List a device&#39;s fleets                               |
| [**GetDevicesDfuHistory**](ProjectAPI.md#GetDevicesDfuHistory)                         | **Get** /v1/projects/{projectOrProductUID}/dfu/{firmwareType}/history                       | List devices&#39; firmware update history                |
| [**GetDevicesDfuStatus**](ProjectAPI.md#GetDevicesDfuStatus)                           | **Get** /v1/projects/{projectOrProductUID}/dfu/{firmwareType}/status                        | List devices&#39; firmware status                        |
| [**GetFirmwareInfo**](ProjectAPI.md#GetFirmwareInfo)                                   | **Get** /v1/projects/{projectOrProductUID}/firmware                                         | List firmware                                            |
| [**GetFleet**](ProjectAPI.md#GetFleet)                                                 | **Get** /v1/projects/{projectOrProductUID}/fleets/{fleetUID}                                | Get a fleet                                              |
| [**GetFleetEnvironmentHierarchy**](ProjectAPI.md#GetFleetEnvironmentHierarchy)         | **Get** /v1/projects/{projectOrProductUID}/fleets/{fleetUID}/environment_hierarchy          | Get a fleet&#39;s environment hierarchy                  |
| [**GetFleetEnvironmentVariables**](ProjectAPI.md#GetFleetEnvironmentVariables)         | **Get** /v1/projects/{projectOrProductUID}/fleets/{fleetUID}/environment_variables          | Get fleet environment variables                          |
| [**GetFleets**](ProjectAPI.md#GetFleets)                                               | **Get** /v1/projects/{projectOrProductUID}/fleets                                           | List fleets                                              |
| [**GetNotefileSchemas**](ProjectAPI.md#GetNotefileSchemas)                             | **Get** /v1/projects/{projectOrProductUID}/schemas                                          | List Notefile schemas                                    |
| [**GetProducts**](ProjectAPI.md#GetProducts)                                           | **Get** /v1/projects/{projectOrProductUID}/products                                         | List a project&#39;s products                            |
| [**GetProject**](ProjectAPI.md#GetProject)                                             | **Get** /v1/projects/{projectOrProductUID}                                                  | Get a project                                            |
| [**GetProjectByProduct**](ProjectAPI.md#GetProjectByProduct)                           | **Get** /v1/products/{productUID}/project                                                   | Get the project for a ProductUID                         |
| [**GetProjectEnvironmentHierarchy**](ProjectAPI.md#GetProjectEnvironmentHierarchy)     | **Get** /v1/projects/{projectOrProductUID}/environment_hierarchy                            | Get the project environment hierarchy                    |
| [**GetProjectEnvironmentVariables**](ProjectAPI.md#GetProjectEnvironmentVariables)     | **Get** /v1/projects/{projectOrProductUID}/environment_variables                            | Get project environment variables                        |
| [**GetProjectMembers**](ProjectAPI.md#GetProjectMembers)                               | **Get** /v1/projects/{projectOrProductUID}/members                                          | List project members                                     |
| [**GetProjectSecrets**](ProjectAPI.md#GetProjectSecrets)                               | **Get** /v1/projects/{projectOrProductUID}/secrets                                          | List project secrets                                     |
| [**GetProjects**](ProjectAPI.md#GetProjects)                                           | **Get** /v1/projects                                                                        | List projects                                            |
| [**PerformDfuAction**](ProjectAPI.md#PerformDfuAction)                                 | **Post** /v1/projects/{projectOrProductUID}/dfu/{firmwareType}/{action}                     | Start or cancel firmware updates                         |
| [**SetFleetEnvironmentVariables**](ProjectAPI.md#SetFleetEnvironmentVariables)         | **Put** /v1/projects/{projectOrProductUID}/fleets/{fleetUID}/environment_variables          | Set fleet environment variables                          |
| [**SetGlobalEventTransformation**](ProjectAPI.md#SetGlobalEventTransformation)         | **Post** /v1/projects/{projectOrProductUID}/global-transformation                           | Set the global event transformation                      |
| [**SetProjectEnvironmentVariables**](ProjectAPI.md#SetProjectEnvironmentVariables)     | **Put** /v1/projects/{projectOrProductUID}/environment_variables                            | Set project environment variables                        |
| [**UpdateFirmware**](ProjectAPI.md#UpdateFirmware)                                     | **Post** /v1/projects/{projectOrProductUID}/firmware/{firmwareType}/{filename}              | Update host firmware metadata                            |
| [**UpdateFleet**](ProjectAPI.md#UpdateFleet)                                           | **Put** /v1/projects/{projectOrProductUID}/fleets/{fleetUID}                                | Update a fleet                                           |
| [**UpdateProjectSecret**](ProjectAPI.md#UpdateProjectSecret)                           | **Put** /v1/projects/{projectOrProductUID}/secrets/{secretName}                             | Update a project secret                                  |
| [**UploadFirmware**](ProjectAPI.md#UploadFirmware)                                     | **Put** /v1/projects/{projectOrProductUID}/firmware/{firmwareType}/{filename}               | Upload firmware                                          |

## AddDeviceToFleets

> GetDeviceFleets200Response AddDeviceToFleets(ctx, projectOrProductUID, deviceUID).AddDeviceToFleetsRequest(addDeviceToFleetsRequest).Execute()

Add a device to fleets

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	deviceUID := "dev:000000000000000" // string | DeviceUID, e.g. `dev:864475040509284`. List with `GetDevices`.
	addDeviceToFleetsRequest := *openapiclient.NewAddDeviceToFleetsRequest([]string{"FleetUids_example"}) // AddDeviceToFleetsRequest | The fleets to add the device to.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.AddDeviceToFleets(context.Background(), projectOrProductUID, deviceUID).AddDeviceToFleetsRequest(addDeviceToFleetsRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.AddDeviceToFleets``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `AddDeviceToFleets`: GetDeviceFleets200Response
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.AddDeviceToFleets`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |
| **deviceUID**           | **string**          | DeviceUID, e.g. &#x60;dev:864475040509284&#x60;. List with &#x60;GetDevices&#x60;.                              |

### Other Parameters

Other parameters are passed through a pointer to a apiAddDeviceToFleetsRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

**addDeviceToFleetsRequest** | [**AddDeviceToFleetsRequest**](AddDeviceToFleetsRequest.md) | The fleets to add the device to. |

### Return type

[**GetDeviceFleets200Response**](GetDeviceFleets200Response.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## CloneProject

> Project CloneProject(ctx, projectOrProductUID).CloneProjectRequest(cloneProjectRequest).Execute()

Clone a project

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	cloneProjectRequest := *openapiclient.NewCloneProjectRequest("BillingAccountUid_example", "Label_example") // CloneProjectRequest | The new project's name and organization, and what to leave out of the copy.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.CloneProject(context.Background(), projectOrProductUID).CloneProjectRequest(cloneProjectRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.CloneProject``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CloneProject`: Project
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.CloneProject`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |

### Other Parameters

Other parameters are passed through a pointer to a apiCloneProjectRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

**cloneProjectRequest** | [**CloneProjectRequest**](CloneProjectRequest.md) | The new project&#39;s name and organization, and what to leave out of the copy. |

### Return type

[**Project**](Project.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## CreateFleet

> Fleet CreateFleet(ctx, projectOrProductUID).CreateFleetRequest(createFleetRequest).Execute()

Create a fleet

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	createFleetRequest := *openapiclient.NewCreateFleetRequest() // CreateFleetRequest | The new fleet's name and settings.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.CreateFleet(context.Background(), projectOrProductUID).CreateFleetRequest(createFleetRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.CreateFleet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateFleet`: Fleet
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.CreateFleet`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |

### Other Parameters

Other parameters are passed through a pointer to a apiCreateFleetRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

**createFleetRequest** | [**CreateFleetRequest**](CreateFleetRequest.md) | The new fleet&#39;s name and settings. |

### Return type

[**Fleet**](Fleet.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## CreateProduct

> Product CreateProduct(ctx, projectOrProductUID).CreateProductRequest(createProductRequest).Execute()

Create a product

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	createProductRequest := *openapiclient.NewCreateProductRequest("Label_example", "ProductUid_example") // CreateProductRequest | The new product's UID suffix, name and provisioning settings.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.CreateProduct(context.Background(), projectOrProductUID).CreateProductRequest(createProductRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.CreateProduct``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateProduct`: Product
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.CreateProduct`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |

### Other Parameters

Other parameters are passed through a pointer to a apiCreateProductRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

**createProductRequest** | [**CreateProductRequest**](CreateProductRequest.md) | The new product&#39;s UID suffix, name and provisioning settings. |

### Return type

[**Product**](Product.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## CreateProject

> Project CreateProject(ctx).CreateProjectRequest(createProjectRequest).Execute()

Create a project

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	createProjectRequest := *openapiclient.NewCreateProjectRequest("BillingAccountUid_example", "Label_example") // CreateProjectRequest | The new project's name and organization.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.CreateProject(context.Background()).CreateProjectRequest(createProjectRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.CreateProject``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateProject`: Project
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.CreateProject`: %v\n", resp)
}
```

### Path Parameters

### Other Parameters

Other parameters are passed through a pointer to a apiCreateProjectRequest struct via the builder pattern

| Name                     | Type                                                | Description                                  | Notes |
| ------------------------ | --------------------------------------------------- | -------------------------------------------- | ----- |
| **createProjectRequest** | [**CreateProjectRequest**](CreateProjectRequest.md) | The new project&#39;s name and organization. |

### Return type

[**Project**](Project.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## CreateProjectSecret

> ProjectSecret CreateProjectSecret(ctx, projectOrProductUID).CreateProjectSecretRequest(createProjectSecretRequest).Execute()

Create a project secret

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	createProjectSecretRequest := *openapiclient.NewCreateProjectSecretRequest("Name_example", "Value_example") // CreateProjectSecretRequest |

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.CreateProjectSecret(context.Background(), projectOrProductUID).CreateProjectSecretRequest(createProjectSecretRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.CreateProjectSecret``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateProjectSecret`: ProjectSecret
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.CreateProjectSecret`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |

### Other Parameters

Other parameters are passed through a pointer to a apiCreateProjectSecretRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

**createProjectSecretRequest** | [**CreateProjectSecretRequest**](CreateProjectSecretRequest.md) | |

### Return type

[**ProjectSecret**](ProjectSecret.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## DeleteDeviceFromFleets

> GetDeviceFleets200Response DeleteDeviceFromFleets(ctx, projectOrProductUID, deviceUID).DeleteDeviceFromFleetsRequest(deleteDeviceFromFleetsRequest).Execute()

Remove a device from fleets

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	deviceUID := "dev:000000000000000" // string | DeviceUID, e.g. `dev:864475040509284`. List with `GetDevices`.
	deleteDeviceFromFleetsRequest := *openapiclient.NewDeleteDeviceFromFleetsRequest([]string{"FleetUids_example"}) // DeleteDeviceFromFleetsRequest | The fleets to remove the device from.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.DeleteDeviceFromFleets(context.Background(), projectOrProductUID, deviceUID).DeleteDeviceFromFleetsRequest(deleteDeviceFromFleetsRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.DeleteDeviceFromFleets``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteDeviceFromFleets`: GetDeviceFleets200Response
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.DeleteDeviceFromFleets`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |
| **deviceUID**           | **string**          | DeviceUID, e.g. &#x60;dev:864475040509284&#x60;. List with &#x60;GetDevices&#x60;.                              |

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteDeviceFromFleetsRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

**deleteDeviceFromFleetsRequest** | [**DeleteDeviceFromFleetsRequest**](DeleteDeviceFromFleetsRequest.md) | The fleets to remove the device from. |

### Return type

[**GetDeviceFleets200Response**](GetDeviceFleets200Response.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## DeleteFirmware

> DeleteFirmware(ctx, projectOrProductUID, firmwareType, filename).Execute()

Delete host firmware

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	firmwareType := "firmwareType_example" // string |
	filename := "filename_example" // string |

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ProjectAPI.DeleteFirmware(context.Background(), projectOrProductUID, firmwareType, filename).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.DeleteFirmware``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |
| **firmwareType**        | **string**          |                                                                                                                 |
| **filename**            | **string**          |                                                                                                                 |

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteFirmwareRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

(empty response body)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## DeleteFleet

> DeleteFleet(ctx, projectOrProductUID, fleetUID).Execute()

Delete a fleet

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	fleetUID := "fleetUID_example" // string | FleetUID, e.g. `fleet:1042ddc5-3b2c-4cec-b1fb-d3040538094d`. List with `GetFleets`.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ProjectAPI.DeleteFleet(context.Background(), projectOrProductUID, fleetUID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.DeleteFleet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |
| **fleetUID**            | **string**          | FleetUID, e.g. &#x60;fleet:1042ddc5-3b2c-4cec-b1fb-d3040538094d&#x60;. List with &#x60;GetFleets&#x60;.         |

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteFleetRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

(empty response body)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## DeleteFleetEnvironmentVariable

> EnvironmentVariables DeleteFleetEnvironmentVariable(ctx, projectOrProductUID, fleetUID, key).Execute()

Delete a fleet environment variable

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	fleetUID := "fleetUID_example" // string | FleetUID, e.g. `fleet:1042ddc5-3b2c-4cec-b1fb-d3040538094d`. List with `GetFleets`.
	key := "key_example" // string | Name of the environment variable to delete.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.DeleteFleetEnvironmentVariable(context.Background(), projectOrProductUID, fleetUID, key).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.DeleteFleetEnvironmentVariable``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteFleetEnvironmentVariable`: EnvironmentVariables
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.DeleteFleetEnvironmentVariable`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |
| **fleetUID**            | **string**          | FleetUID, e.g. &#x60;fleet:1042ddc5-3b2c-4cec-b1fb-d3040538094d&#x60;. List with &#x60;GetFleets&#x60;.         |
| **key**                 | **string**          | Name of the environment variable to delete.                                                                     |

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteFleetEnvironmentVariableRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

[**EnvironmentVariables**](EnvironmentVariables.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## DeleteProduct

> DeleteProduct(ctx, projectOrProductUID, productUID).Execute()

Delete a product

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	productUID := "com.blues.bridge:sensors" // string | ProductUID, e.g. `com.blues.bridge:sensors`. List with `GetProducts`.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ProjectAPI.DeleteProduct(context.Background(), projectOrProductUID, productUID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.DeleteProduct``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |
| **productUID**          | **string**          | ProductUID, e.g. &#x60;com.blues.bridge:sensors&#x60;. List with &#x60;GetProducts&#x60;.                       |

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteProductRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

(empty response body)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## DeleteProject

> DeleteProject(ctx, projectOrProductUID).Execute()

Delete a project

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ProjectAPI.DeleteProject(context.Background(), projectOrProductUID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.DeleteProject``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteProjectRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

(empty response body)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## DeleteProjectEnvironmentVariable

> EnvironmentVariables DeleteProjectEnvironmentVariable(ctx, projectOrProductUID, key).Execute()

Delete a project environment variable

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	key := "key_example" // string | Name of the environment variable to delete.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.DeleteProjectEnvironmentVariable(context.Background(), projectOrProductUID, key).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.DeleteProjectEnvironmentVariable``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteProjectEnvironmentVariable`: EnvironmentVariables
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.DeleteProjectEnvironmentVariable`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |
| **key**                 | **string**          | Name of the environment variable to delete.                                                                     |

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteProjectEnvironmentVariableRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

[**EnvironmentVariables**](EnvironmentVariables.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## DeleteProjectSecret

> DeleteProjectSecret(ctx, projectOrProductUID, secretName).Execute()

Delete a project secret

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	secretName := "secretName_example" // string | Name of the secret, as listed by `GetProjectSecrets`.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ProjectAPI.DeleteProjectSecret(context.Background(), projectOrProductUID, secretName).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.DeleteProjectSecret``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |
| **secretName**          | **string**          | Name of the secret, as listed by &#x60;GetProjectSecrets&#x60;.                                                 |

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteProjectSecretRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

(empty response body)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## DisableGlobalEventTransformation

> DisableGlobalEventTransformation(ctx, projectOrProductUID).Execute()

Disable the global event transformation

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ProjectAPI.DisableGlobalEventTransformation(context.Background(), projectOrProductUID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.DisableGlobalEventTransformation``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |

### Other Parameters

Other parameters are passed through a pointer to a apiDisableGlobalEventTransformationRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

(empty response body)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## DownloadFirmware

> *os.File DownloadFirmware(ctx, projectOrProductUID, firmwareType, filename).Execute()

Download host firmware

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	firmwareType := "firmwareType_example" // string | Which firmware: `host` (the host microcontroller's) or `notecard`.
	filename := "filename_example" // string |

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.DownloadFirmware(context.Background(), projectOrProductUID, firmwareType, filename).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.DownloadFirmware``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DownloadFirmware`: *os.File
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.DownloadFirmware`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |
| **firmwareType**        | **string**          | Which firmware: &#x60;host&#x60; (the host microcontroller&#39;s) or &#x60;notecard&#x60;.                      |
| **filename**            | **string**          |                                                                                                                 |

### Other Parameters

Other parameters are passed through a pointer to a apiDownloadFirmwareRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

[***os.File**](*os.File.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/octet-stream, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## EnableGlobalEventTransformation

> EnableGlobalEventTransformation(ctx, projectOrProductUID).Execute()

Enable the global event transformation

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ProjectAPI.EnableGlobalEventTransformation(context.Background(), projectOrProductUID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.EnableGlobalEventTransformation``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |

### Other Parameters

Other parameters are passed through a pointer to a apiEnableGlobalEventTransformationRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

(empty response body)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## GetAWSRoleConfig

> AWSRoleConfig GetAWSRoleConfig(ctx, projectOrProductUID).Execute()

Get AWS role configuration for role-based authentication

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.GetAWSRoleConfig(context.Background(), projectOrProductUID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.GetAWSRoleConfig``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAWSRoleConfig`: AWSRoleConfig
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.GetAWSRoleConfig`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |

### Other Parameters

Other parameters are passed through a pointer to a apiGetAWSRoleConfigRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

[**AWSRoleConfig**](AWSRoleConfig.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## GetDeviceDfuHistory

> DeviceDfuHistory GetDeviceDfuHistory(ctx, projectOrProductUID, deviceUID, firmwareType).Execute()

Get a device's firmware update history

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	deviceUID := "dev:000000000000000" // string | DeviceUID, e.g. `dev:864475040509284`. List with `GetDevices`.
	firmwareType := "firmwareType_example" // string | Which firmware: `host` (the host microcontroller's) or `notecard`.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.GetDeviceDfuHistory(context.Background(), projectOrProductUID, deviceUID, firmwareType).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.GetDeviceDfuHistory``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetDeviceDfuHistory`: DeviceDfuHistory
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.GetDeviceDfuHistory`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |
| **deviceUID**           | **string**          | DeviceUID, e.g. &#x60;dev:864475040509284&#x60;. List with &#x60;GetDevices&#x60;.                              |
| **firmwareType**        | **string**          | Which firmware: &#x60;host&#x60; (the host microcontroller&#39;s) or &#x60;notecard&#x60;.                      |

### Other Parameters

Other parameters are passed through a pointer to a apiGetDeviceDfuHistoryRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

[**DeviceDfuHistory**](DeviceDfuHistory.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## GetDeviceDfuStatus

> DeviceDfuStatus GetDeviceDfuStatus(ctx, projectOrProductUID, deviceUID, firmwareType).Execute()

Get a device's firmware update status

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	deviceUID := "dev:000000000000000" // string | DeviceUID, e.g. `dev:864475040509284`. List with `GetDevices`.
	firmwareType := "firmwareType_example" // string | Which firmware: `host` (the host microcontroller's) or `notecard`.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.GetDeviceDfuStatus(context.Background(), projectOrProductUID, deviceUID, firmwareType).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.GetDeviceDfuStatus``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetDeviceDfuStatus`: DeviceDfuStatus
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.GetDeviceDfuStatus`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |
| **deviceUID**           | **string**          | DeviceUID, e.g. &#x60;dev:864475040509284&#x60;. List with &#x60;GetDevices&#x60;.                              |
| **firmwareType**        | **string**          | Which firmware: &#x60;host&#x60; (the host microcontroller&#39;s) or &#x60;notecard&#x60;.                      |

### Other Parameters

Other parameters are passed through a pointer to a apiGetDeviceDfuStatusRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

[**DeviceDfuStatus**](DeviceDfuStatus.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## GetDeviceFleets

> GetDeviceFleets200Response GetDeviceFleets(ctx, projectOrProductUID, deviceUID).Execute()

List a device's fleets

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	deviceUID := "dev:000000000000000" // string | DeviceUID, e.g. `dev:864475040509284`. List with `GetDevices`.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.GetDeviceFleets(context.Background(), projectOrProductUID, deviceUID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.GetDeviceFleets``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetDeviceFleets`: GetDeviceFleets200Response
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.GetDeviceFleets`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |
| **deviceUID**           | **string**          | DeviceUID, e.g. &#x60;dev:864475040509284&#x60;. List with &#x60;GetDevices&#x60;.                              |

### Other Parameters

Other parameters are passed through a pointer to a apiGetDeviceFleetsRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

[**GetDeviceFleets200Response**](GetDeviceFleets200Response.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## GetDevicesDfuHistory

> DeviceDfuHistoryPage GetDevicesDfuHistory(ctx, projectOrProductUID, firmwareType).PageSize(pageSize).PageNum(pageNum).Cursor(cursor).SortBy(sortBy).SortOrder(sortOrder).DeviceUID(deviceUID).Tag(tag).SerialNumber(serialNumber).FleetUID(fleetUID).NotecardFirmware(notecardFirmware).Location(location).HostFirmware(hostFirmware).ProductUID(productUID).Sku(sku).Execute()

List devices' firmware update history

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	firmwareType := "firmwareType_example" // string | Which firmware: `host` (the host microcontroller's) or `notecard`.
	pageSize := int32(56) // int32 | How many results to return per page. (optional) (default to 1000)
	pageNum := int32(56) // int32 | Page number, starting at 1. Can't be combined with `cursor`. (optional) (default to 1)
	cursor := "cursor_example" // string | Read in ascending modification order. Start with `0` for the beginning, or a Unix time in microseconds (inclusive), e.g. now minus 30 days. To resume, pass back `next_cursor` or `X-Next-Cursor` unchanged; its `.N` suffix ensures no row repeats or is skipped. (optional)
	sortBy := "sortBy_example" // string | Field to sort results by. (optional) (default to "captured")
	sortOrder := "sortOrder_example" // string | Sort direction: `asc` or `desc`. (optional) (default to "asc")
	deviceUID := []string{"Inner_example"} // []string | DeviceUIDs to filter by. Device and DFU calls match substrings, any case. (optional)
	tag := []string{"Inner_example"} // []string | Whole tag, any case. `*` is a wildcard and `\\*` a literal `*`; `%` and `_` are literal. (optional)
	serialNumber := []string{"Inner_example"} // []string | Serial number substring. `*` is a wildcard and `\\*` a literal `*`; `%` and `_` are literal. (optional)
	fleetUID := "fleetUID_example" // string | Limit results to this fleet (FleetUID). (optional)
	notecardFirmware := []string{"Inner_example"} // []string | Notecard firmware substring. `*` is a wildcard and `\\*` a literal `*`; `%` and `_` are literal. (optional)
	location := []string{"Inner_example"} // []string | Location substring. `*` is a wildcard and `\\*` a literal `*`; `%` and `_` are literal. (optional)
	hostFirmware := []string{"Inner_example"} // []string | Host firmware version substring. `*` is a wildcard and `\\*` a literal `*`; `%` and `_` are literal. (optional)
	productUID := []string{"Inner_example"} // []string | ProductUID substring, any case. `*` is a wildcard and `\\*` a literal `*`; `%` and `_` are literal. (optional)
	sku := []string{"Inner_example"} // []string | SKU substring. `*` is a wildcard and `\\*` a literal `*`; `%` and `_` are literal. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.GetDevicesDfuHistory(context.Background(), projectOrProductUID, firmwareType).PageSize(pageSize).PageNum(pageNum).Cursor(cursor).SortBy(sortBy).SortOrder(sortOrder).DeviceUID(deviceUID).Tag(tag).SerialNumber(serialNumber).FleetUID(fleetUID).NotecardFirmware(notecardFirmware).Location(location).HostFirmware(hostFirmware).ProductUID(productUID).Sku(sku).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.GetDevicesDfuHistory``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetDevicesDfuHistory`: DeviceDfuHistoryPage
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.GetDevicesDfuHistory`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |
| **firmwareType**        | **string**          | Which firmware: &#x60;host&#x60; (the host microcontroller&#39;s) or &#x60;notecard&#x60;.                      |

### Other Parameters

Other parameters are passed through a pointer to a apiGetDevicesDfuHistoryRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

**pageSize** | **int32** | How many results to return per page. | [default to 1000]
**pageNum** | **int32** | Page number, starting at 1. Can&#39;t be combined with &#x60;cursor&#x60;. | [default to 1]
**cursor** | **string** | Read in ascending modification order. Start with &#x60;0&#x60; for the beginning, or a Unix time in microseconds (inclusive), e.g. now minus 30 days. To resume, pass back &#x60;next_cursor&#x60; or &#x60;X-Next-Cursor&#x60; unchanged; its &#x60;.N&#x60; suffix ensures no row repeats or is skipped. |
**sortBy** | **string** | Field to sort results by. | [default to &quot;captured&quot;]
**sortOrder** | **string** | Sort direction: &#x60;asc&#x60; or &#x60;desc&#x60;. | [default to &quot;asc&quot;]
**deviceUID** | **[]string** | DeviceUIDs to filter by. Device and DFU calls match substrings, any case. |
**tag** | **[]string** | Whole tag, any case. &#x60;_&#x60; is a wildcard and &#x60;\\_&#x60; a literal &#x60;_&#x60;; &#x60;%&#x60; and &#x60;\_&#x60; are literal. |
**serialNumber** | **[]string** | Serial number substring. &#x60;_&#x60; is a wildcard and &#x60;\\_&#x60; a literal &#x60;_&#x60;; &#x60;%&#x60; and &#x60;_&#x60; are literal. |
**fleetUID** | **string** | Limit results to this fleet (FleetUID). |
**notecardFirmware** | **[]string** | Notecard firmware substring. &#x60;*&#x60; is a wildcard and &#x60;\\*&#x60; a literal &#x60;\*&#x60;; &#x60;%&#x60; and &#x60;_&#x60; are literal. |
**location** | **[]string** | Location substring. &#x60;_&#x60; is a wildcard and &#x60;\\_&#x60; a literal &#x60;_&#x60;; &#x60;%&#x60; and &#x60;\_&#x60; are literal. |
**hostFirmware** | **[]string** | Host firmware version substring. &#x60;_&#x60; is a wildcard and &#x60;\\_&#x60; a literal &#x60;_&#x60;; &#x60;%&#x60; and &#x60;_&#x60; are literal. |
**productUID** | **[]string** | ProductUID substring, any case. &#x60;*&#x60; is a wildcard and &#x60;\\*&#x60; a literal &#x60;\*&#x60;; &#x60;%&#x60; and &#x60;_&#x60; are literal. |
**sku** | **[]string** | SKU substring. &#x60;_&#x60; is a wildcard and &#x60;\\_&#x60; a literal &#x60;*&#x60;; &#x60;%&#x60; and &#x60;_&#x60; are literal. |

### Return type

[**DeviceDfuHistoryPage**](DeviceDfuHistoryPage.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## GetDevicesDfuStatus

> DeviceDfuStatusPage GetDevicesDfuStatus(ctx, projectOrProductUID, firmwareType).PageSize(pageSize).PageNum(pageNum).Cursor(cursor).SortBy(sortBy).SortOrder(sortOrder).DeviceUID(deviceUID).Tag(tag).SerialNumber(serialNumber).FleetUID(fleetUID).NotecardFirmware(notecardFirmware).Location(location).HostFirmware(hostFirmware).ProductUID(productUID).Sku(sku).Execute()

List devices' firmware status

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	firmwareType := "firmwareType_example" // string | Which firmware: `host` (the host microcontroller's) or `notecard`.
	pageSize := int32(56) // int32 | How many results to return per page. (optional) (default to 1000)
	pageNum := int32(56) // int32 | Page number, starting at 1. Can't be combined with `cursor`. (optional) (default to 1)
	cursor := "cursor_example" // string | Read in ascending modification order. Start with `0` for the beginning, or a Unix time in microseconds (inclusive), e.g. now minus 30 days. To resume, pass back `next_cursor` or `X-Next-Cursor` unchanged; its `.N` suffix ensures no row repeats or is skipped. (optional)
	sortBy := "sortBy_example" // string | Field to sort results by. (optional) (default to "captured")
	sortOrder := "sortOrder_example" // string | Sort direction: `asc` or `desc`. (optional) (default to "asc")
	deviceUID := []string{"Inner_example"} // []string | DeviceUIDs to filter by. Device and DFU calls match substrings, any case. (optional)
	tag := []string{"Inner_example"} // []string | Whole tag, any case. `*` is a wildcard and `\\*` a literal `*`; `%` and `_` are literal. (optional)
	serialNumber := []string{"Inner_example"} // []string | Serial number substring. `*` is a wildcard and `\\*` a literal `*`; `%` and `_` are literal. (optional)
	fleetUID := "fleetUID_example" // string | Limit results to this fleet (FleetUID). (optional)
	notecardFirmware := []string{"Inner_example"} // []string | Notecard firmware substring. `*` is a wildcard and `\\*` a literal `*`; `%` and `_` are literal. (optional)
	location := []string{"Inner_example"} // []string | Location substring. `*` is a wildcard and `\\*` a literal `*`; `%` and `_` are literal. (optional)
	hostFirmware := []string{"Inner_example"} // []string | Host firmware version substring. `*` is a wildcard and `\\*` a literal `*`; `%` and `_` are literal. (optional)
	productUID := []string{"Inner_example"} // []string | ProductUID substring, any case. `*` is a wildcard and `\\*` a literal `*`; `%` and `_` are literal. (optional)
	sku := []string{"Inner_example"} // []string | SKU substring. `*` is a wildcard and `\\*` a literal `*`; `%` and `_` are literal. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.GetDevicesDfuStatus(context.Background(), projectOrProductUID, firmwareType).PageSize(pageSize).PageNum(pageNum).Cursor(cursor).SortBy(sortBy).SortOrder(sortOrder).DeviceUID(deviceUID).Tag(tag).SerialNumber(serialNumber).FleetUID(fleetUID).NotecardFirmware(notecardFirmware).Location(location).HostFirmware(hostFirmware).ProductUID(productUID).Sku(sku).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.GetDevicesDfuStatus``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetDevicesDfuStatus`: DeviceDfuStatusPage
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.GetDevicesDfuStatus`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |
| **firmwareType**        | **string**          | Which firmware: &#x60;host&#x60; (the host microcontroller&#39;s) or &#x60;notecard&#x60;.                      |

### Other Parameters

Other parameters are passed through a pointer to a apiGetDevicesDfuStatusRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

**pageSize** | **int32** | How many results to return per page. | [default to 1000]
**pageNum** | **int32** | Page number, starting at 1. Can&#39;t be combined with &#x60;cursor&#x60;. | [default to 1]
**cursor** | **string** | Read in ascending modification order. Start with &#x60;0&#x60; for the beginning, or a Unix time in microseconds (inclusive), e.g. now minus 30 days. To resume, pass back &#x60;next_cursor&#x60; or &#x60;X-Next-Cursor&#x60; unchanged; its &#x60;.N&#x60; suffix ensures no row repeats or is skipped. |
**sortBy** | **string** | Field to sort results by. | [default to &quot;captured&quot;]
**sortOrder** | **string** | Sort direction: &#x60;asc&#x60; or &#x60;desc&#x60;. | [default to &quot;asc&quot;]
**deviceUID** | **[]string** | DeviceUIDs to filter by. Device and DFU calls match substrings, any case. |
**tag** | **[]string** | Whole tag, any case. &#x60;_&#x60; is a wildcard and &#x60;\\_&#x60; a literal &#x60;_&#x60;; &#x60;%&#x60; and &#x60;\_&#x60; are literal. |
**serialNumber** | **[]string** | Serial number substring. &#x60;_&#x60; is a wildcard and &#x60;\\_&#x60; a literal &#x60;_&#x60;; &#x60;%&#x60; and &#x60;_&#x60; are literal. |
**fleetUID** | **string** | Limit results to this fleet (FleetUID). |
**notecardFirmware** | **[]string** | Notecard firmware substring. &#x60;*&#x60; is a wildcard and &#x60;\\*&#x60; a literal &#x60;\*&#x60;; &#x60;%&#x60; and &#x60;_&#x60; are literal. |
**location** | **[]string** | Location substring. &#x60;_&#x60; is a wildcard and &#x60;\\_&#x60; a literal &#x60;_&#x60;; &#x60;%&#x60; and &#x60;\_&#x60; are literal. |
**hostFirmware** | **[]string** | Host firmware version substring. &#x60;_&#x60; is a wildcard and &#x60;\\_&#x60; a literal &#x60;_&#x60;; &#x60;%&#x60; and &#x60;_&#x60; are literal. |
**productUID** | **[]string** | ProductUID substring, any case. &#x60;*&#x60; is a wildcard and &#x60;\\*&#x60; a literal &#x60;\*&#x60;; &#x60;%&#x60; and &#x60;_&#x60; are literal. |
**sku** | **[]string** | SKU substring. &#x60;_&#x60; is a wildcard and &#x60;\\_&#x60; a literal &#x60;*&#x60;; &#x60;%&#x60; and &#x60;_&#x60; are literal. |

### Return type

[**DeviceDfuStatusPage**](DeviceDfuStatusPage.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## GetFirmwareInfo

> []FirmwareInfo GetFirmwareInfo(ctx, projectOrProductUID).Product(product).FirmwareType(firmwareType).Version(version).Target(target).Filename(filename).Md5(md5).Unpublished(unpublished).SortBy(sortBy).SortOrder(sortOrder).Execute()

List firmware

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	product := "product_example" // string | Only firmware whose product contains this text. (optional)
	firmwareType := "firmwareType_example" // string | Only list `host` or `notecard` firmware. Omit for both. (optional)
	version := "version_example" // string | Only firmware whose version contains this text. (optional)
	target := "target_example" // string | Only firmware whose target contains this text. (optional)
	filename := "notecard-7.2.2.16518$20240410043100.bin" // string | Only firmware whose stored filename contains this text. (optional)
	md5 := "md5_example" // string | Only firmware whose MD5 hash contains this text. (optional)
	unpublished := true // bool | If `true`, also list unpublished Notecard firmware. (optional)
	sortBy := "sortBy_example" // string | Field to sort by (optional) (default to "created")
	sortOrder := "sortOrder_example" // string | Sort order (asc for ascending, desc for descending) (optional) (default to "desc")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.GetFirmwareInfo(context.Background(), projectOrProductUID).Product(product).FirmwareType(firmwareType).Version(version).Target(target).Filename(filename).Md5(md5).Unpublished(unpublished).SortBy(sortBy).SortOrder(sortOrder).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.GetFirmwareInfo``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetFirmwareInfo`: []FirmwareInfo
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.GetFirmwareInfo`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |

### Other Parameters

Other parameters are passed through a pointer to a apiGetFirmwareInfoRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

**product** | **string** | Only firmware whose product contains this text. |
**firmwareType** | **string** | Only list &#x60;host&#x60; or &#x60;notecard&#x60; firmware. Omit for both. |
**version** | **string** | Only firmware whose version contains this text. |
**target** | **string** | Only firmware whose target contains this text. |
**filename** | **string** | Only firmware whose stored filename contains this text. |
**md5** | **string** | Only firmware whose MD5 hash contains this text. |
**unpublished** | **bool** | If &#x60;true&#x60;, also list unpublished Notecard firmware. |
**sortBy** | **string** | Field to sort by | [default to &quot;created&quot;]
**sortOrder** | **string** | Sort order (asc for ascending, desc for descending) | [default to &quot;desc&quot;]

### Return type

[**[]FirmwareInfo**](FirmwareInfo.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## GetFleet

> Fleet GetFleet(ctx, projectOrProductUID, fleetUID).Execute()

Get a fleet

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	fleetUID := "fleetUID_example" // string | FleetUID, e.g. `fleet:1042ddc5-3b2c-4cec-b1fb-d3040538094d`. List with `GetFleets`.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.GetFleet(context.Background(), projectOrProductUID, fleetUID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.GetFleet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetFleet`: Fleet
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.GetFleet`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |
| **fleetUID**            | **string**          | FleetUID, e.g. &#x60;fleet:1042ddc5-3b2c-4cec-b1fb-d3040538094d&#x60;. List with &#x60;GetFleets&#x60;.         |

### Other Parameters

Other parameters are passed through a pointer to a apiGetFleetRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

[**Fleet**](Fleet.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## GetFleetEnvironmentHierarchy

> EnvTreeJsonNode GetFleetEnvironmentHierarchy(ctx, projectOrProductUID, fleetUID).Execute()

Get a fleet's environment hierarchy

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	fleetUID := "fleetUID_example" // string | FleetUID, e.g. `fleet:1042ddc5-3b2c-4cec-b1fb-d3040538094d`. List with `GetFleets`.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.GetFleetEnvironmentHierarchy(context.Background(), projectOrProductUID, fleetUID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.GetFleetEnvironmentHierarchy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetFleetEnvironmentHierarchy`: EnvTreeJsonNode
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.GetFleetEnvironmentHierarchy`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |
| **fleetUID**            | **string**          | FleetUID, e.g. &#x60;fleet:1042ddc5-3b2c-4cec-b1fb-d3040538094d&#x60;. List with &#x60;GetFleets&#x60;.         |

### Other Parameters

Other parameters are passed through a pointer to a apiGetFleetEnvironmentHierarchyRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

[**EnvTreeJsonNode**](EnvTreeJsonNode.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## GetFleetEnvironmentVariables

> EnvironmentVariables GetFleetEnvironmentVariables(ctx, projectOrProductUID, fleetUID).Execute()

Get fleet environment variables

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	fleetUID := "fleetUID_example" // string | FleetUID, e.g. `fleet:1042ddc5-3b2c-4cec-b1fb-d3040538094d`. List with `GetFleets`.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.GetFleetEnvironmentVariables(context.Background(), projectOrProductUID, fleetUID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.GetFleetEnvironmentVariables``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetFleetEnvironmentVariables`: EnvironmentVariables
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.GetFleetEnvironmentVariables`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |
| **fleetUID**            | **string**          | FleetUID, e.g. &#x60;fleet:1042ddc5-3b2c-4cec-b1fb-d3040538094d&#x60;. List with &#x60;GetFleets&#x60;.         |

### Other Parameters

Other parameters are passed through a pointer to a apiGetFleetEnvironmentVariablesRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

[**EnvironmentVariables**](EnvironmentVariables.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## GetFleets

> GetDeviceFleets200Response GetFleets(ctx, projectOrProductUID).Execute()

List fleets

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.GetFleets(context.Background(), projectOrProductUID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.GetFleets``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetFleets`: GetDeviceFleets200Response
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.GetFleets`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |

### Other Parameters

Other parameters are passed through a pointer to a apiGetFleetsRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

[**GetDeviceFleets200Response**](GetDeviceFleets200Response.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## GetNotefileSchemas

> []NotefileSchema GetNotefileSchemas(ctx, projectOrProductUID).Execute()

List Notefile schemas

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.GetNotefileSchemas(context.Background(), projectOrProductUID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.GetNotefileSchemas``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetNotefileSchemas`: []NotefileSchema
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.GetNotefileSchemas`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |

### Other Parameters

Other parameters are passed through a pointer to a apiGetNotefileSchemasRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

[**[]NotefileSchema**](NotefileSchema.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## GetProducts

> GetProducts200Response GetProducts(ctx, projectOrProductUID).Execute()

List a project's products

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.GetProducts(context.Background(), projectOrProductUID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.GetProducts``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetProducts`: GetProducts200Response
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.GetProducts`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |

### Other Parameters

Other parameters are passed through a pointer to a apiGetProductsRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

[**GetProducts200Response**](GetProducts200Response.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## GetProject

> Project GetProject(ctx, projectOrProductUID).Execute()

Get a project

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.GetProject(context.Background(), projectOrProductUID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.GetProject``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetProject`: Project
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.GetProject`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |

### Other Parameters

Other parameters are passed through a pointer to a apiGetProjectRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

[**Project**](Project.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## GetProjectByProduct

> Project GetProjectByProduct(ctx, productUID).Execute()

Get the project for a ProductUID

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	productUID := "com.blues.airnote" // string | ProductUID, e.g. `com.blues.airnote`, with or without the `product:` prefix.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.GetProjectByProduct(context.Background(), productUID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.GetProjectByProduct``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetProjectByProduct`: Project
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.GetProjectByProduct`: %v\n", resp)
}
```

### Path Parameters

| Name           | Type                | Description                                                                                      | Notes |
| -------------- | ------------------- | ------------------------------------------------------------------------------------------------ | ----- |
| **ctx**        | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                      |
| **productUID** | **string**          | ProductUID, e.g. &#x60;com.blues.airnote&#x60;, with or without the &#x60;product:&#x60; prefix. |

### Other Parameters

Other parameters are passed through a pointer to a apiGetProjectByProductRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

[**Project**](Project.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## GetProjectEnvironmentHierarchy

> EnvTreeJsonNode GetProjectEnvironmentHierarchy(ctx, projectOrProductUID).Execute()

Get the project environment hierarchy

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.GetProjectEnvironmentHierarchy(context.Background(), projectOrProductUID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.GetProjectEnvironmentHierarchy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetProjectEnvironmentHierarchy`: EnvTreeJsonNode
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.GetProjectEnvironmentHierarchy`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |

### Other Parameters

Other parameters are passed through a pointer to a apiGetProjectEnvironmentHierarchyRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

[**EnvTreeJsonNode**](EnvTreeJsonNode.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## GetProjectEnvironmentVariables

> EnvironmentVariables GetProjectEnvironmentVariables(ctx, projectOrProductUID).Execute()

Get project environment variables

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.GetProjectEnvironmentVariables(context.Background(), projectOrProductUID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.GetProjectEnvironmentVariables``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetProjectEnvironmentVariables`: EnvironmentVariables
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.GetProjectEnvironmentVariables`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |

### Other Parameters

Other parameters are passed through a pointer to a apiGetProjectEnvironmentVariablesRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

[**EnvironmentVariables**](EnvironmentVariables.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## GetProjectMembers

> GetProjectMembers200Response GetProjectMembers(ctx, projectOrProductUID).Execute()

List project members

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.GetProjectMembers(context.Background(), projectOrProductUID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.GetProjectMembers``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetProjectMembers`: GetProjectMembers200Response
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.GetProjectMembers`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |

### Other Parameters

Other parameters are passed through a pointer to a apiGetProjectMembersRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

[**GetProjectMembers200Response**](GetProjectMembers200Response.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## GetProjectSecrets

> GetProjectSecretsResponse GetProjectSecrets(ctx, projectOrProductUID).Execute()

List project secrets

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.GetProjectSecrets(context.Background(), projectOrProductUID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.GetProjectSecrets``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetProjectSecrets`: GetProjectSecretsResponse
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.GetProjectSecrets`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |

### Other Parameters

Other parameters are passed through a pointer to a apiGetProjectSecretsRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

### Return type

[**GetProjectSecretsResponse**](GetProjectSecretsResponse.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## GetProjects

> GetProjects200Response GetProjects(ctx).Execute()

List projects

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.GetProjects(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.GetProjects``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetProjects`: GetProjects200Response
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.GetProjects`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetProjectsRequest struct via the builder pattern

### Return type

[**GetProjects200Response**](GetProjects200Response.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## PerformDfuAction

> PerformDfuAction(ctx, projectOrProductUID, firmwareType, action).DeviceUID(deviceUID).Tag(tag).SerialNumber(serialNumber).FleetUID(fleetUID).NotecardFirmware(notecardFirmware).Location(location).HostFirmware(hostFirmware).ProductUID(productUID).Sku(sku).DfuActionRequest(dfuActionRequest).Execute()

Start or cancel firmware updates

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	firmwareType := "firmwareType_example" // string | Which firmware: `host` (the host microcontroller's) or `notecard`.
	action := "action_example" // string | - `update`: start updating to the firmware in `filename` - `cancel`: cancel any update in progress
	deviceUID := []string{"Inner_example"} // []string | DeviceUIDs to filter by. Device and DFU calls match substrings, any case. (optional)
	tag := []string{"Inner_example"} // []string | Whole tag, any case. `*` is a wildcard and `\\*` a literal `*`; `%` and `_` are literal. (optional)
	serialNumber := []string{"Inner_example"} // []string | Serial number substring. `*` is a wildcard and `\\*` a literal `*`; `%` and `_` are literal. (optional)
	fleetUID := "fleetUID_example" // string | Limit results to this fleet (FleetUID). (optional)
	notecardFirmware := []string{"Inner_example"} // []string | Notecard firmware substring. `*` is a wildcard and `\\*` a literal `*`; `%` and `_` are literal. (optional)
	location := []string{"Inner_example"} // []string | Location substring. `*` is a wildcard and `\\*` a literal `*`; `%` and `_` are literal. (optional)
	hostFirmware := []string{"Inner_example"} // []string | Host firmware version substring. `*` is a wildcard and `\\*` a literal `*`; `%` and `_` are literal. (optional)
	productUID := []string{"Inner_example"} // []string | ProductUID substring, any case. `*` is a wildcard and `\\*` a literal `*`; `%` and `_` are literal. (optional)
	sku := []string{"Inner_example"} // []string | SKU substring. `*` is a wildcard and `\\*` a literal `*`; `%` and `_` are literal. (optional)
	dfuActionRequest := *openapiclient.NewDfuActionRequest() // DfuActionRequest | Which firmware in the case of an update action (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ProjectAPI.PerformDfuAction(context.Background(), projectOrProductUID, firmwareType, action).DeviceUID(deviceUID).Tag(tag).SerialNumber(serialNumber).FleetUID(fleetUID).NotecardFirmware(notecardFirmware).Location(location).HostFirmware(hostFirmware).ProductUID(productUID).Sku(sku).DfuActionRequest(dfuActionRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.PerformDfuAction``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                                      | Notes |
| ----------------------- | ------------------- | -------------------------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                                      |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs.                  |
| **firmwareType**        | **string**          | Which firmware: &#x60;host&#x60; (the host microcontroller&#39;s) or &#x60;notecard&#x60;.                                       |
| **action**              | **string**          | - &#x60;update&#x60;: start updating to the firmware in &#x60;filename&#x60; - &#x60;cancel&#x60;: cancel any update in progress |

### Other Parameters

Other parameters are passed through a pointer to a apiPerformDfuActionRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

**deviceUID** | **[]string** | DeviceUIDs to filter by. Device and DFU calls match substrings, any case. |
**tag** | **[]string** | Whole tag, any case. &#x60;_&#x60; is a wildcard and &#x60;\\_&#x60; a literal &#x60;_&#x60;; &#x60;%&#x60; and &#x60;\_&#x60; are literal. |
**serialNumber** | **[]string** | Serial number substring. &#x60;_&#x60; is a wildcard and &#x60;\\_&#x60; a literal &#x60;_&#x60;; &#x60;%&#x60; and &#x60;_&#x60; are literal. |
**fleetUID** | **string** | Limit results to this fleet (FleetUID). |
**notecardFirmware** | **[]string** | Notecard firmware substring. &#x60;*&#x60; is a wildcard and &#x60;\\*&#x60; a literal &#x60;\*&#x60;; &#x60;%&#x60; and &#x60;_&#x60; are literal. |
**location** | **[]string** | Location substring. &#x60;_&#x60; is a wildcard and &#x60;\\_&#x60; a literal &#x60;_&#x60;; &#x60;%&#x60; and &#x60;\_&#x60; are literal. |
**hostFirmware** | **[]string** | Host firmware version substring. &#x60;_&#x60; is a wildcard and &#x60;\\_&#x60; a literal &#x60;_&#x60;; &#x60;%&#x60; and &#x60;_&#x60; are literal. |
**productUID** | **[]string** | ProductUID substring, any case. &#x60;*&#x60; is a wildcard and &#x60;\\*&#x60; a literal &#x60;\*&#x60;; &#x60;%&#x60; and &#x60;_&#x60; are literal. |
**sku** | **[]string** | SKU substring. &#x60;_&#x60; is a wildcard and &#x60;\\_&#x60; a literal &#x60;*&#x60;; &#x60;%&#x60; and &#x60;_&#x60; are literal. |
**dfuActionRequest** | [**DfuActionRequest**](DfuActionRequest.md) | Which firmware in the case of an update action |

### Return type

(empty response body)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## SetFleetEnvironmentVariables

> EnvironmentVariables SetFleetEnvironmentVariables(ctx, projectOrProductUID, fleetUID).EnvironmentVariables(environmentVariables).Execute()

Set fleet environment variables

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	fleetUID := "fleetUID_example" // string | FleetUID, e.g. `fleet:1042ddc5-3b2c-4cec-b1fb-d3040538094d`. List with `GetFleets`.
	environmentVariables := *openapiclient.NewEnvironmentVariables(map[string]string{"key": "Inner_example"}) // EnvironmentVariables | The variables to add or change, and optional notes.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.SetFleetEnvironmentVariables(context.Background(), projectOrProductUID, fleetUID).EnvironmentVariables(environmentVariables).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.SetFleetEnvironmentVariables``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetFleetEnvironmentVariables`: EnvironmentVariables
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.SetFleetEnvironmentVariables`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |
| **fleetUID**            | **string**          | FleetUID, e.g. &#x60;fleet:1042ddc5-3b2c-4cec-b1fb-d3040538094d&#x60;. List with &#x60;GetFleets&#x60;.         |

### Other Parameters

Other parameters are passed through a pointer to a apiSetFleetEnvironmentVariablesRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

**environmentVariables** | [**EnvironmentVariables**](EnvironmentVariables.md) | The variables to add or change, and optional notes. |

### Return type

[**EnvironmentVariables**](EnvironmentVariables.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## SetGlobalEventTransformation

> SetGlobalEventTransformation(ctx, projectOrProductUID).Body(body).Execute()

Set the global event transformation

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	body := "body_example" // string | JSONata expression as plain text. An empty body clears the transformation.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ProjectAPI.SetGlobalEventTransformation(context.Background(), projectOrProductUID).Body(body).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.SetGlobalEventTransformation``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |

### Other Parameters

Other parameters are passed through a pointer to a apiSetGlobalEventTransformationRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

**body** | **string** | JSONata expression as plain text. An empty body clears the transformation. |

### Return type

(empty response body)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: text/plain
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## SetProjectEnvironmentVariables

> EnvironmentVariables SetProjectEnvironmentVariables(ctx, projectOrProductUID).EnvironmentVariables(environmentVariables).Execute()

Set project environment variables

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	environmentVariables := *openapiclient.NewEnvironmentVariables(map[string]string{"key": "Inner_example"}) // EnvironmentVariables |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.SetProjectEnvironmentVariables(context.Background(), projectOrProductUID).EnvironmentVariables(environmentVariables).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.SetProjectEnvironmentVariables``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetProjectEnvironmentVariables`: EnvironmentVariables
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.SetProjectEnvironmentVariables`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |

### Other Parameters

Other parameters are passed through a pointer to a apiSetProjectEnvironmentVariablesRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

**environmentVariables** | [**EnvironmentVariables**](EnvironmentVariables.md) | |

### Return type

[**EnvironmentVariables**](EnvironmentVariables.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## UpdateFirmware

> FirmwareInfo UpdateFirmware(ctx, projectOrProductUID, firmwareType, filename).UpdateHostFirmwareRequest(updateHostFirmwareRequest).Execute()

Update host firmware metadata

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	firmwareType := "firmwareType_example" // string |
	filename := "filename_example" // string |
	updateHostFirmwareRequest := *openapiclient.NewUpdateHostFirmwareRequest() // UpdateHostFirmwareRequest | Firmware metadata fields to update. All fields are optional; only provided fields will be updated.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.UpdateFirmware(context.Background(), projectOrProductUID, firmwareType, filename).UpdateHostFirmwareRequest(updateHostFirmwareRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.UpdateFirmware``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateFirmware`: FirmwareInfo
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.UpdateFirmware`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |
| **firmwareType**        | **string**          |                                                                                                                 |
| **filename**            | **string**          |                                                                                                                 |

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateFirmwareRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

**updateHostFirmwareRequest** | [**UpdateHostFirmwareRequest**](UpdateHostFirmwareRequest.md) | Firmware metadata fields to update. All fields are optional; only provided fields will be updated. |

### Return type

[**FirmwareInfo**](FirmwareInfo.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## UpdateFleet

> Fleet UpdateFleet(ctx, projectOrProductUID, fleetUID).UpdateFleetRequest(updateFleetRequest).Execute()

Update a fleet

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	fleetUID := "fleetUID_example" // string | FleetUID, e.g. `fleet:1042ddc5-3b2c-4cec-b1fb-d3040538094d`. List with `GetFleets`.
	updateFleetRequest := *openapiclient.NewUpdateFleetRequest() // UpdateFleetRequest | The fields to change. Fields left out keep their values, except `smart_rule_enabled`.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.UpdateFleet(context.Background(), projectOrProductUID, fleetUID).UpdateFleetRequest(updateFleetRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.UpdateFleet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateFleet`: Fleet
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.UpdateFleet`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |
| **fleetUID**            | **string**          | FleetUID, e.g. &#x60;fleet:1042ddc5-3b2c-4cec-b1fb-d3040538094d&#x60;. List with &#x60;GetFleets&#x60;.         |

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateFleetRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

**updateFleetRequest** | [**UpdateFleetRequest**](UpdateFleetRequest.md) | The fields to change. Fields left out keep their values, except &#x60;smart_rule_enabled&#x60;. |

### Return type

[**Fleet**](Fleet.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## UpdateProjectSecret

> ProjectSecret UpdateProjectSecret(ctx, projectOrProductUID, secretName).UpdateProjectSecretRequest(updateProjectSecretRequest).Execute()

Update a project secret

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	secretName := "secretName_example" // string | Name of the secret, as listed by `GetProjectSecrets`.
	updateProjectSecretRequest := *openapiclient.NewUpdateProjectSecretRequest("Value_example") // UpdateProjectSecretRequest |

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.UpdateProjectSecret(context.Background(), projectOrProductUID, secretName).UpdateProjectSecretRequest(updateProjectSecretRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.UpdateProjectSecret``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateProjectSecret`: ProjectSecret
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.UpdateProjectSecret`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |
| **secretName**          | **string**          | Name of the secret, as listed by &#x60;GetProjectSecrets&#x60;.                                                 |

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateProjectSecretRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

**updateProjectSecretRequest** | [**UpdateProjectSecretRequest**](UpdateProjectSecretRequest.md) | |

### Return type

[**ProjectSecret**](ProjectSecret.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

## UploadFirmware

> FirmwareInfo UploadFirmware(ctx, projectOrProductUID, firmwareType, filename).Body(body).Version(version).Notes(notes).Execute()

Upload firmware

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	firmwareType := "firmwareType_example" // string | Which firmware: `host` (the host microcontroller's) or `notecard`.
	filename := "filename_example" // string | Name to store the file under. Notehub adds `$` and a timestamp before the extension, except for a Notecard firmware name that already contains `$`.
	body := os.NewFile(1234, "some_file") // *os.File | contents of the firmware binary
	version := "version_example" // string | Firmware version (optional). If not provided, the version will be extracted from firmware binary if available, otherwise left empty (optional)
	notes := "notes_example" // string | Optional notes describing what's different about this firmware version (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProjectAPI.UploadFirmware(context.Background(), projectOrProductUID, firmwareType, filename).Body(body).Version(version).Notes(notes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProjectAPI.UploadFirmware``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UploadFirmware`: FirmwareInfo
	fmt.Fprintf(os.Stdout, "Response from `ProjectAPI.UploadFirmware`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                                                                             | Notes |
| ----------------------- | ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                                                                             |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs.                                                         |
| **firmwareType**        | **string**          | Which firmware: &#x60;host&#x60; (the host microcontroller&#39;s) or &#x60;notecard&#x60;.                                                                              |
| **filename**            | **string**          | Name to store the file under. Notehub adds &#x60;$&#x60; and a timestamp before the extension, except for a Notecard firmware name that already contains &#x60;$&#x60;. |

### Other Parameters

Other parameters are passed through a pointer to a apiUploadFirmwareRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

**body** | ***os.File** | contents of the firmware binary |
**version** | **string** | Firmware version (optional). If not provided, the version will be extracted from firmware binary if available, otherwise left empty |
**notes** | **string** | Optional notes describing what&#39;s different about this firmware version |

### Return type

[**FirmwareInfo**](FirmwareInfo.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: application/octet-stream
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)
