# DescriptionRecordList

## Properties

| Name             | Type                                            | Description                                           | Notes |
| ---------------- | ----------------------------------------------- | ----------------------------------------------------- | ----- |
| **Descriptions** | [**[]DescriptionRecord**](DescriptionRecord.md) | Metadata for each description record, sorted by name. |

## Methods

### NewDescriptionRecordList

`func NewDescriptionRecordList(descriptions []DescriptionRecord, ) *DescriptionRecordList`

NewDescriptionRecordList instantiates a new DescriptionRecordList object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDescriptionRecordListWithDefaults

`func NewDescriptionRecordListWithDefaults() *DescriptionRecordList`

NewDescriptionRecordListWithDefaults instantiates a new DescriptionRecordList object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDescriptions

`func (o *DescriptionRecordList) GetDescriptions() []DescriptionRecord`

GetDescriptions returns the Descriptions field if non-nil, zero value otherwise.

### GetDescriptionsOk

`func (o *DescriptionRecordList) GetDescriptionsOk() (*[]DescriptionRecord, bool)`

GetDescriptionsOk returns a tuple with the Descriptions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescriptions

`func (o *DescriptionRecordList) SetDescriptions(v []DescriptionRecord)`

SetDescriptions sets Descriptions field to given value.

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
