# Filter

## Properties

| Name                | Type                    | Description                                                                                                                                                                                                                                                                                                                                 | Notes      |
| ------------------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| **Files**           | Pointer to **[]string** | Notefile names to include or exclude, e.g. &#x60;sensors.qo&#x60;. Names must match exactly; wildcards aren&#39;t supported.                                                                                                                                                                                                                | [optional] |
| **SystemNotefiles** | Pointer to **bool**     | If true, system notefiles such as &#x60;_session.qo&#x60;, &#x60;_health.qo&#x60; and &#x60;_log.qo&#x60; are also included or excluded, per &#x60;type&#x60;.                                                                                                                                                                              | [optional] |
| **Type**            | Pointer to **string**   | How &#x60;files&#x60; is applied. Omitted means &#x60;all&#x60;, even if &#x60;files&#x60; is set. - &#x60;all&#x60;: every notefile; &#x60;files&#x60; and &#x60;system_notefiles&#x60; are ignored - &#x60;include&#x60;: only the notefiles in &#x60;files&#x60; - &#x60;exclude&#x60;: every notefile except those in &#x60;files&#x60; | [optional] |

## Methods

### NewFilter

`func NewFilter() *Filter`

NewFilter instantiates a new Filter object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFilterWithDefaults

`func NewFilterWithDefaults() *Filter`

NewFilterWithDefaults instantiates a new Filter object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFiles

`func (o *Filter) GetFiles() []string`

GetFiles returns the Files field if non-nil, zero value otherwise.

### GetFilesOk

`func (o *Filter) GetFilesOk() (*[]string, bool)`

GetFilesOk returns a tuple with the Files field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFiles

`func (o *Filter) SetFiles(v []string)`

SetFiles sets Files field to given value.

### HasFiles

`func (o *Filter) HasFiles() bool`

HasFiles returns a boolean if a field has been set.

### GetSystemNotefiles

`func (o *Filter) GetSystemNotefiles() bool`

GetSystemNotefiles returns the SystemNotefiles field if non-nil, zero value otherwise.

### GetSystemNotefilesOk

`func (o *Filter) GetSystemNotefilesOk() (*bool, bool)`

GetSystemNotefilesOk returns a tuple with the SystemNotefiles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSystemNotefiles

`func (o *Filter) SetSystemNotefiles(v bool)`

SetSystemNotefiles sets SystemNotefiles field to given value.

### HasSystemNotefiles

`func (o *Filter) HasSystemNotefiles() bool`

HasSystemNotefiles returns a boolean if a field has been set.

### GetType

`func (o *Filter) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *Filter) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *Filter) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *Filter) HasType() bool`

HasType returns a boolean if a field has been set.

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
