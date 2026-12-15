# Patterns

All examples run on a server. `websiteId` is the brand id.

## Client and errors

```ts
import {
	createNotouApi,
	isNotouApiError,
	NotouApiConnectionError,
} from "@notou.ai/sdk/api";

const notou = createNotouApi({ apiKey: process.env.NOTOU_API_KEY });

try {
	const pages = await notou.analytics.pages({
		websiteId,
		startAt: "2026-12-01T00:00:00Z",
		endAt: "2026-12-08T00:00:00Z",
	});
} catch (error) {
	if (isNotouApiError(error)) {
		// status, code, message, hint, requestId, next, fields, details
		if (error.code === "insufficient_scope") {
			// details.requiredScope names the scope the key needs
		}
		console.error(error.code, error.hint, error.requestId);
	} else if (error instanceof NotouApiConnectionError) {
		// no response: retry later
	}
	throw error;
}
```

## Lists

```ts
for await (const domain of notou.paginate(
	(cursor) => notou.visibility.citedDomains({ websiteId, cursor }),
	{ items: "rows" }
)) {
	console.log(domain);
}
```

## Jobs with a quote

```ts
const result = await notou.runJob({
	quote: () => quoteTheWork(),
	approve: (quote) => quote.credits <= creditBudget, // a limit a person set
	start: (quote, { idempotencyKey }) => startTheWork(quote, idempotencyKey),
	get: (job) => readTheJob(job),
});
if (!result.started) {
	console.log("Not started:", result.quote);
}
```

Use the quote, start and get operations of the work (for example a Content Agent job). `waitFor` alone polls a job that has started: `notou.waitFor(job, (job) => readTheJob(job))`.

## Idempotency

```ts
await notou.prompts.create(
	{
		websiteId,
		name: "AI visibility tools",
		template: "best tools for AI visibility",
	},
	{ idempotencyKey: `weekly-import:${row.id}` }
);
```

A stable key makes a second run of the same work a replay, not a copy.

## Rate limits

`notou.lastRateLimit()` gives the limit, the requests left and the reset time of the last response. The client retries `429` and `5xx` twice, and waits for `Retry-After`.

## Any route

`notou.request({ method, path, query, body })` calls a public route that has no method yet in the installed version.
