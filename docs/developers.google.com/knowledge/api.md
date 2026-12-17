---
name: documents/developers.google.com/knowledge/api
uri: https://developers.google.com/knowledge/api
title: Developer Knowledge API
description: The Developer Knowledge API and MCP server provide access to Google's developer knowledge.
data_source: developers.google.com
---

The Developer Knowledge API provides programmatic access to Google's public developer documentation, letting you integrate this knowledge base into your own applications and workflows.

## Overview

Use the Developer Knowledge API to access machine-readable Google developer documentation. The API provides methods to search and retrieve documents, and answer queries:

- The [`documents.searchDocumentChunks`](https://developers.google.com/knowledge/reference/rest/v1/documents/searchDocumentChunks) method returns relevant page URIs and content snippets based on a query.
- The [`documents.get`](https://developers.google.com/knowledge/reference/rest/v1/documents/get) and [`documents.batchGet`](https://developers.google.com/knowledge/reference/rest/v1/documents/batchGet) methods retrieve the full Markdown content of one or more documents.
- The [`answerQuery`](https://developers.google.com/knowledge/reference/rest/v1/TopLevel/answerQuery) method generates answers grounded in the documentation corpus with source citations.

The Developer Knowledge API supports searching and retrieving documentation pages as unstructured Markdown content. To view the documentation sources included in the corpus, see the [Corpus reference](https://developers.google.com/knowledge/reference/corpus-reference) .

### Ways to use Developer Knowledge

You can access Developer Knowledge through the following surfaces depending on your workflow and application architecture:

- **Developer Knowledge MCP server:** connect AI agents, integrated development environment (IDE) assistants, and developer tools to the Model Context Protocol (MCP) server at `https://developerknowledge.googleapis.com/mcp` for dynamic tool-based retrieval ( `search_documents` , `get_documents` , and `answer_query` ). For setup and client configuration, see [Connect to the Developer Knowledge MCP server](https://developers.google.com/knowledge/mcp) . For tool definitions and parameters, see the [MCP reference](https://developers.google.com/knowledge/reference/mcp) .
- **REST API:** execute HTTP requests, such as `POST /v1:answerQuery` and `GET /v1/documents:searchDocumentChunks` , by using an API key or OAuth 2.0 and Application Default Credentials. To get started, follow [Get started with the Developer Knowledge API](https://developers.google.com/knowledge/quickstart) . For step-by-step examples, see [Search and retrieve documents](https://developers.google.com/knowledge/search-retrieve) and [Generate answers from documentation](https://developers.google.com/knowledge/answer-query) . For endpoint specifications and parameters, see the [REST reference](https://developers.google.com/knowledge/reference/rest) .
- **gRPC API:** integrate high-throughput gRPC services by using the `google.developers.knowledge.v1.DeveloperKnowledge` service definition. For service definitions and method specifications, see the [RPC reference](https://developers.google.com/knowledge/reference/rpc) .
- **Client libraries:** integrate the Developer Knowledge API into your applications by using idiomatic Google Cloud client libraries for C#, Go, Java, Node.js and TypeScript, PHP, Python, and Ruby. For code samples, see [Use client libraries with the Developer Knowledge API](https://developers.google.com/knowledge/quickstart-client-libraries) . For installation instructions, see [Developer Knowledge API client libraries](https://developers.google.com/knowledge/client-libraries) .
- **Google Cloud CLI:** run `gcloud developer-knowledge` commands from your terminal to search document chunks, fetch Markdown content, and generate answers, and use `gcloud` commands to manage API services and configure authentication. For setup and examples, see [Use the gcloud CLI with the Developer Knowledge API](https://developers.google.com/knowledge/quickstart-gcloud) . For command definitions and parameters, see the [`gcloud developer-knowledge` reference](https://docs.cloud.google.com/sdk/gcloud/reference/developer-knowledge) .

> **Tip:** If you're using an AI coding assistant, install the [`retrieving-developer-knowledge`](https://github.com/google/skills/tree/main/skills/developers/retrieving-developer-knowledge) agent skill by running `npx skills add google/skills --skill retrieving-developer-knowledge` . This skill gives your assistant built-in instructions on which Developer Knowledge MCP server tool to pick, how to handle errors, and how to call the REST API with `curl` if the MCP server isn't available. To learn more, see [Use the Developer Knowledge agent skill](https://developers.google.com/knowledge/mcp#agent-skill) .

### Choose between the API and the MCP server

The Developer Knowledge API and the Developer Knowledge MCP server are designed for different integration needs:

- **Use the Developer Knowledge API, client libraries, or gcloud CLI** when:
  - Your project doesn't use an AI agent.
  - You want to define custom tools or tool sets for your agent.
  - You want to process or combine results before passing them to a model (for example, checking document byte length before fetching full content).
  - You need to [filter search results](https://developers.google.com/knowledge/search-retrieve#filter-results) (such as by `data_source` or `update_time` ) or apply [field masks](https://developers.google.com/knowledge/search-retrieve#field-masks) .
- **Use the Developer Knowledge MCP server and agent skill** when:
  - You want to connect an AI coding assistant or agent without writing custom tool definitions and descriptions.
  - You want automatic updates as the Developer Knowledge MCP server adds new capabilities.
  - You don't need custom metadata filtering on search results.

## Use cases

Common use cases for the Developer Knowledge API include the following:

- **Retrieval-Augmented Generation (RAG) pipelines:** use the Developer Knowledge API as a retrieval mechanism in your custom RAG workflows. By querying the API through REST or client libraries, your application can fetch up-to-date documentation chunks to provide context for model responses.

- **AI agent context:** connect IDE assistants, AI bots, and plugins to the Developer Knowledge MCP server or use agent skills, such as the open-source [Retrieving Developer Knowledge skill](https://github.com/google/skills/tree/main/skills/developers/retrieving-developer-knowledge) , with built-in REST fallback to dynamically inject architectural guidelines, API references, and code snippets into your agent's context window.

  **Agent quota management and search fallback:** generative synthesis with `answerQuery` consumes large language model quota and has stricter rate limits than semantic search. When building AI agents, configure them to catch `429 Resource Exhausted` errors on `answerQuery` and automatically fall back to [`documents.searchDocumentChunks`](https://developers.google.com/knowledge/reference/rest/v1/documents/searchDocumentChunks) . The agent can then retrieve raw Markdown snippets and synthesize answers locally without interrupting user workflows. For retry strategies and quota management best practices, see [Error handling, rate limiting, and quota management](https://developers.google.com/knowledge/error-handling-and-limits) .

- **Interactive doc search:** build enhanced, semantic search interfaces and developer portals over Google documentation repositories, allowing you to query for concepts naturally rather than relying strictly on keyword matching.

## Enable the API

To get dedicated per-project quotas for the Developer Knowledge API, enable it for your Google Cloud project. You can also try the API without a project; refer to [Unauthenticated access](https://developers.google.com/knowledge/api#unauthenticated-access) .

> **Tip:** If you don't have a Google Cloud project, create one using the [Google Cloud](https://developers.google.com/workspace/guides/create-project) or [Firebase](https://firebase.google.com/docs/android/setup#create-firebase-project) instructions.

1.  Open the [Developer Knowledge API page](https://console.cloud.google.com/apis/library/developerknowledge.googleapis.com) in the Google APIs library.
2.  Check that you have the correct project selected in which you intend to use the API.
3.  Click **Enable** . No specific IAM roles are required to enable or use the API.

## Authentication

You can authenticate requests to the Developer Knowledge API using one of the following methods. Authenticated requests are associated with your Google Cloud project and use its [per-project quotas](https://developers.google.com/knowledge/quota#project-quotas) :

- **API key** : authenticate direct [REST requests](https://developers.google.com/knowledge/quickstart) or the [Developer Knowledge MCP server](https://developers.google.com/knowledge/mcp) using the `key` query parameter or the `X-Goog-Api-Key` header.
- **Application Default Credentials (ADC), OAuth 2.0, or service accounts** : authenticate requests when using the official [client libraries](https://developers.google.com/knowledge/quickstart-client-libraries) or production workflows. To learn more about setting up credentials, refer to the [Application Default Credentials documentation](https://cloud.google.com/docs/authentication/provide-credentials-adc) .
- **User credentials (gcloud CLI)** : authenticate CLI requests by signing in to your Google Cloud account with [`gcloud auth login`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/login) . Refer to the [gcloud CLI quickstart](https://developers.google.com/knowledge/quickstart-gcloud) for setup instructions.

### Unauthenticated access

You can call the Developer Knowledge API REST and RPC endpoints, or connect to the [Developer Knowledge MCP server](https://developers.google.com/knowledge/mcp) , without any credentials before setting up a Google Cloud project. Unauthenticated access is available for `SearchDocumentChunks` , `GetDocument` , and `BatchGetDocuments` ; `AnswerQuery` requires a project credential. Unauthenticated requests share per-IP [rate limits](https://developers.google.com/knowledge/quota#unauthenticated-limits) that are much lower than per-project quotas. When you exceed these limits, the API returns a `429 RESOURCE_EXHAUSTED` error. For dedicated quotas, authenticate using one of the methods in [Authentication](https://developers.google.com/knowledge/api#authentication) .

### OAuth scopes

When authenticating with OAuth 2.0 or service accounts, the Developer Knowledge API and Developer Knowledge MCP server accept the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform` : default scope used by Application Default Credentials (ADC), the gcloud CLI, and official Google Cloud client libraries.
- `https://www.googleapis.com/auth/devprofiles.full_control` : scope used for user OAuth 2.0 consent flows and MCP server integrations.
- `https://www.googleapis.com/auth/developerprofiles.readonly` : read-only scope supported for service accounts and credentials that don't require an end-user OAuth consent screen.

### Bearer token authorization

To authenticate direct REST requests with a service account or OAuth 2.0 access token, pass the token in the `Authorization: Bearer` header and specify your billing project in `X-Goog-User-Project` :

```bash
export ACCESS_TOKEN=$(gcloud auth print-access-token)
curl -X POST "https://developerknowledge.googleapis.com/v1:answerQuery" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "X-Goog-User-Project: PROJECT_ID" \
  -H "Content-Type: application/json" \
  -d '{"query": "How do I create a BigQuery dataset?"}'
```

Replace `PROJECT_ID` with your Google Cloud project ID.

For Python, Node.js, Go, and Java applications, the official client libraries handle Application Default Credentials (ADC) and token refreshes automatically. For examples, refer to [Use client libraries with the Developer Knowledge API](https://developers.google.com/knowledge/quickstart-client-libraries) .

## Included documentation

To find out what documentation you can search and retrieve, see the [Corpus reference](https://developers.google.com/knowledge/reference/corpus-reference) .

The Developer Knowledge API aims to provide access to the latest Google developer documentation. Our goal is to re-index content within 48 hours of publication so that new or updated documentation is available within 2 business days.

## Known limitations

- **Markdown quality:** the API generates Markdown from source HTML, which might produce minor formatting discrepancies.
- **Content scope:** the corpus includes only public documentation pages listed in the [Corpus reference](https://developers.google.com/knowledge/reference/corpus-reference) . The corpus doesn't include content from external sources such as GitHub repositories, open-source project sites, blogs, or video platforms.
