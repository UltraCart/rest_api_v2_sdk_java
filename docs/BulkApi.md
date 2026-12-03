# BulkApi

All URIs are relative to *https://secure.ultracart.com/rest/v2*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**bulkCancelJob**](BulkApi.md#bulkCancelJob) | **DELETE** /bulk/{object}/{job_id} | Request cancellation of a bulk job |
| [**bulkGenerateUploadUrl**](BulkApi.md#bulkGenerateUploadUrl) | **POST** /bulk/{object}/upload-url | Generate a presigned upload URL for a bulk payload |
| [**bulkGetJob**](BulkApi.md#bulkGetJob) | **GET** /bulk/{object}/{job_id} | Retrieve a bulk job&#39;s status and counts |
| [**bulkGetJobRecords**](BulkApi.md#bulkGetJobRecords) | **GET** /bulk/{object}/{job_id}/records | Paginate a bulk job&#39;s per-record results |
| [**bulkListJobs**](BulkApi.md#bulkListJobs) | **GET** /bulk/{object} | List bulk jobs for the calling merchant |
| [**bulkSubmitJob**](BulkApi.md#bulkSubmitJob) | **POST** /bulk/{object} | Submit a bulk job |


<a name="bulkCancelJob"></a>
# **bulkCancelJob**
> bulkCancelJob(_object, jobId)

Request cancellation of a bulk job

Queued jobs cancel immediately (200). In-progress jobs finalize as cancelled between records (202); already-processed records stand. 

### Example

```java
package bulk;

import com.ultracart.admin.v2.BulkApi;
import com.ultracart.admin.v2.util.ApiException;

public class BulkCancelJob {
    /*
        bulkCancelJob requests cancellation of a bulk job.
        WARNING: this changes data.  The job stops processing and cannot be resumed.

        Parameters:
            object  - required.  The bulk object type the job was submitted under: "order" or "customer".
            jobId   - required.  The job id returned by bulkSubmitJob or bulkListJobs.

        Behavior:
            - A queued job is cancelled immediately (HTTP 200).
            - An in_progress job is finalized as cancelled between records (HTTP 202).  Records that were
              already processed are NOT rolled back; they stand.
            - Only queued or in_progress jobs can be cancelled.  A job that already reached a terminal
              status (succeeded, partial_success, failed, cancelled) cannot be cancelled.

        There is no response body.  Call bulkGetJob afterwards to confirm the job reached "cancelled".
     */
    public static void execute() {
        BulkApi bulkApi = new BulkApi(common.Constants.API_KEY, common.Constants.VERIFY_SSL_FLAG, common.Constants.DEBUG_MODE);

        String objectType = "customer";
        // Replace with the id of a queued or in_progress job.  Find one with BulkListJobs.java using status "queued".
        String jobId = "uc-bulk-134c10e4f8a8406d819ea39de246298c";

        try {
            bulkApi.bulkCancelJob(objectType, jobId);
            System.out.println("Cancellation requested for job " + jobId);
        } catch (ApiException e) {
            System.err.println("Error cancelling bulk job: " + e.getMessage());
            System.err.println(e.getResponseBody());
        }
    }
}
```


### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **_object** | **String**| Object type | |
| **jobId** | **String**| The bulk job id | |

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
| **200** |  |  -  |
| **202** |  |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

<a name="bulkGenerateUploadUrl"></a>
# **bulkGenerateUploadUrl**
> BulkUploadUrlResponse bulkGenerateUploadUrl(_object)

Generate a presigned upload URL for a bulk payload

Returns a presigned S3 PUT URL the merchant uploads NDJSON to, plus the s3_key to pass to submit. 

### Example

```java
package bulk;

import com.ultracart.admin.v2.BulkApi;
import com.ultracart.admin.v2.models.BulkUploadUrlResponse;
import com.ultracart.admin.v2.util.ApiException;

public class BulkGenerateUploadUrl {
    /*
        bulkGenerateUploadUrl is step one of every bulk job.  It returns a presigned S3 PUT URL that you
        upload your NDJSON payload to, plus the s3_key you pass to bulkSubmitJob afterwards.

        Parameters:
            object  - required.  The bulk object type the payload will contain: "order" or "customer".

        Response fields:
            upload_url   - presigned S3 URL.  Upload with a plain HTTP PUT (Content-Type: application/x-ndjson).
                           The URL carries its own auth, so the PUT does NOT go through the SDK.
            s3_key       - opaque reference to pass back as BulkJobRequest s3_key on bulkSubmitJob.
            expires_at   - the upload URL stops working after this time.
            max_records  - the most NDJSON lines a single job may contain.

        The payload is NDJSON: one minified JSON object per line, LF separated, UTF-8, no array wrapper.
        Each line also carries a top-level _merchant_record_id used for de-duplication.

        Calling this endpoint does not change any data, but it does issue a new upload slot each time.
        See BulkImportOrders.java and BulkUpsertCustomers.java for the complete upload, submit and poll flow.
     */
    public static void execute() {
        BulkApi bulkApi = new BulkApi(common.Constants.API_KEY, common.Constants.VERIFY_SSL_FLAG, common.Constants.DEBUG_MODE);

        String objectType = "customer";

        try {
            BulkUploadUrlResponse response = bulkApi.bulkGenerateUploadUrl(objectType);

            System.out.println("upload_url=" + response.getUploadUrl());
            System.out.println("s3_key=" + response.getS3Key());
            System.out.println("expires_at=" + response.getExpiresAt());
            System.out.println("max_records=" + response.getMaxRecords());
        } catch (ApiException e) {
            System.err.println("Error generating bulk upload url: " + e.getMessage());
            System.err.println(e.getResponseBody());
        }
    }
}
```


### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **_object** | **String**| Object type | |

### Return type

[**BulkUploadUrlResponse**](BulkUploadUrlResponse.md)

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

<a name="bulkGetJob"></a>
# **bulkGetJob**
> BulkJobResponse bulkGetJob(_object, jobId)

Retrieve a bulk job&#39;s status and counts

### Example

```java
package bulk;

import com.ultracart.admin.v2.BulkApi;
import com.ultracart.admin.v2.models.BulkJob;
import com.ultracart.admin.v2.util.ApiException;

public class BulkGetJob {
    /*
        bulkGetJob retrieves a single bulk job's status and record counts.  This is a read-only call
        and is what you poll after bulkSubmitJob until the job reaches a terminal status.

        Parameters:
            object  - required.  The bulk object type the job was submitted under: "order" or "customer".
            jobId   - required.  The job id returned by bulkSubmitJob or bulkListJobs.

        Job status values: queued, in_progress, succeeded, partial_success, failed, cancelled.
        The last four are terminal.  queue_position is only populated for queued jobs.
        results_summary_url is a short-lived presigned link to the per-record results file once the
        job has finished.  Use bulkGetJobRecords to page through results through the API instead.

        Bulk endpoints have their own rate-limit bucket, so polling does not consume your normal REST
        budget, but please still poll politely (every few seconds).
     */
    public static void execute() {
        BulkApi bulkApi = new BulkApi(common.Constants.API_KEY, common.Constants.VERIFY_SSL_FLAG, common.Constants.DEBUG_MODE);

        String objectType = "customer";
        String jobId = "uc-bulk-134c10e4f8a8406d819ea39de246298c"; // replace with your own job id (see BulkListJobs.java)

        try {
            BulkJob job = bulkApi.bulkGetJob(objectType, jobId).getBulkJob();

            System.out.println("Job " + job.getJobId() + " (" + job.getObject() + " " + job.getOperation() + ")");
            System.out.println("  status=" + job.getStatus());
            System.out.println("  submitted_at=" + job.getSubmittedAt() + " started_at=" + job.getStartedAt()
                    + " completed_at=" + job.getCompletedAt());
            System.out.println("  total=" + job.getTotalRecords() + " processed=" + job.getProcessedRecords()
                    + " success=" + job.getSuccessCount() + " failed=" + job.getFailCount()
                    + " duplicate=" + job.getDuplicateCount());
            if (job.getStatus() == BulkJob.StatusEnum.QUEUED) {
                System.out.println("  queue_position=" + job.getQueuePosition());
            }
            if (job.getErrorCode() != null) {
                System.out.println("  error_code=" + job.getErrorCode());
            }
        } catch (ApiException e) {
            System.err.println("Error getting bulk job: " + e.getMessage());
            System.err.println(e.getResponseBody());
        }
    }
}
```


### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **_object** | **String**| Object type | |
| **jobId** | **String**| The bulk job id | |

### Return type

[**BulkJobResponse**](BulkJobResponse.md)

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

<a name="bulkGetJobRecords"></a>
# **bulkGetJobRecords**
> BulkRecordsResponse bulkGetJobRecords(_object, jobId, status, cursor, limit)

Paginate a bulk job&#39;s per-record results

### Example

```java
package bulk;

import com.ultracart.admin.v2.BulkApi;
import com.ultracart.admin.v2.models.BulkRecord;
import com.ultracart.admin.v2.models.BulkRecordsResponse;
import com.ultracart.admin.v2.util.ApiException;

public class BulkGetJobRecords {
    /*
        bulkGetJobRecords pages through the per-record results of a bulk job.  This is a read-only call.

        Parameters:
            object  - required.  The bulk object type the job was submitted under: "order" or "customer".
            jobId   - required.  The job id returned by bulkSubmitJob or bulkListJobs.
            status  - optional.  Filter by per-record result status: success, failed or duplicate.
            cursor  - optional.  Opaque pagination cursor.  Pass the next_cursor from the previous page.
            limit   - optional.  Page size (default 100, max 1000).

        Each BulkRecord reports the NDJSON line_number, your merchant_record_id, the record status,
        the UltraCart id it landed as (uc_id), and for upsert jobs the action taken (inserted or updated).
        Failed records carry an error_code and error_message.

        The most common use is listing only the failed records so they can be fixed and resubmitted.
        A job with no matching records returns an empty records list.  That is a success, not an error.
     */
    public static void execute() {
        BulkApi bulkApi = new BulkApi(common.Constants.API_KEY, common.Constants.VERIFY_SSL_FLAG, common.Constants.DEBUG_MODE);

        String objectType = "customer";
        String jobId = "uc-bulk-134c10e4f8a8406d819ea39de246298c"; // replace with your own job id (see BulkListJobs.java)
        String status = null; // optional: "failed" to only show failed records
        Integer limit = 100;

        try {
            String cursor = null;
            do {
                BulkRecordsResponse response = bulkApi.bulkGetJobRecords(objectType, jobId, status, cursor, limit);

                if (response.getRecords() != null) {
                    for (BulkRecord record : response.getRecords()) {
                        System.out.println("line " + record.getLineNumber() + " [" + record.getMerchantRecordId() + "]"
                                + " status=" + record.getStatus() + " action=" + record.getAction()
                                + " uc_id=" + record.getUcId());
                        if (record.getErrorCode() != null) {
                            System.out.println("    " + record.getErrorCode() + ": " + record.getErrorMessage());
                        }
                    }
                }

                cursor = response.getNextCursor();
            } while (cursor != null && !cursor.isEmpty());

            System.out.println("Done listing records for job " + jobId);
        } catch (ApiException e) {
            System.err.println("Error getting bulk job records: " + e.getMessage());
            System.err.println(e.getResponseBody());
        }
    }
}
```


### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **_object** | **String**| Object type | |
| **jobId** | **String**| The bulk job id | |
| **status** | **String**| Filter by per-record result status (success, failed, duplicate) | [optional] |
| **cursor** | **String**| Opaque pagination cursor | [optional] |
| **limit** | **Integer**| Page size (default 100, max 1000) | [optional] |

### Return type

[**BulkRecordsResponse**](BulkRecordsResponse.md)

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

<a name="bulkListJobs"></a>
# **bulkListJobs**
> BulkJobsResponse bulkListJobs(_object, status, cursor, limit)

List bulk jobs for the calling merchant

### Example

```java
package bulk;

import com.ultracart.admin.v2.BulkApi;
import com.ultracart.admin.v2.models.BulkJob;
import com.ultracart.admin.v2.models.BulkJobsResponse;
import com.ultracart.admin.v2.util.ApiException;

public class BulkListJobs {
    /*
        bulkListJobs lists the bulk jobs submitted by the calling merchant for one object type.
        This is a read-only call.

        Parameters:
            object  - required.  The bulk object type: "order" or "customer".
            status  - optional.  Filter by job status: queued, in_progress, succeeded, partial_success,
                      failed or cancelled.  Pass null for all.
            cursor  - optional.  Opaque pagination cursor.  Pass the next_cursor from the previous page.
            limit   - optional.  Page size (default 100, max 1000).

        Each BulkJob carries its job_id, status, operation (insert or upsert) and the record counts
        (total_records, processed_records, success_count, fail_count, duplicate_count).  A merchant may
        only have one active job at a time; additional submissions queue and report a queue_position.

        A merchant with no bulk jobs gets back an empty bulk_jobs list.  That is a success, not an error.
     */
    public static void execute() {
        BulkApi bulkApi = new BulkApi(common.Constants.API_KEY, common.Constants.VERIFY_SSL_FLAG, common.Constants.DEBUG_MODE);

        String objectType = "customer";
        String status = null; // optional status filter, for example "succeeded"
        Integer limit = 100;

        try {
            String cursor = null;
            do {
                BulkJobsResponse response = bulkApi.bulkListJobs(objectType, status, cursor, limit);

                if (response.getBulkJobs() != null) {
                    for (BulkJob job : response.getBulkJobs()) {
                        System.out.println(job.getJobId() + " status=" + job.getStatus() + " operation=" + job.getOperation()
                                + " submitted_at=" + job.getSubmittedAt());
                        System.out.println("    total=" + job.getTotalRecords() + " processed=" + job.getProcessedRecords()
                                + " success=" + job.getSuccessCount() + " failed=" + job.getFailCount()
                                + " duplicate=" + job.getDuplicateCount());
                    }
                }

                cursor = response.getNextCursor();
            } while (cursor != null && !cursor.isEmpty());
        } catch (ApiException e) {
            System.err.println("Error listing bulk jobs: " + e.getMessage());
            System.err.println(e.getResponseBody());
        }
    }
}
```


### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **_object** | **String**| Object type | |
| **status** | **String**| Filter by job status | [optional] |
| **cursor** | **String**| Opaque pagination cursor | [optional] |
| **limit** | **Integer**| Page size (default 100, max 1000) | [optional] |

### Return type

[**BulkJobsResponse**](BulkJobsResponse.md)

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

<a name="bulkSubmitJob"></a>
# **bulkSubmitJob**
> BulkJobResponse bulkSubmitJob(_object, bulkJob)

Submit a bulk job

Submits a job referencing a previously uploaded NDJSON object. One active job per merchant; additional submissions queue. The bulk surface is write-only (insert / upsert); it has no bulk read or export operation. 

### Example

```java
package bulk;

import com.ultracart.admin.v2.BulkApi;
import com.ultracart.admin.v2.models.BulkJob;
import com.ultracart.admin.v2.models.BulkJobRequest;
import com.ultracart.admin.v2.util.ApiException;

public class BulkSubmitJob {
    /*
        bulkSubmitJob submits a bulk job that processes an NDJSON file you already uploaded.
        WARNING: this changes data.  Every line in the uploaded file is inserted (or upserted) as a real record.

        Parameters:
            object   - required.  The bulk object type: "order" or "customer".
            bulkJob  - required.  A BulkJobRequest with:
                s3_key          - required.  The s3_key returned by bulkGenerateUploadUrl, after you have PUT
                                  your NDJSON to the matching upload_url.
                operation       - INSERT (create only, the default) or UPSERT (create or replace).
                                  upsert is currently supported for "customer" only; upsert on "order" is a 400.
                webhook_url     - optional.  UltraCart POSTs to this URL once when the job completes.
                webhook_secret  - optional.  Echoed in the completion POST's Authorization header.

        Only one job per merchant is active at a time.  Additional submissions queue and report a
        queue_position.  Poll bulkGetJob until the status is succeeded, partial_success, failed or
        cancelled, then use bulkGetJobRecords to review per-record results.

        The bulk surface is write-only.  There is no bulk read or export operation.
        See BulkImportOrders.java and BulkUpsertCustomers.java for the complete upload, submit and poll flow.
     */
    public static void execute() {
        BulkApi bulkApi = new BulkApi(common.Constants.API_KEY, common.Constants.VERIFY_SSL_FLAG, common.Constants.DEBUG_MODE);

        String objectType = "customer";

        // The s3_key comes from bulkGenerateUploadUrl.  Upload your NDJSON to its upload_url first.
        String s3Key = "REPLACE_WITH_S3_KEY_FROM_BULK_GENERATE_UPLOAD_URL";

        BulkJobRequest bulkJobRequest = new BulkJobRequest();
        bulkJobRequest.setS3Key(s3Key);
        bulkJobRequest.setOperation(BulkJobRequest.OperationEnum.INSERT);
        // bulkJobRequest.setWebhookUrl("https://example.com/hooks/bulk"); // optional completion POST
        // bulkJobRequest.setWebhookSecret("my-shared-secret");            // optional

        try {
            BulkJob job = bulkApi.bulkSubmitJob(objectType, bulkJobRequest).getBulkJob();

            System.out.println("Submitted job " + job.getJobId() + " status=" + job.getStatus()
                    + " operation=" + job.getOperation());
            if (job.getStatus() == BulkJob.StatusEnum.QUEUED) {
                System.out.println("  queue_position=" + job.getQueuePosition());
            }
        } catch (ApiException e) {
            System.err.println("Error submitting bulk job: " + e.getMessage());
            System.err.println(e.getResponseBody());
        }
    }
}
```


### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **_object** | **String**| Object type | |
| **bulkJob** | [**BulkJobRequest**](BulkJobRequest.md)| Bulk job submission | |

### Return type

[**BulkJobResponse**](BulkJobResponse.md)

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

