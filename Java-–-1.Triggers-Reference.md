# HTTP
### HttpRequestQf
#### Package: `quickfaas.triggers.http.HttpRequestQf`
| Modifier & Type | Method & Description |
| --- | --- |
| **String**<br/>&ensp; | **getBody()**<br/>Returns the request body. |
| **String**<br/>&ensp; | **getContentType()**<br/>Returns the value set by the Content-Type header. Example: `application/json`, `text/plain`, etc. |
| **[JsonElement](https://www.javadoc.io/doc/com.google.code.gson/gson/latest/com.google.gson/com/google/gson/JsonElement.html)**<br/>&ensp; | **getFromJsonBody(String property)**<br/>Returns the element associated with the JSON property specified in the request body.<br/>To use this method, the Content-Type header must be `application/json`. |
| **String**<br/>&ensp; | **getHttpMethod()**<br/>Returns the HTTP method utilized to do the request. |
| **String**<br/>&ensp; | **getQueryParameter(String parameter)**<br/>Returns the value of the given query parameter.  |

### HttpResponseQf
#### Package: `quickfaas.triggers.http.HttpResponseQf`
| Modifier & Type | Method & Description |
| --- | --- |
| **void**<br/>&ensp; | **appendHeader(String header, String value)**<br/>Set a header to the request. |
| **void**<br/>&ensp; | **send(int status, String body)**<br/>Sends a response to the received request. |
| **void**<br/>&ensp; | **setContentType(String contentType)**<br/>Sets a value to the Content-Type header. |
 
# Storage
### BlobQf
#### Package: `quickfaas.triggers.storage.BlobQf`
| Modifier & Type | Method & Description |
| --- | --- |
| **String**<br/>&ensp; | **getName()**<br/>Returns the blob name. |

### BucketEventQf
#### Package: `quickfaas.triggers.storage.BucketEventQf`
| Modifier & Type | Method & Description |
| --- | --- |
| **String**<br/>&ensp; | **getBucketName()**<br/>Returns the bucket name where the event occurred. |
| **[EventTypeQf](https://github.com/Pexers/quickfaas-essentials/wiki/Java-%E2%80%93-1.Triggers-Reference#eventtypeqf)**<br/>&ensp; | **getType()**<br/>Returns the event type that occurred.|

### EventTypeQf
#### Package: `quickfaas.triggers.storage.EventTypeQf`
| Constant | Description |
| :---: | --- |
| **CREATE** | When a new blob is created. |
| **DELETE** | When a blob is permanently deleted. |
| **UPDATE** | When a blob is updated. |
| **CUSTOM** | When none of the above event types occurred. |