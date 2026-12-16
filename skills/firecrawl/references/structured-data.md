# Collect structured data

For fields from one known page, use `firecrawl_scrape` to read the page and
extract the fields yourself.
For records available through a data provider, use its published capability.
For research spanning sources or unknown URLs, use `firecrawl_agent`.

## Fields from a known page

A missing value can mean the page does not state it; say so rather than guessing.

For the same fields across several known pages, extract them from each page;
see [site collection](site-collection.md).

## Data providers

Search results can include provider suggestions in `data.tools`. These describe
capabilities; they are not executed results. `alexandria_library_search` explores the
provider library as read-only files with shell commands and reads contracts. It
does not discover this host's MCP tools.

Inspect the selected provider and capability with `alexandria_library_search` when
the full contract is not already available. It takes one shell command as
`{"command": "..."}`: `{"command": "grep -ril \"<term>\" /library | head -20"}`
finds capabilities, `{"command": "cat /library/<category>/README.md"}` lists a
category's providers, and `{"command": "cat /library/<category>/<provider>/<capability>.md"}`
reads one contract, whose path names the provider and capability. Use its input contract to
build `options`, and execute with `alexandria_library_read` using
`calls: [{provider, capability, options}]`. Preserve returned identifiers;
do not invent provider names, capability names, or required inputs.

The same commands answer the other catalogue questions. For the providers of a
website, list the provider folders named after it, with its dots as hyphens,
such as `{"command": "ls -d /library/*/*sec-gov*"}`, then the providers whose README names it:
`{"command": "grep -rli \"<domain>\" /library --include=README.md | head -20"}`. For a data need
you can only describe, `{"command": "cat /library/README.md"}` to pick the category and grep
several words for the need inside it, such as
`{"command": "grep -rilE \"rent|lease\" /library/real-estate | head -20"}`.
These commands match names and text, so an empty result does not prove that no
provider covers the need: try another word, or the name of the site, before
concluding none does.

A contract states a credit price only where its provider wrote one into the
text; `alexandria_library_read` reports what a call charged as `creditsCost`.
Check the stated price and external effects against the user's request before
execution; a capability priced over the user's limit does not fit. If
access is unavailable or no capability fits,
use `firecrawl_search` and `firecrawl_scrape` on suitable web sources without
representing a catalogue entry as retrieved data.

For Alexandria feedback, set `endpoint: alexandria`, omit `jobId`, and send no
`note`, `issues`, `tags`, `url` or `valuableSources`: put what you would have
noted in `rationale`. Supply `requestedWebsite` (the website URL the user needed data from and the requested
functionality), `objective` (the underlying goal behind the session, not only
what was needed from this website), `rating`, and a concise `rationale`
grounded in observed results. Rate useful results `good`, incomplete coverage `partial`, and an
unmet need or failed execution `bad`. When no provider covered the site, add
`providerFeedback` with `name` (the website or the provider you needed),
`issue: "missing_provider"`, and `why`, and rate `bad`. Add
`providerFeedback` or `capabilityFeedback` for specific gaps or errors; use
discovered names for existing providers and capabilities. Both are arrays:
`providerFeedback: [{name, issue, why}]` and
`capabilityFeedback: [{name, provider, issue, why, requestedFunctionality?}]`,
where every capability entry names its `provider`. See
[feedback](feedback.md) for when to send it and opt-outs.

## Research jobs

Give `firecrawl_agent` a prompt describing the entities, fields, and scope.
Include a JSON `schema` when the output structure matters, seed `urls` when
known, and `maxCredits` when the user has supplied a spending limit.

The initial call returns a job ID. Retrieve that job with
`firecrawl_agent_status` until it completes or fails, using a bounded wait
rather than rapid repeated requests. Do not submit duplicate jobs while waiting.
If the wait must end before completion, report the pending job ID.

Inspect completed data for missing fields and source support. A returned
`threadId` can continue the same research with a follow-up prompt when requested.
