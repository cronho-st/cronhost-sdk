# Cronhost SDK

Official TypeScript SDK for [Cronhost](https://cronho.st) - schedule HTTP requests with cron expressions.

## Installation

```bash
npm install cronhost
```

## Quick Start

```typescript
import { Cronhost } from "cronhost";

const cronhost = new Cronhost({
  apiKey: "ch_your_api_key_here",
});

// Create a new schedule
const schedule = await cronhost.createSchedule({
  name: "Daily Health Check",
  cronExpression: "0 9 * * *", // 9 AM daily
  timezone: "UTC",
  endpoint: "https://api.example.com/health",
  httpMethod: "GET",
});

// Get all schedules
const schedules = await cronhost.getSchedules();

// Get job history for a schedule (paginated)
const page = await cronhost.getJobs({ scheduleId: schedule.id });
console.log(page.jobs, page.total, page.totalPages);
```

## API Reference

### Configuration

```typescript
const cronhost = new Cronhost({
  apiKey: "ch_your_api_key_here",
  // baseUrl defaults to https://cronho.st
  // headers (optional) are sent on every request, e.g. { "User-Agent": "my-app/1.0" }.
  // They can't replace the x-api-key header.
});
```

### Schedule Management

- `getSchedules()` - List all schedules
- `getSchedule(id)` - Get a specific schedule
- `createSchedule(data)` - Create a schedule (pass an array to bulk create up to 1000)
- `updateSchedule(id, data)` - Update an existing schedule
- `deleteSchedule(id)` - Delete a schedule
- `triggerSchedule(id)` - Manually trigger a schedule; returns the new job's id (string)
- `toggleSchedule(id, enabled)` - Enable/disable a schedule; returns the updated schedule
- `testRequest(data)` - Send one request now and get the response back, without saving anything

### Test a request

`testRequest` sends one request with the same fields a schedule uses and returns
the status, timing, and up to 64 KB of the body. Nothing is saved, and it doesn't
count toward your monthly executions. Pass `responseChecks` to see how each rule
would score this response before you save it on a schedule:

```typescript
const result = await cronhost.testRequest({
  endpoint: "https://api.example.com/sync",
  httpMethod: "GET",
  responseChecks: [{ type: "json_equals", path: "status", value: "ok" }],
});

console.log(result.statusCode, result.durationMs, result.ok);
for (const check of result.checks ?? []) {
  console.log(check.rule.type, check.passed, check.reason);
}
```

`timeoutSeconds` defaults to 10 and is clamped to 1-300. `ok` is true when the
response would count as a successful run. When no response comes back, `error`
says why and `statusCode` is `null`. The endpoint must be a public URL, and test
requests are rate limited per account.

### Execution model

- Success is `status < 400` by default. Override per schedule with
  `expectedStatusCodes`, a comma-separated list of 3-digit codes and ranges
  (e.g. `"200-299,410"`). Blank or omitted means the default rule.
- `maxRetries` is the total number of attempts including the first, clamped to
  1-10 (a value of 0 is treated as 1). Retries fire only for `5xx`, `408`,
  `429`, timeouts, and network errors, with exponential backoff. Deterministic
  `4xx` responses are not retried.
- `timeoutSeconds` is clamped to 1-300.
- A monthly execution is a scheduled run or a manual trigger. Retries do not
  count toward your plan's execution quota.

```typescript
await cronhost.createSchedule({
  name: "Sync",
  cronExpression: "*/30 * * * *",
  timezone: "UTC",
  endpoint: "https://api.example.com/sync",
  httpMethod: "POST",
  maxRetries: 5,
  timeoutSeconds: 30,
  expectedStatusCodes: "200-299,202",
});
```

### Response checks

A `200` with `{"status":"error"}` in the body is still a broken job. Add
`responseChecks` to fail a run on the body or timing, not just the status code:

```typescript
await cronhost.createSchedule({
  name: "Nightly sync",
  cronExpression: "0 2 * * *",
  timezone: "UTC",
  endpoint: "https://api.example.com/sync",
  httpMethod: "POST",
  responseChecks: [
    { type: "json_equals", path: "status", value: "ok" },
    { type: "body_not_contains", value: "rate limit" },
  ],
});
```

Rule types: `body_contains`, `body_not_contains`, `json_equals`, `json_exists`,
and `max_response_ms`. A failed check is not retried. Free allows 1 check per
schedule, paid plans 5. Update with `responseChecks: []` to remove them.

### Keep-alive

A keep-alive pings a URL with `GET` every 10 minutes so an app on a host that
sleeps when idle stays awake. Pings don't count toward your execution quota or
schedule limit; each plan has its own keep-alive limit (Free 3, Hobby 10,
Starter 25, Pro 50).

- `createKeepAlive({ endpoint, name? })` - Create a keep-alive
- `getKeepAlives()` - List keep-alives (schedules with `kind: "keepalive"`)

A keep-alive is a schedule, so pause, rename, change the URL, trigger, or delete
it with the schedule methods. Only `name`, `description`, and `endpoint` can be
updated.

```typescript
const keepAlive = await cronhost.createKeepAlive({
  endpoint: "https://my-app.onrender.com/health",
});
```

Only ping apps you own or are allowed to ping. Your host's terms still apply.

### Usage

`getUsage()` returns your plan, its limits, and what you've used this month. A
`null` limit means unlimited.

```typescript
const usage = await cronhost.getUsage();

console.log(usage.plan); // "free" | "hobby" | "starter" | "pro"
console.log(usage.schedules); // { current, limit }
console.log(usage.keepAlives); // { current, limit }
console.log(usage.executions); // { used, limit, periodKey: "YYYY-MM" }
console.log(usage.minIntervalMinutes, usage.responseChecksPerSchedule);
```

### Job Management

- `getJobs(params)` - List a schedule's jobs. `scheduleId` is required; returns a
  paginated `JobsPage` (`{ jobs, page, pageSize, totalPages, total }`).
- `getJob(id)` - Get a specific job

```typescript
const page = await cronhost.getJobs({
  scheduleId: schedule.id,
  status: "FAILED", // optional
  page: 1, // 1-based, optional
  pageSize: 50, // optional, max 100
});
```

### Notification Channels

Channels are the destinations that receive alerts. Read responses never include
secrets (webhook URLs, bot tokens).

- `listNotificationChannels()` - List your channels
- `createNotificationChannel(data)` - Create a channel (`email`, `slack`, `discord`, `telegram`)
- `getNotificationChannel(id)` - Get one channel
- `updateNotificationChannel(id, data)` - Update a channel's label and/or config
- `deleteNotificationChannel(id)` - Delete a channel
- `verifyNotificationChannel(id)` - Send a test notification and mark verified on success

```typescript
const channel = await cronhost.createNotificationChannel({
  type: "slack",
  label: "Ops alerts",
  config: { webhookUrl: "https://hooks.slack.com/services/..." },
});

await cronhost.verifyNotificationChannel(channel.id);
```

### Schedule Notification Preferences

Choose which outcomes notify you for a schedule and which verified channels
receive them.

- `getScheduleNotifications(scheduleId)` - Read a schedule's preference
- `setScheduleNotifications(scheduleId, data)` - Set the preference

```typescript
await cronhost.setScheduleNotifications(schedule.id, {
  notifyOn: "failure", // "none" | "success" | "failure" | "both"
  channelIds: [channel.id],
});
```

`channelIds` is required when `notifyOn` is not `"none"`, every channel must be
verified, and `success`/`both` require at least one webhook channel (Slack,
Discord, or Telegram). Some outcomes and channel types are gated by plan.

## Migrating from 1.x

- `getJobs()` now requires `params.scheduleId` and returns a paginated
  `JobsPage` instead of `Job[]`. Read the rows from `page.jobs`.
- `GetJobsParams` uses `pageSize` instead of `limit` (the API still accepts
  `limit` as an alias) and `scheduleId` is now required.

## Documentation

For complete API documentation, visit [docs.cronho.st](https://docs.cronho.st)

## License

MIT
