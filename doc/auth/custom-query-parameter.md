
# Custom Query Parameter



Documentation for accessing and setting credentials for ApiKeyAuth.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| access_key | `String` | Your AviationStack API access key | `accessKey` | `getAccessKey()` |



**Note:** Auth credentials can be set using `customQueryAuthenticationCredentials` in the client builder and accessed through `getCustomQueryAuthenticationCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```java
import com.aviationstack.api.AviationstackClient;
import com.aviationstack.api.authentication.CustomQueryAuthenticationModel;

public class Program {
    public static void main(String[] args) {
        AviationstackClient client = new AviationstackClient.Builder()
            .customQueryAuthenticationCredentials(new CustomQueryAuthenticationModel.Builder(
                    "access_key"
                )
                .build())
            .build();
    }
}
```


