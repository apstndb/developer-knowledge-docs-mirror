---
name: documents/developers.google.com/knowledge/release-notes
uri: https://developers.google.com/knowledge/release-notes
title: Developer Knowledge release notes
description: The Developer Knowledge API and MCP server provide access to Google's developer knowledge.
data_source: developers.google.com
---

This page provides information about updates to the Developer Knowledge API and Developer Knowledge MCP server. Check this page for announcements about new or updated features, bug fixes, and known issues.

To get the latest product updates delivered to you, add the URL of this page to your [feed reader](https://wikipedia.org/wiki/Comparison_of_feed_aggregators) , or add the feed URL directly: `https://developers.google.com/feeds/developer-knowledge-release-notes.xml` .

## December 16, 2026

Feature

The Developer Knowledge API and Developer Knowledge MCP server now support unauthenticated access. You can try `SearchDocumentChunks` , `GetDocument` , and `BatchGetDocuments` (and the `search_documents` and `get_documents` MCP tools) without an API key or any other credentials, subject to shared per-IP [rate limits](https://developers.google.com/knowledge/quota#unauthenticated-limits) . `AnswerQuery` still requires a Google Cloud project. For dedicated per-project quotas, [authenticate](https://developers.google.com/knowledge/api#authentication) with a Google Cloud project as before.

## December 14, 2026

Feature

The following domains are now included in the corpus:

- [openxla.org](https://openxla.org)
- [webrtc.org](https://webrtc.org)

See the full list of supported domains in the [Corpus Reference](https://developers.google.com/knowledge/reference/corpus-reference) .

## December 08, 2026

Feature

`AnswerQuery` and `SearchDocumentChunks` now support `*` wildcards when filtering on the `uri` field. For more information, see [Filter search results](https://developers.google.com/knowledge/search-retrieve#filter-results) and the reference for [`AnswerQueryRequest.filter`](https://developers.google.com/knowledge/reference/rest/v1/TopLevel/answerQuery#body.request_body.FIELDS.filter) and [`SearchDocumentChunksRequest.filter`](https://developers.google.com/knowledge/reference/rest/v1/documents/searchDocumentChunks#body.QUERY_PARAMETERS.filter) .

## November 24, 2026

Breaking

The `ai.google.dev` domain has been removed from the corpus because it has been deprecated and its documentation has migrated. Gemini API documentation is now available under `aistudio.google.com` .

See the full list of supported domains in the [Corpus Reference](https://developers.google.com/knowledge/reference/corpus-reference) .

## November 18, 2026

Feature

The following domain is now included in the corpus:

- [pay.google.com](https://pay.google.com)

See the full list of supported domains in the [Corpus Reference](https://developers.google.com/knowledge/reference/corpus-reference) .

## November 10, 2026

Feature

The following domain is now included in the corpus:

- [source.android.com](https://source.android.com)

See the full list of supported domains in the [Corpus Reference](https://developers.google.com/knowledge/reference/corpus-reference) .

## November 03, 2026

Feature

The following domain is now included in the corpus:

- [aistudio.google.com](https://aistudio.google.com) (Gemini API documentation, migrated from `ai.google.dev` )

See the full list of supported domains in the [Corpus Reference](https://developers.google.com/knowledge/reference/corpus-reference) .

## October 28, 2026

Change

`AnswerQuery` now enforces a default per-minute quota limit of 10 requests per minute per project in addition to the existing 50 requests per day per project limit. For more information, see [Quotas and limits](https://developers.google.com/knowledge/quota) .

## October 09, 2026

Feature

`AnswerQuery` uses the [`gemini-3.5-flash`](https://docs.cloud.google.com/generative-ai-app-builder/docs/answer-generation-models#models) model.

Fixed

The `AnswerQuery` service is restored, and answers are no longer truncated.

## October 08, 2026

Issue

`AnswerQuery` is experiencing degraded service with truncated responses. We are actively working on a fix.

Feature

[Client libraries](https://developers.google.com/knowledge/client-libraries) for the Developer Knowledge API are available for C#, Go, Java, Node.js, PHP, Python, and Ruby languages.

## October 01, 2026

Feature

The following domain is now included in the corpus:

- [knowledge.workspace.google.com](https://knowledge.workspace.google.com)

See the full list of supported domains in the [Corpus Reference](https://developers.google.com/knowledge/reference/corpus-reference) .

## September 25, 2026

Feature

The [`retrieving-developer-knowledge`](https://github.com/google/skills/tree/main/skills/developers/retrieving-developer-knowledge) agent skill is now available in the [`google/skills`](https://github.com/google/skills) repository. This skill helps AI coding assistants choose the right Developer Knowledge MCP server tool and fall back to the REST API when MCP is unavailable. For more information, see [Use the Developer Knowledge agent skill](https://developers.google.com/knowledge/mcp#agent-skill) .

## September 22, 2026

Feature

[`gcloud developer-knowledge`](https://cloud.google.com/sdk/gcloud/reference/developer-knowledge) commands are generally available (GA) in the [`gcloud` CLI](https://cloud.google.com/sdk) .

- [`gcloud developer-knowledge answer-query`](https://cloud.google.com/sdk/gcloud/reference/developer-knowledge/answer-query) : Generate answers to queries drawn from developer documentation.
- [`gcloud developer-knowledge documents describe`](https://cloud.google.com/sdk/gcloud/reference/developer-knowledge/documents/describe) : Retrieve document metadata and content views.
- [`gcloud developer-knowledge documents search-chunks`](https://cloud.google.com/sdk/gcloud/reference/developer-knowledge/documents/search-chunks) : Search relevant document chunks for a given query.

## September 09, 2026

Feature

[`gcloud beta developer-knowledge`](https://cloud.google.com/sdk/gcloud/reference/beta/developer-knowledge) commands are available in the 'beta' component of the [`gcloud` CLI](https://cloud.google.com/sdk) .

- [`gcloud beta developer-knowledge answer-query`](https://cloud.google.com/sdk/gcloud/reference/beta/developer-knowledge/answer-query) : Generate answers to queries drawn from developer documentation.
- [`gcloud beta developer-knowledge documents describe`](https://cloud.google.com/sdk/gcloud/reference/beta/developer-knowledge/documents/describe) : Retrieve document metadata and content views.
- [`gcloud beta developer-knowledge documents search-chunks`](https://cloud.google.com/sdk/gcloud/reference/beta/developer-knowledge/documents/search-chunks) : Search relevant document chunks for a given query.

## August 27, 2026

Feature

Filtering is now generally available (GA) in the v1 API for `AnswerQueryRequest` . For more information, see the reference for [`AnswerQueryRequest.filter`](https://developers.google.com/knowledge/reference/rest/v1/TopLevel/answerQuery#body.request_body.FIELDS.filter) .

## August 25, 2026

Feature

The following domain is now included in the corpus:

- [genkit.dev](https://genkit.dev)

See the full list of supported domains in the [Corpus Reference](https://developers.google.com/knowledge/reference/corpus-reference) .

## August 21, 2026

Feature

`DocumentChunk` messages in the v1 API now include a `relevance_score` field in the range `[0.0, 1.0]` , indicating the chunk's relevance to `AnswerQuery` or `SearchDocumentChunks` queries.

## August 18, 2026

Feature

(v1alpha) [`gcloud alpha developer-knowledge`](https://cloud.google.com/sdk/gcloud/reference/alpha/developer-knowledge) commands are available in the 'alpha' component of the [`gcloud` CLI](https://cloud.google.com/sdk) .

- [`gcloud alpha developer-knowledge answer-query`](https://cloud.google.com/sdk/gcloud/reference/alpha/developer-knowledge/answer-query) : Generate answers to queries drawn from developer documentation.
- [`gcloud alpha developer-knowledge documents describe`](https://cloud.google.com/sdk/gcloud/reference/alpha/developer-knowledge/documents/describe) : Retrieve document metadata and content views.
- [`gcloud alpha developer-knowledge documents search-chunks`](https://cloud.google.com/sdk/gcloud/reference/alpha/developer-knowledge/documents/search-chunks) : Search relevant document chunks for a given query.

## August 07, 2026

Feature

(v1alpha) `DocumentChunk` messages now include a `relevance_score` field in the range `[0.0, 1.0]` , indicating the chunk's relevance to `AnswerQuery` or `SearchDocumentChunks` queries.

Feature

(v1alpha) `AnswerQueryRequest` now supports filtering search results using the `filter` field. For more information, see the reference for [`AnswerQueryRequest.filter`](https://developers.google.com/knowledge/reference/rest/v1alpha/TopLevel/answerQuery#body.request_body.FIELDS.filter) .

## July 27, 2026

Feature

The Developer Knowledge API now supports the `https://www.googleapis.com/auth/developerprofiles.readonly` OAuth scope.

## July 17, 2026

Feature

The `AnswerQuery` endpoint is now Generally Available (GA). For more information, see [Generate answers from documentation](https://developers.google.com/knowledge/answer-query) .

## July 09, 2026

Feature

The maximum allowed `page_size` for `SearchDocumentChunks` has been increased from 20 to 100.

Change

For `SearchDocumentChunks` , `page_size` values greater than 100 are now coerced to 100 rather than returning an `INVALID_ARGUMENT` error.

## July 02, 2026

Feature

`Document` messages now include a `content_length_bytes` field, which denotes the length of the `content` field in bytes.

## June 09, 2026

Feature

`AnswerQuery` now uses the [`gemini-3-flash-preview`](https://docs.cloud.google.com/generative-ai-app-builder/docs/answer-generation-models#models) model.

## June 01, 2026

Feature

[`AnswerQuery`](https://developers.google.com/knowledge/answer-query) responses now include `references` and `citations` for the provided answer.

For more information, see [Generate answers from documentation](https://developers.google.com/knowledge/answer-query) .

## May 20, 2026

Feature

The following domains are now included in the corpus:

- [cloud.google.com](https://cloud.google.com)
- [dart.dev](https://dart.dev/)
- [docs.flutter.dev](https://docs.flutter.dev/)
- [mapsplatform.google.com](https://mapsplatform.google.com)

See the full list of supported domains in the [Corpus Reference](https://developers.google.com/knowledge/reference/corpus-reference) .

## April 20, 2026

Feature

The Developer Knowledge API now supports the `AnswerQuery` method, which lets you generate answers to queries drawn from the [Developer Knowledge API corpus](https://developers.google.com/knowledge/reference/corpus-reference) .

For more information, see [Generate answers from documentation](https://developers.google.com/knowledge/answer-query) .

## April 16, 2026

Announcement

The Developer Knowledge API and Developer Knowledge MCP server are now generally available (GA). Use the API and MCP server to give AI-powered development tools the ability to search and retrieve Google's official developer documentation.

## April 14, 2026

Feature

The following domains are now included in the corpus:

- [adk.dev](https://adk.dev)
- [antigravity.google](https://antigravity.google/)
- [geminicli.com](https://geminicli.com)
- [go.dev](https://go.dev)

See the full list of supported domains in the [Corpus Reference](https://developers.google.com/knowledge/reference/corpus-reference) .

## April 09, 2026

Feature

`SearchDocumentChunks` now supports filtering on the Document `data_source` , `update_time` , and `uri` fields. See [Search and retrieve documents](https://developers.google.com/knowledge/search-retrieve) and the reference for [`SearchDocumentChunksRequest.filter`](https://developers.google.com/knowledge/reference/rest/v1alpha/documents/searchDocumentChunks#body.QUERY_PARAMETERS.filter) for more information.

## April 02, 2026

Feature

`Document` messages now include a `data_source` field, which denotes the source of the content that is being returned.

Feature

The Developer Knowledge API now supports the `DocumentView` enum, which lets you request document metadata without retrieving the full document content. `Document` messages now include a `view` field.

Feature

`Document` messages now have an `update_time` field, indicating when the document content or metadata last changed.

Feature

`DocumentChunk` messages now have a `document` field, containing metadata about the document.

## March 15, 2026

Fixed

Fixed an issue where `Document.uri` values lacked a scheme. They now include an `https://` prefix.

## March 08, 2026

Breaking

The `get_document` and `batch_get_documents` MCP tools have been removed. Use the `get_documents` MCP tool instead.

## February 28, 2026

Feature

`Document` messages now include `title` and `description` fields, denoting the title and description of the document.

## February 18, 2026

Change

After March 17, 2026, when you enable the Developer Knowledge API, the Developer Knowledge MCP server is automatically enabled.

## February 04, 2026

Announcement

The Developer Knowledge API and Developer Knowledge MCP server are now in Public Preview. Use the API and MCP server to give AI-powered development tools the ability to search and retrieve Google's official developer documentation.
