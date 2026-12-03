# OauthApi

All URIs are relative to *https://secure.ultracart.com/rest/v2*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**oauthAccessToken**](OauthApi.md#oauthAccessToken) | **POST** /oauth/token | Exchange authorization code for access token. |
| [**oauthDeviceAuthorize**](OauthApi.md#oauthDeviceAuthorize) | **POST** /oauth/device/authorize | Initiate a device authorization flow. |
| [**oauthMe**](OauthApi.md#oauthMe) | **GET** /oauth/me | Identify the merchant account this access token belongs to. |
| [**oauthRevoke**](OauthApi.md#oauthRevoke) | **POST** /oauth/revoke | Revoke this OAuth application. |


<a name="oauthAccessToken"></a>
# **oauthAccessToken**
> OauthTokenResponse oauthAccessToken(clientId, grantType, code, redirectUri, refreshToken, deviceCode)

Exchange authorization code for access token.

The final leg in the OAuth process which exchanges the specified access token for the access code needed to make API calls. 

### Example

```java
package oauth;

import com.ultracart.admin.v2.OauthApi;
import com.ultracart.admin.v2.models.*;
import com.ultracart.admin.v2.util.ApiException;
import common.Constants;

public class OauthAccessToken {
    /*
     * The first step in implementing an OAuth authorization to your UltraCart Developer Application is
     * creating a Client ID and Secret. See the following doc for instructions on doing so:
     * https://ultracart.atlassian.net/wiki/spaces/ucdoc/pages/3488907265/Developer+Applications+-+Creating+a+Client+ID+and+Secret+for+an+OAuth+Application
     * 
     * The second step is to construct an authorize url for your customers to follow and authorize your application.
     * See the oauthAuthorize.php for an example on constructing that url.
     * 
     * This method, OAuth.oauthAccessToken() will be called from within your redirect script, i.e. that web page the
     * customer is redirected to by UltraCart after successfully authorizing your application.
     * 
     * This example illustrates how to retrieve the code parameter and exchange it for an access_token and refresh_token.
     * 
     * Once you have your Client ID and Secret created, our OAuth security follows the industry standards.
     * 1. Construct an authorize url for your customers.
     * 2. Your customers will follow the link and authorize your application.
     * 3. Store their oauth credentials as best fits your application.
     * 
     * Parameters this script should expect:
     * code -> used to exchange for an access token
     * state -> whatever you passed in your authorize url
     * error -> if you have a problem with your application configure. Possible values are:
     *     invalid_request -> your authorize url has expired
     *     access_denied -> user said 'no' and did not grant access.
     * 
     * Parameters you will use to retrieve a token:
     * code -> the value provided as a query parameter from UltraCart, required if grant_type is 'authorization_code'
     * client_id -> your client id (see doc link at top of this file)
     * grant_type -> 'authorization_code' or 'refresh_token'
     * redirect_url -> The URI that you redirect the browser to start the authorization process
     * refresh_token -> if grant_type = 'refresh_token', you have to provide the refresh token. makes sense, yes?
     * 
     * See OauthTokenResponse for fields that are returned from this call.
     * All SDKs have the same field names with slight differences in capitalization and underscores.
     * https://github.com/UltraCart/rest_api_v2_sdk_csharp/blob/master/src/com.ultracart.admin.v2/Model/OauthTokenResponse.cs
     */
    public static void execute() throws ApiException {
        String clientId = "5e31ce86e17f02015a35257c47151544";  // this is given to you when you create your application (see the doc link above)
        String grantType = "authorization_code";
        String redirectUrl = "https://www.mywebsite.com/oauth/redirect_here.php";
        String state = "denmark";  // this is whatever you used when you created your authorize url (see oauthAuthorize.php)

        // Note: You'll need to implement your own method to get the code from query parameters
        String code = null; // HttpContext equivalent needs to be implemented
        String refreshToken = null;
        String deviceCode = null; // only used for the device authorization grant

        OauthApi oauthApi = new OauthApi(Constants.API_KEY, Constants.VERIFY_SSL_FLAG, Constants.DEBUG_MODE);
        OauthTokenResponse apiResponse = oauthApi.oauthAccessToken(clientId, grantType, code, redirectUrl, refreshToken, deviceCode);

        // apiResponse is an OauthTokenResponse object
        String newRefreshToken = apiResponse.getRefreshToken();
        String expiresIn = apiResponse.getExpiresIn();
    }
}
```


### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **clientId** | **String**| The OAuth application client_id. | |
| **grantType** | **String**| Type of grant | |
| **code** | **String**| Authorization code received back from the browser redirect | [optional] |
| **redirectUri** | **String**| The URI that you redirect the browser to start the authorization process | [optional] |
| **refreshToken** | **String**| The refresh token received during the original grant_type&#x3D;authorization_code that can be used to return a new access token | [optional] |
| **deviceCode** | **String**| The device code received from /oauth/device/authorize | [optional] |

### Return type

[**OauthTokenResponse**](OauthTokenResponse.md)

### Authorization

[ultraCartBrowserApiKey](../README.md#ultraCartBrowserApiKey), [ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

 - **Content-Type**: application/x-www-form-urlencoded
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

<a name="oauthDeviceAuthorize"></a>
# **oauthDeviceAuthorize**
> OauthDeviceAuthorizationResponse oauthDeviceAuthorize(clientId, scope)

Initiate a device authorization flow.

Initiates the device authorization flow by returning a device code and user code. The device displays the user code to the merchant, who visits the verification URI to approve the request. RFC 8628. 

### Example

```java
package oauth;

import com.ultracart.admin.v2.OauthApi;
import com.ultracart.admin.v2.models.OauthDeviceAuthorizationResponse;
import com.ultracart.admin.v2.util.ApiException;
import common.Constants;

public class OauthDeviceAuthorize {
    /*
     * oauthDeviceAuthorize starts an RFC 8628 device authorization flow for your UltraCart Developer
     * Application.  Use it for devices or tools that cannot host a browser redirect (command line tools,
     * desktop apps, hardware).
     *
     * 1. oauthDeviceAuthorize -> returns a device_code and a user_code.
     * 2. Display the user_code to the merchant, who visits verification_uri (or verification_uri_complete)
     *    and approves the request.
     * 3. Poll oauthAccessToken with grant_type 'urn:ietf:params:oauth:grant-type:device_code' and the
     *    device_code, waiting 'interval' seconds between attempts, until an access token is issued.
     *
     * Parameters:
     * clientId -> your OAuth application client_id (see the doc link below).
     * scope -> the application-level scope, for example 'crm' or 'ultraship'.
     *
     * Caveats:
     * - This call creates a pending device authorization on the server.  The device_code and user_code
     *   expire after expires_in seconds.
     *
     * The first step in implementing an OAuth authorization to your UltraCart Developer Application is
     * creating a Client ID and Secret. See the following doc for instructions on doing so:
     * https://ultracart.atlassian.net/wiki/spaces/ucdoc/pages/3488907265/Developer+Applications+-+Creating+a+Client+ID+and+Secret+for+an+OAuth+Application
     */
    public static void execute() {
        System.out.println("--- " + OauthDeviceAuthorize.class.getSimpleName() + " ---");

        String clientId = "5e31ce86e17f02015a35257c47151544"; // this is given to you when you create your application (see the doc link above)
        String scope = "crm";

        try {
            OauthApi oauthApi = new OauthApi(Constants.API_KEY, Constants.VERIFY_SSL_FLAG, Constants.DEBUG_MODE);

            OauthDeviceAuthorizationResponse apiResponse = oauthApi.oauthDeviceAuthorize(clientId, scope);

            String deviceCode = apiResponse.getDeviceCode(); // keep this private, you poll oauthAccessToken with it
            String userCode = apiResponse.getUserCode(); // show this to the merchant
            String verificationUri = apiResponse.getVerificationUri();
            String verificationUriComplete = apiResponse.getVerificationUriComplete(); // the uri with the user code pre-filled
            Integer expiresIn = apiResponse.getExpiresIn(); // seconds until the codes expire
            Integer interval = apiResponse.getInterval(); // minimum seconds to wait between polling requests

            System.out.println("Visit " + verificationUri + " and enter the code " + userCode);
            System.out.println("Or visit " + verificationUriComplete);
        } catch (ApiException ex) {
            System.out.println("Error: " + ex.getMessage());
            System.out.println(ex.getResponseBody());
            ex.printStackTrace();
        }
    }
}
```


### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **clientId** | **String**| The OAuth application client_id. | |
| **scope** | **String**| The application-level scope (e.g., crm, ultraship). | |

### Return type

[**OauthDeviceAuthorizationResponse**](OauthDeviceAuthorizationResponse.md)

### Authorization

[ultraCartBrowserApiKey](../README.md#ultraCartBrowserApiKey), [ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

 - **Content-Type**: application/x-www-form-urlencoded
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

<a name="oauthMe"></a>
# **oauthMe**
> oauthMe()

Identify the merchant account this access token belongs to.

Returns the UltraCart merchant account that authorized your application, along with the permissions that were granted.  Call it immediately after exchanging your authorization code so you can display the connected account to your user and map it within your own system.  Any OAuth access token may call this endpoint regardless of the permissions it holds.  The granted permissions are the ones the merchant approved, which may be narrower than the permissions your application currently requests, because permissions are recorded when the merchant authorizes and do not change afterwards.  If you add a permission to your application, already connected merchants keep the permissions they originally approved until they authorize again, so read this list rather than assuming your application&#39;s configured permissions. 

### Example

```java
package oauth;

import com.ultracart.admin.v2.OauthApi;
import com.ultracart.admin.v2.util.ApiException;
import common.Constants;

public class OauthMe {
    /*
     * oauthMe identifies the UltraCart merchant account that authorized your Developer Application, along
     * with the permissions that were granted.  Call it right after exchanging your authorization code (see
     * OauthAccessToken.java) so you can show the connected account to your user and map it in your system.
     *
     * This call takes no parameters and is read-only.
     *
     * Caveats:
     * - This endpoint requires an OAuth access token.  Any OAuth access token may call it regardless of the
     *   permissions it holds.  A simple API key is not accepted, so configure your api client with the
     *   access token returned by oauthAccessToken before calling it.
     * - The granted permissions are the ones the merchant approved when they authorized your application.
     *   They may be narrower than what your application requests today, so read this list rather than
     *   assuming your configured permissions.
     * - The SDK declares no response model for this call, so the method returns void.  The JSON body is
     *   only visible in the raw HTTP response.
     *
     * The first step in implementing an OAuth authorization to your UltraCart Developer Application is
     * creating a Client ID and Secret. See the following doc for instructions on doing so:
     * https://ultracart.atlassian.net/wiki/spaces/ucdoc/pages/3488907265/Developer+Applications+-+Creating+a+Client+ID+and+Secret+for+an+OAuth+Application
     */
    public static void execute() {
        System.out.println("--- " + OauthMe.class.getSimpleName() + " ---");

        try {
            OauthApi oauthApi = new OauthApi(Constants.API_KEY, Constants.VERIFY_SSL_FLAG, Constants.DEBUG_MODE);

            oauthApi.oauthMe();

            System.out.println("oauthMe call succeeded.");
        } catch (ApiException ex) {
            System.out.println("Error: " + ex.getMessage());
            System.out.println(ex.getResponseBody());
            ex.printStackTrace();
        }
    }
}
```


### Parameters
This endpoint does not need any parameter.

### Return type

null (empty response body)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |
| **401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

<a name="oauthRevoke"></a>
# **oauthRevoke**
> OauthRevokeSuccessResponse oauthRevoke(clientId, token)

Revoke this OAuth application.

Revokes the OAuth application associated with the specified client_id and token. 

### Example

```java
package oauth;

import com.ultracart.admin.v2.OauthApi;
import com.ultracart.admin.v2.models.*;
import com.ultracart.admin.v2.util.ApiException;
import common.Constants;

public class OauthRevoke {
   /*
    * This is a last feature of the UltraCart OAuth Security Implementation.
    * oauthRevoke is used to kill an access token.
    * Call this method when a customer desires to terminate using your Developer Application.
    *
    * The first step in implementing an OAuth authorization to your UltraCart Developer Application is
    * creating a Client ID and Secret. See the following doc for instructions on doing so:
    * https://ultracart.atlassian.net/wiki/spaces/ucdoc/pages/3488907265/Developer+Applications+-+Creating+a+Client+ID+and+Secret+for+an+OAuth+Application
    */
   public static void execute() throws ApiException {
       String clientId = "5e31ce86e17f02015a35257c47151544";  // this is given to you when you create your application (see the doc link above)
       String accessToken = "123456789012345678901234567890"; // this is stored by your application somewhere somehow.

       OauthApi oauthApi = new OauthApi(Constants.API_KEY, Constants.VERIFY_SSL_FLAG, Constants.DEBUG_MODE);
       OauthRevokeSuccessResponse apiResponse = oauthApi.oauthRevoke(clientId, accessToken);

       // apiResponse is an OauthRevokeSuccessResponse object
       boolean successful = apiResponse.getSuccessful();
       String message = apiResponse.getMessage();
   }
}
```


### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **clientId** | **String**| The OAuth application client_id. | |
| **token** | **String**| The OAuth access token or refresh token that is to be revoked. | |

### Return type

[**OauthRevokeSuccessResponse**](OauthRevokeSuccessResponse.md)

### Authorization

[ultraCartBrowserApiKey](../README.md#ultraCartBrowserApiKey), [ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

 - **Content-Type**: application/x-www-form-urlencoded
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

