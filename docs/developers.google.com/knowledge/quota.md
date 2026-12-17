---
name: documents/developers.google.com/knowledge/quota
uri: https://developers.google.com/knowledge/quota
title: Quotas and limits
description: The Developer Knowledge API and MCP server provide access to Google's developer knowledge.
data_source: developers.google.com
---

The Developer Knowledge API applies different limits depending on whether your request uses a Google Cloud project:

- **Per-project quotas** : apply when you authenticate with an API key or an OAuth 2.0 credential tied to a Google Cloud project. You can view, manage, and request increases for these quotas in the Google Cloud console.
- **Unauthenticated rate limits** : apply when a request doesn't specify a Google Cloud project. These are shared limits that you can't increase.

## Per-project quotas

To view your quota and API usage information, go to the [**Quotas & System Limits**](https://console.cloud.google.com/apis/api/developerknowledge.googleapis.com/quotas) page in the Google Cloud console.

The following table lists the default quotas for Developer Knowledge API methods:

| Quota              | API methods                            | Default limit                                                      |
|--------------------|----------------------------------------|--------------------------------------------------------------------|
| Answer generation  | `AnswerQuery`                          | 50 requests per day per project 10 requests per minute per project |
| Search             | `SearchDocumentChunks` , `AnswerQuery` | 100 requests per minute per project (combined)                     |
| Document retrieval | `GetDocument` , `BatchGetDocuments`    | 100 requests per minute per project (combined)                     |

> **Note:** Because `AnswerQuery` searches the corpus before generating an answer, each `AnswerQuery` request consumes one per-minute search request ( `1` quota unit) and one answer generation request ( `2` quota units in the Google Cloud console **Quotas & System Limits** page, where the default limits appear as `100` quota units per day and `20` quota units per minute). If you need to scale both your per-minute burst rate and your daily volume for `AnswerQuery` , request a quota increase for both the per-day and per-minute `answer_query_requests` limits in the Google Cloud console.

## Unauthenticated rate limits

If a request doesn't include an API key or other project credential, the Developer Knowledge API applies shared rate limits instead of per-project quotas. The API enforces these limits across per-minute and per-day rolling windows, per IPv4 address or IPv6 subnet ( `/64` ). Callers behind the same public address or subnet (such as a corporate NAT gateway or conference network) share a single limit.

Unauthenticated access is available for `SearchDocumentChunks` , `GetDocument` , and `BatchGetDocuments` . `AnswerQuery` requires a project credential; unauthenticated `AnswerQuery` requests return `401 UNAUTHENTICATED` .

Search and document retrieval have independent limits. For example, if you reach the `SearchDocumentChunks` limit, you can still call `GetDocument` until you reach that limit.

Document retrieval limits are measured in tokens: `GetDocument` consumes one token per request, and `BatchGetDocuments` consumes one token per requested document name, up to the standard limit of 20 documents per request. If fewer tokens remain than the request requires, the whole request is rejected.

Requests through the [Developer Knowledge MCP server](https://developers.google.com/knowledge/mcp) share these same limits: `get_documents` counts toward document retrieval tokens (one token per document) and `search_documents` counts toward `SearchDocumentChunks` . The `answer_query` tool requires a project credential.

The following table lists the unauthenticated rate limits:

| API methods                         | Per minute    | Per day       |
|-------------------------------------|---------------|---------------|
| `GetDocument` , `BatchGetDocuments` | 60 tokens     | 1,000 tokens  |
| `SearchDocumentChunks`              | 10 requests   | 100 requests  |
| `AnswerQuery`                       | Not available | Not available |

### Rate limit errors

When an unauthenticated REST or RPC request exceeds a rate limit (or when unauthenticated access is temporarily disabled), the Developer Knowledge API returns HTTP `429 Too Many Requests` (gRPC `RESOURCE_EXHAUSTED` ). An unauthenticated `AnswerQuery` request returns HTTP `401 Unauthorized` (gRPC `UNAUTHENTICATED` ). These error responses include structured details that follow [AIP-193](https://google.aip.dev/193) :

- `google.rpc.ErrorInfo` : identifies why the request was rejected, using one of the `reason` values in the following table.
- `google.rpc.RetryInfo` : included on rate limit errors (but not when unauthenticated access is disabled) to specify how long to wait before retrying in `retryDelay` .
- `google.rpc.Help` : links to documentation on setting up credentials so you can use dedicated per-project quotas.

For requests through the Developer Knowledge MCP server, these errors are returned as tool errors ( `isError: true` ) with a plain-text message instead of an HTTP error response. To learn more, refer to [Handle errors](https://developers.google.com/knowledge/mcp-sdk#handle-errors) .

The following table lists the `ErrorInfo` reason codes and how to handle each one:

| Reason                                   | HTTP status | Meaning                                                                                                                                                                | Recommended action                                                                    |
|------------------------------------------|-------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| `UNAUTHENTICATED_IP_RATE_LIMIT_EXCEEDED` | `429`       | The request exceeded the per-IP or per-subnet limit. `domain` is `developerknowledge.googleapis.com` .                                                                 | Wait for `retryDelay` or supply a project credential.                                 |
| `ANONYMOUS_ANSWER_QUERY_NOT_PERMITTED`   | `401`       | `AnswerQuery` was called without a project credential. `domain` is `developerknowledge.googleapis.com` . No `RetryInfo` is included.                                   | Supply a project credential, or use `SearchDocumentChunks` and `GetDocument` instead. |
| `KEYLESS_ACCESS_TEMPORARILY_DISABLED`    | `429`       | Unauthenticated access is temporarily disabled on the service side. `domain` is `developerknowledge.googleapis.com` . No `RetryInfo` is included.                      | Retry later or supply a project credential.                                           |
| `RATE_LIMIT_EXCEEDED`                    | `429`       | The shared capacity for all unauthenticated requests is exhausted, or unauthenticated access is turned off. `domain` is `googleapis.com` . No `RetryInfo` is included. | Retry with exponential backoff or supply a project credential.                        |

The following example shows the response to an unauthenticated `SearchDocumentChunks` request that exceeded the per-minute limit:

```json
{
  "error": {
    "code": 429,
    "message": "Rate limit exceeded for unauthenticated access to SearchDocumentChunks. Please retry after 1m0s or provide an API key. See https://g.dev/cloud/dk-api-auth to set up authentication.",
    "status": "RESOURCE_EXHAUSTED",
    "details": [
      {
        "@type": "type.googleapis.com/google.rpc.ErrorInfo",
        "reason": "UNAUTHENTICATED_IP_RATE_LIMIT_EXCEEDED",
        "domain": "developerknowledge.googleapis.com"
      },
      {
        "@type": "type.googleapis.com/google.rpc.RetryInfo",
        "retryDelay": "60s"
      },
      {
        "@type": "type.googleapis.com/google.rpc.Help",
        "links": [
          {
            "description": "Configure an API key for the Developer Knowledge API.",
            "url": "https://g.dev/cloud/dk-api-auth"
          }
        ]
      }
    ]
  }
}
```

Wait at least as long as `retryDelay` before retrying. For retry and backoff guidance, check out [Error handling, rate limiting, and quota management](https://developers.google.com/knowledge/error-handling-and-limits) .

### Get higher quotas

Because unauthenticated rate limits aren't tied to a Google Cloud project, you can't increase them in Cloud Quotas. To use dedicated per-project quotas instead, authenticate your requests with a Google Cloud project in one of the following ways:

- **API key** : create an API key in your project and send it in the `X-Goog-Api-Key` header (or the `key` query parameter).
- **OAuth 2.0 or Application Default Credentials** : send a bearer token in the `Authorization` header, and specify your billing project in the `X-Goog-User-Project` header when using user credentials or overriding the default project.

Once authenticated, your requests use [per-project quotas](https://developers.google.com/knowledge/quota#project-quotas) , and you can request quota increases in the Google Cloud console. Follow the [Authentication](https://developers.google.com/knowledge/api#authentication) guide to set up credentials.

## Related content

- [Error handling, rate limiting, and quota management](https://developers.google.com/knowledge/error-handling-and-limits)
- [Developer Knowledge API authentication](https://developers.google.com/knowledge/api#authentication)
- [View and manage quotas](https://cloud.google.com/docs/quotas/view-manage)
