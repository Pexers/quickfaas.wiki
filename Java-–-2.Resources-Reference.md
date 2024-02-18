# Storage
### StorageQf
#### Package: `quickfaas.resources.storage.StorageQf`
| Modifier & Type | Method & Description |
| --- | --- |
| **static [BucketQf](https://github.com/Pexers/quickfaas-essentials/wiki/Java-%E2%80%93-2.Resources-Reference#bucketqf)**<br/>&ensp; | **newBucket(String bucketName)**<br/>Returns a reference to a new object of type [BucketQf](https://github.com/Pexers/quickfaas-essentials/wiki/Java-%E2%80%93-2.Resources-Reference#bucketqf). |

### BucketQf
#### Package: `quickfaas.resources.storage.BucketQf`
| Modifier & Type | Method & Description |
| --- | --- |
| **void**<br/>&ensp; | **createBlob(String blobName, byte[] content, String contentType)**<br/>Creates a new blob in the referenced bucket. |
| **byte[]**<br/>&ensp; | **readBlob(String blobName)**<br/>Returns all the bytes of a blob contained in the referenced bucket. |
| **List&lt;String>**<br/>&ensp; | **listBlobs()**<br/>Retrieves a list of blobs contained in the referenced bucket. |
