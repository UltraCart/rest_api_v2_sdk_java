# AffiliateApi

All URIs are relative to *https://secure.ultracart.com/rest/v2*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**deleteAffiliate**](AffiliateApi.md#deleteAffiliate) | **DELETE** /affiliate/affiliates/{affiliate_oid} | Delete an affiliate |
| [**getAffiliate**](AffiliateApi.md#getAffiliate) | **GET** /affiliate/affiliates/{affiliate_oid} | Retrieve an affiliate |
| [**getAffiliatesByQuery**](AffiliateApi.md#getAffiliatesByQuery) | **POST** /affiliate/affiliates/query | Retrieve affiliates |
| [**getClicksByQuery**](AffiliateApi.md#getClicksByQuery) | **POST** /affiliate/clicks/query | Retrieve clicks |
| [**getLedgersByQuery**](AffiliateApi.md#getLedgersByQuery) | **POST** /affiliate/ledgers/query | Retrieve ledger entries |
| [**insertAffiliate**](AffiliateApi.md#insertAffiliate) | **POST** /affiliate/affiliates | Insert an affiliate |
| [**sendAffiliateWelcomeEmail**](AffiliateApi.md#sendAffiliateWelcomeEmail) | **POST** /affiliate/affiliates/{affiliate_oid}/welcome_email | Send a welcome email to an affiliate |
| [**updateAffiliate**](AffiliateApi.md#updateAffiliate) | **PUT** /affiliate/affiliates/{affiliate_oid} | Update an affiliate |


<a name="deleteAffiliate"></a>
# **deleteAffiliate**
> deleteAffiliate(affiliateOid)

Delete an affiliate

Delete an affiliate on the UltraCart account.  The affiliate is disabled within the active affiliate program; their ledger and click history is preserved. 

### Example

```java
package affiliate;

import com.ultracart.admin.v2.AffiliateApi;
import com.ultracart.admin.v2.models.Affiliate;
import com.ultracart.admin.v2.models.AffiliateResponse;
import com.ultracart.admin.v2.util.ApiException;

public class DeleteAffiliate {
    /*
     * deleteAffiliate disables an affiliate within the active affiliate program (a soft delete). The
     * affiliate's click and ledger history is preserved; they simply stop appearing in the default
     * active-only listings.
     *
     * To stay self-contained this sample first inserts a throwaway affiliate, then deletes it using the
     * oid returned from the insert. In your own code you would already have the oid.
     * This call changes data. Requires the affiliate_write permission.
     */
    public static void execute() {
        System.out.println("--- " + DeleteAffiliate.class.getSimpleName() + " ---");

        try {
            AffiliateApi affiliateApi = new AffiliateApi(common.Constants.API_KEY, common.Constants.VERIFY_SSL_FLAG, common.Constants.DEBUG_MODE);

            // Insert an affiliate so we have something to delete.
            Affiliate affiliate = new Affiliate();
            affiliate.setFirstName("Delete");
            affiliate.setLastName("Sample");
            affiliate.setEmail("delete.sample@example.com");
            affiliate.setStatus(Affiliate.StatusEnum.ACTIVE);

            AffiliateResponse insertResponse = affiliateApi.insertAffiliate(affiliate, null, null);
            Integer affiliateOid = insertResponse.getAffiliate().getAffiliateOid();
            System.out.println("Inserted temporary affiliate, oid = " + affiliateOid);

            // Now disable (soft delete) it.
            affiliateApi.deleteAffiliate(affiliateOid);
            System.out.println("Deleted (disabled) affiliate oid = " + affiliateOid);
        } catch (ApiException e) {
            System.err.println("Error: " + e.getMessage());
            e.printStackTrace();
        }
    }
}
```


### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **affiliateOid** | **Integer**| The affiliate oid to delete. | |

### Return type

null (empty response body)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | No Content |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

<a name="getAffiliate"></a>
# **getAffiliate**
> AffiliateResponse getAffiliate(affiliateOid, expand)

Retrieve an affiliate

Retrieves a single affiliate using the specified affiliate oid. 

### Example

```java
package affiliate;

import com.ultracart.admin.v2.AffiliateApi;
import com.ultracart.admin.v2.models.Affiliate;
import com.ultracart.admin.v2.models.AffiliateQuery;
import com.ultracart.admin.v2.models.AffiliateResponse;
import com.ultracart.admin.v2.models.AffiliatesResponse;
import com.ultracart.admin.v2.util.ApiException;

import java.util.List;

public class GetAffiliate {
    /*
     * getAffiliate retrieves a single affiliate by its oid. Use the optional expand parameter to
     * control which child objects are returned.
     *
     * To stay self-contained this sample first queries for an affiliate, then re-reads it by oid. In
     * your own code you would already have the oid.
     * Requires the affiliate_read permission.
     */
    public static void execute() {
        System.out.println("--- " + GetAffiliate.class.getSimpleName() + " ---");

        try {
            AffiliateApi affiliateApi = new AffiliateApi(common.Constants.API_KEY, common.Constants.VERIFY_SSL_FLAG, common.Constants.DEBUG_MODE);

            // Find an affiliate to read.
            AffiliateQuery query = new AffiliateQuery();
            query.setStatus(AffiliateQuery.StatusEnum.ACTIVE);
            AffiliatesResponse queryResponse = affiliateApi.getAffiliatesByQuery(query, 1, 0, "affiliate_oid");

            List<Affiliate> affiliates = queryResponse.getAffiliates();
            if (affiliates == null || affiliates.isEmpty()) {
                System.out.println("No affiliates found to retrieve. Run InsertAffiliate first.");
                return;
            }

            Integer affiliateOid = affiliates.get(0).getAffiliateOid();

            AffiliateResponse apiResponse = affiliateApi.getAffiliate(affiliateOid, null);
            Affiliate affiliate = apiResponse.getAffiliate();

            System.out.println("Affiliate oid " + affiliate.getAffiliateOid());
            System.out.println("  Name:   " + affiliate.getFirstName() + " " + affiliate.getLastName());
            System.out.println("  Email:  " + affiliate.getEmail());
            System.out.println("  Status: " + affiliate.getStatus());
        } catch (ApiException e) {
            System.err.println("Error: " + e.getMessage());
            e.printStackTrace();
        }
    }
}
```


### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **affiliateOid** | **Integer**| The affiliate oid to retrieve. | |
| **expand** | **String**| The object expansion to perform on the result.  See documentation for examples | [optional] |

### Return type

[**AffiliateResponse**](AffiliateResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

<a name="getAffiliatesByQuery"></a>
# **getAffiliatesByQuery**
> AffiliatesResponse getAffiliatesByQuery(affiliateQuery, limit, offset, sort)

Retrieve affiliates

Retrieves a group of affiliates from the account based on a query object.  If no parameters are specified, the API call will fail with a bad request error.  Always specify some parameters to limit the scope of the affiliates returned to ones you are truly interested in.  You will need to make multiple API calls in order to retrieve the entire result set since this API performs result set pagination. 

### Example

```java
package affiliate;

import com.ultracart.admin.v2.AffiliateApi;
import com.ultracart.admin.v2.models.Affiliate;
import com.ultracart.admin.v2.models.AffiliateQuery;
import com.ultracart.admin.v2.models.AffiliatesResponse;
import com.ultracart.admin.v2.util.ApiException;

import java.util.ArrayList;
import java.util.List;

public class GetAffiliatesByQuery {
    /*
     * getAffiliatesByQuery returns the affiliates that match the supplied criteria. Every field on the
     * AffiliateQuery is optional, but you must supply at least one; an empty query returns a 400 bad
     * request. Pagination and sort are passed as the limit, offset, and sort parameters.
     *
     * This sample searches for active affiliates and prints the first page of results.
     * Requires the affiliate_read permission.
     */
    public static void execute() {
        System.out.println("--- " + GetAffiliatesByQuery.class.getSimpleName() + " ---");

        try {
            AffiliateApi affiliateApi = new AffiliateApi(common.Constants.API_KEY, common.Constants.VERIFY_SSL_FLAG, common.Constants.DEBUG_MODE);

            AffiliateQuery query = new AffiliateQuery();
            query.setStatus(AffiliateQuery.StatusEnum.ACTIVE);

            int limit = 100;
            int offset = 0;
            String sort = "affiliate_oid";

            AffiliatesResponse apiResponse = affiliateApi.getAffiliatesByQuery(query, limit, offset, sort);

            List<Affiliate> affiliates = apiResponse.getAffiliates() != null ? apiResponse.getAffiliates() : new ArrayList<>();
            System.out.println("Found " + affiliates.size() + " active affiliate(s)");
            for (Affiliate affiliate : affiliates) {
                System.out.println("  oid " + affiliate.getAffiliateOid() + " - " + affiliate.getFirstName() + " "
                        + affiliate.getLastName() + " <" + affiliate.getEmail() + ">");
            }
        } catch (ApiException e) {
            System.err.println("Error: " + e.getMessage());
            e.printStackTrace();
        }
    }
}
```


### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **affiliateQuery** | [**AffiliateQuery**](AffiliateQuery.md)| Affiliate query | |
| **limit** | **Integer**| The maximum number of records to return on this one API call. (Maximum 200) | [optional] [default to 100] |
| **offset** | **Integer**| Pagination of the record set.  Offset is a zero based index. | [optional] [default to 0] |
| **sort** | **String**| The sort order of the affiliates.  See Sorting documentation for examples of using multiple values and sorting by ascending and descending. | [optional] |

### Return type

[**AffiliatesResponse**](AffiliatesResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

<a name="getClicksByQuery"></a>
# **getClicksByQuery**
> AffiliateClicksResponse getClicksByQuery(clickQuery, limit, offset, expand)

Retrieve clicks

Retrieves a group of clicks from the account based on a query object.  If no parameters are specified, the API call will fail with a bad request error.  Always specify some parameters to limit the scope of the clicks returned to ones you are truly interested in.  You will need to make multiple API calls in order to retrieve the entire result set since this API performs result set pagination. 

### Example

```java


package affiliate;

public class GetClicksByQuery {
    // The Affiliate API is internal.  We do not envision a merchant needing this API.
}
```


### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **clickQuery** | [**AffiliateClickQuery**](AffiliateClickQuery.md)| Click query | |
| **limit** | **Integer**| The maximum number of records to return on this one API call. (Maximum 10000) | [optional] [default to 10000] |
| **offset** | **Integer**| Pagination of the record set.  Offset is a zero based index. | [optional] [default to 0] |
| **expand** | **String**| The object expansion to perform on the result.  Only option is link. | [optional] |

### Return type

[**AffiliateClicksResponse**](AffiliateClicksResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

<a name="getLedgersByQuery"></a>
# **getLedgersByQuery**
> AffiliateLedgersResponse getLedgersByQuery(ledgerQuery, limit, offset, expand)

Retrieve ledger entries

Retrieves a group of ledger entries from the account based on a query object.  If no parameters are specified, the API call will fail with a bad request error.  Always specify some parameters to limit the scope of the ledgers returned to ones you are truly interested in.  You will need to make multiple API calls in order to retrieve the entire result set since this API performs result set pagination. 

### Example

```java


package affiliate;

public class GetLedgersByQuery {
  // The Affiliate API is internal.  We do not envision a merchant needing this API.
}
```


### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **ledgerQuery** | [**AffiliateLedgerQuery**](AffiliateLedgerQuery.md)| Ledger query | |
| **limit** | **Integer**| The maximum number of records to return on this one API call. (Maximum 200) | [optional] [default to 100] |
| **offset** | **Integer**| Pagination of the record set.  Offset is a zero based index. | [optional] [default to 0] |
| **expand** | **String**| The object expansion to perform on the result.  Only option is link. | [optional] |

### Return type

[**AffiliateLedgersResponse**](AffiliateLedgersResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

<a name="insertAffiliate"></a>
# **insertAffiliate**
> AffiliateResponse insertAffiliate(affiliate, sendWelcomeEmail, expand)

Insert an affiliate

Insert an affiliate on the UltraCart account.  The affiliate is created within the merchant&#39;s active affiliate program. 

### Example

```java
package affiliate;

import com.ultracart.admin.v2.AffiliateApi;
import com.ultracart.admin.v2.models.Affiliate;
import com.ultracart.admin.v2.models.AffiliateResponse;
import com.ultracart.admin.v2.util.ApiException;

public class InsertAffiliate {
    /*
     * insertAffiliate creates a single affiliate within the merchant's active affiliate program. Only
     * a handful of fields are required to get started; the rest default sensibly (status defaults to
     * Active).
     *
     * This sample inserts a new affiliate and prints the oid assigned by the server.
     * This call changes data. Requires the affiliate_write permission.
     */
    public static void execute() {
        System.out.println("--- " + InsertAffiliate.class.getSimpleName() + " ---");

        Affiliate affiliate = new Affiliate();
        affiliate.setFirstName("Sample");
        affiliate.setLastName("Affiliate");
        affiliate.setCompanyName("Sample Affiliate LLC");
        affiliate.setEmail("sample.affiliate@example.com");
        affiliate.setCity("Atlanta");
        affiliate.setState("GA");
        affiliate.setPostalCode("30303");
        affiliate.setCountryCode("US");
        affiliate.setStatus(Affiliate.StatusEnum.ACTIVE);

        try {
            AffiliateApi affiliateApi = new AffiliateApi(common.Constants.API_KEY, common.Constants.VERIFY_SSL_FLAG, common.Constants.DEBUG_MODE);

            AffiliateResponse apiResponse = affiliateApi.insertAffiliate(affiliate, null, null);
            Affiliate created = apiResponse.getAffiliate();
            System.out.println("Inserted affiliate, oid = " + created.getAffiliateOid());
            System.out.println("  " + created.getFirstName() + " " + created.getLastName() + " <" + created.getEmail() + ">");
        } catch (ApiException e) {
            System.err.println("Error: " + e.getMessage());
            e.printStackTrace();
        }
    }
}
```


### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **affiliate** | [**Affiliate**](Affiliate.md)| Affiliate to insert | |
| **sendWelcomeEmail** | **Boolean**| Whether to send a welcome email to the affiliate after it is created.  Defaults to false. | [optional] [default to false] |
| **expand** | **String**| The object expansion to perform on the result.  See documentation for examples | [optional] |

### Return type

[**AffiliateResponse**](AffiliateResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

 - **Content-Type**: application/json; charset=UTF-8
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

<a name="sendAffiliateWelcomeEmail"></a>
# **sendAffiliateWelcomeEmail**
> sendAffiliateWelcomeEmail(affiliateOid)

Send a welcome email to an affiliate

Sends a welcome email to the specified affiliate using the welcome letter configured on the merchant&#39;s active affiliate program. 

### Example

```java
package affiliate;

import com.ultracart.admin.v2.AffiliateApi;
import com.ultracart.admin.v2.util.ApiException;

public class SendAffiliateWelcomeEmail {
    /*
     * sendAffiliateWelcomeEmail sends a welcome email to the specified affiliate using the welcome letter
     * configured on the merchant's active affiliate program. The only parameter is the affiliate oid.
     * Nothing is returned on success.
     *
     * Caveats:
     * - This sends a real email to the affiliate's email address every time it is called.
     * - Requires the affiliate_write permission.
     * - If you are creating a new affiliate, insertAffiliate accepts an optional send_welcome_email flag
     *   that does the same thing as part of the insert.
     *
     * Replace the affiliate oid below with one of your own. To find one, call getAffiliatesByQuery.
     */
    public static void execute() {
        System.out.println("--- " + SendAffiliateWelcomeEmail.class.getSimpleName() + " ---");

        try {
            AffiliateApi affiliateApi = new AffiliateApi(common.Constants.API_KEY, common.Constants.VERIFY_SSL_FLAG, common.Constants.DEBUG_MODE);

            int affiliateOid = 94822;

            affiliateApi.sendAffiliateWelcomeEmail(affiliateOid);
            System.out.println("Welcome email sent to affiliate oid = " + affiliateOid);
        } catch (ApiException e) {
            System.err.println("Error: " + e.getMessage());
            e.printStackTrace();
        }
    }
}
```


### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **affiliateOid** | **Integer**| The affiliate oid to send the welcome email to. | |

### Return type

null (empty response body)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | No Content |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

<a name="updateAffiliate"></a>
# **updateAffiliate**
> AffiliateResponse updateAffiliate(affiliateOid, affiliate, expand)

Update an affiliate

Update an affiliate on the UltraCart account.  This is a full replacement of the affiliate; omitted fields are reset to their defaults, with the exception of password which is only changed when supplied. 

### Example

```java
package affiliate;

import com.ultracart.admin.v2.AffiliateApi;
import com.ultracart.admin.v2.models.Affiliate;
import com.ultracart.admin.v2.models.AffiliateResponse;
import com.ultracart.admin.v2.util.ApiException;

public class UpdateAffiliate {
    /*
     * updateAffiliate replaces an existing affiliate. This is a full replacement (PUT): any field you
     * omit is reset to its default, with the single exception of password, which is left unchanged when
     * not supplied. The safe pattern is therefore get -> modify -> update.
     *
     * To stay self-contained this sample first inserts an affiliate, then updates its company name.
     * This call changes data. Requires the affiliate_write permission.
     */
    public static void execute() {
        System.out.println("--- " + UpdateAffiliate.class.getSimpleName() + " ---");

        try {
            AffiliateApi affiliateApi = new AffiliateApi(common.Constants.API_KEY, common.Constants.VERIFY_SSL_FLAG, common.Constants.DEBUG_MODE);

            // Insert one so we have something to update.
            Affiliate newAffiliate = new Affiliate();
            newAffiliate.setFirstName("Update");
            newAffiliate.setLastName("Sample");
            newAffiliate.setEmail("update.sample@example.com");
            newAffiliate.setStatus(Affiliate.StatusEnum.ACTIVE);

            AffiliateResponse insertResponse = affiliateApi.insertAffiliate(newAffiliate, null, null);
            Integer affiliateOid = insertResponse.getAffiliate().getAffiliateOid();
            System.out.println("Inserted affiliate oid = " + affiliateOid);

            // Re-read it, change a field, and write the whole object back.
            Affiliate existing = affiliateApi.getAffiliate(affiliateOid, null).getAffiliate();
            existing.setCompanyName("Updated Company Name LLC");

            Affiliate updated = affiliateApi.updateAffiliate(affiliateOid, existing, null).getAffiliate();
            System.out.println("Updated affiliate oid = " + updated.getAffiliateOid());
            System.out.println("  Company is now: " + updated.getCompanyName());
        } catch (ApiException e) {
            System.err.println("Error: " + e.getMessage());
            e.printStackTrace();
        }
    }
}
```


### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **affiliateOid** | **Integer**| The affiliate oid to update. | |
| **affiliate** | [**Affiliate**](Affiliate.md)| Affiliate to update | |
| **expand** | **String**| The object expansion to perform on the result.  See documentation for examples | [optional] |

### Return type

[**AffiliateResponse**](AffiliateResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

 - **Content-Type**: application/json; charset=UTF-8
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

