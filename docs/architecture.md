# Architecture

## Overview

CSI Mailer is a monorepo bulk email sending service. The system is split into two independently deployed services:

| Layer | Technology | Hosting |
|-------|-----------|---------|
| Frontend | Next.js 15 (App Router) | Vercel |
| Backend | Go AWS Lambda | AWS (via Terraform) |

---

## System Diagram

```mermaid
flowchart TD
    user["User in browser"]
    subgraph frontend["Vercel — Next.js frontend"]
        form["EmailForm"] --> client["streamEmails()"]
        client --> logs["LogStream"]
    end
    subgraph backend["AWS Lambda Function URL"]
        handler["handler()"] --> send["SendEmailWithLogs()"]
        send --> pipe["NDJSON entries via io.PipeWriter"]
    end
    ses["Amazon SES"]
    user --> form
    client -->|HTTPS POST| handler
    pipe -->|NDJSON response via ReadableStream| client
    send -->|AWS SDK: one email per recipient| ses
```

---

## Monorepo Structure

```
csi-mailer/
├── apps/
│   ├── web/          # Next.js frontend
│   ├── backend/      # Go Lambda function
│   └── terraform/    # AWS infrastructure as code
├── docs/             # Documentation
├── vercel.json       # Vercel deployment config
├── turbo.json        # Turborepo task graph
└── package.json      # Root workspace (Bun)
```

---

## Frontend Architecture (`apps/web`)

Built with Next.js 15 App Router and shadcn/ui (Zinc theme).

### Component Tree

```mermaid
flowchart TD
    page["page.tsx"] --> header["Header"]
    page --> form["EmailForm"]
    form --> credentials["Card: AWS Credentials"]
    credentials --> access["Input: Access Key"]
    credentials --> secret["Input: Secret Key with password toggle"]
    credentials --> region["Select: Region"]
    credentials --> sender["Input: Sender Email"]
    form --> content["Card: Email Content"]
    content --> subject["Input: Subject"]
    content --> recipients["RecipientsInput: tag-based multi-email"]
    content --> html["Textarea: HTML Body"]
    content --> text["Textarea: Text Body, optional"]
    form --> logs["LogStream: NDJSON stream viewer"]
```

### Key Files

| File | Purpose |
|------|---------|
| `src/lib/api.ts` | Streaming fetch client — reads NDJSON line by line using `ReadableStream` |
| `src/lib/utils.ts` | `cn()` helper (clsx + tailwind-merge) |
| `src/types/index.ts` | Shared TypeScript types (mirrors Go models) |
| `src/components/email-form.tsx` | Main form with validation and stream handling |
| `src/components/log-stream.tsx` | Real-time delivery log viewer |
| `src/components/recipients-input.tsx` | Tag-style multi-email input with validation |

---

## Backend Architecture (`apps/backend`)

A Go binary compiled for `linux/arm64` and deployed as an AWS Lambda function.

### Request Flow

```mermaid
flowchart TD
    request["Lambda receives APIGatewayProxyRequest"] --> parse["Unmarshal body into models.RequestBody"]
    parse --> valid{"Valid body?"}
    valid -->|No| error["Return streamed error log"]
    valid -->|Yes| streaming{"stream enabled?"}
    streaming -->|Yes| individual["SendEmailWithLogs(): send to each recipient and write NDJSON logs"]
    streaming -->|No| batch["SendEmail(): send all recipients in one SES call"]
    individual --> response["Return LambdaFunctionURLStreamingResponse backed by io.Pipe"]
    batch --> response
```

### Key Models

```go
type RequestBody struct {
    AccessKey  string    `json:"access_key"`
    SecretKey  string    `json:"secret_key"`
    Region     string    `json:"region"`
    Sender     string    `json:"sender"`
    Recipients []*string `json:"recipients"`
    Subject    string    `json:"subject"`
    HtmlBody   string    `json:"html_body"`
    TextBody   string    `json:"text_body"`
    Stream     bool      `json:"stream"`
}

type LogEntry struct {
    Timestamp string       `json:"timestamp"`
    Message   string       `json:"message"`
    Status    string       `json:"status"`  // "info" | "success" | "error"
    Email     *EmailStatus `json:"email,omitempty"`
}
```

---

## Infrastructure (`apps/terraform`)

| Resource | Type | Purpose |
|----------|------|---------|
| `aws_lambda_function` | `provided.al2023` | Runs the Go binary |
| `aws_lambda_function_url` | RESPONSE_STREAM | Exposes Lambda with streaming support |
| `aws_iam_role` | Lambda execution role | Grants SES send permissions |
| `aws_api_gateway_rest_api` | REST API | Alternative HTTP endpoint |

The Lambda Function URL is the primary endpoint (streaming support). API Gateway is included for future extensibility.

---

## Streaming Protocol

The backend streams NDJSON — one JSON object per line:

```
{"timestamp":"2025-01-10T10:00:01Z","message":"Creating AWS session...","status":"info"}
{"timestamp":"2025-01-10T10:00:02Z","message":"AWS session created successfully","status":"success"}
{"timestamp":"2025-01-10T10:00:03Z","message":"email sent successfully to user@example.com","status":"success","email":{"recipient":"user@example.com","success":true}}
{"timestamp":"2025-01-10T10:00:04Z","message":"All emails processed","status":"info"}
```

The frontend reads this via the Fetch API's `ReadableStream`, splitting on `\n` and parsing each line as JSON.
