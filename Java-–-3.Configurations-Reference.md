### ConfigurationsQf
#### Package: `quickfaas.configurations.ConfigurationsQf`
| Modifier & Type | Method & Description |
| --- | --- |
| **static [JsonElement](https://www.javadoc.io/doc/com.google.code.gson/gson/latest/com.google.gson/com/google/gson/JsonElement.html)**<br/>&ensp; | **getConfiguration(String property)**<br/>Returns the element associated with the JSON property specified in the configurations file.<br/>If the property was not found, a [NoSuchConfigurationException](https://github.com/Pexers/quickfaas-essentials/wiki/Java-%E2%80%93-3.Configurations-Reference#nosuchconfigurationexception) will result. |

### NoSuchConfigurationException
#### Package: `quickfaas.configurations.exceptions.NoSuchConfigurationException`
Indicates that the JSON property was not found in the configurations file.