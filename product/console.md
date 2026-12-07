# Experience layer: React console

The console is a client of the public REST API like any other, not a privileged backdoor. That keeps the API honest and gives customers everything the console can do.

## Schema workspace

Code editor with live validation, a diff against the active version, a test runner for fixture decisions, and an activate button that stays disabled until tests pass.

## Why was this decided?

Paste or pick a subject, permission and resource. See the evaluation tree from the Explain endpoint, with each relation that granted or blocked access. This is where the product earns trust.

## Relationship explorer

Browse tuples by resource or subject, see inbound and outbound edges, and preview the effect of a delete before running it.

## Check playground

Run checks with a consistency mode selector and a revision field, so people can see staleness behavior instead of reading about it.

## Audit and live tail

Searchable decision and admin log, with a live tail over Server-Sent Events from the Watch endpoint.

## Keys, tenants, usage

Scoped key creation with one-time secret display, rotation, quotas, and latency and error charts built from the service's own metrics.
