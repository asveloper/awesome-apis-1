# Contribution Guidelines

Thank you for contributing to Awesome APIs. This repository maintains a curated directory of publicly documented APIs and a dedicated collection of Model Context Protocol (MCP) servers. Contributions must improve the accuracy, usefulness, or maintainability of the directory and follow the structure of the existing [README.md](README.md).

## Scope of contributions

We welcome additions of publicly documented APIs and MCP servers, corrections to existing entries, broken-link reports, and verified updates to authentication, HTTPS, CORS, transport, and availability information. A public API may require an account, credentials, or payment; the access requirements must be represented accurately.

A website, application, SDK, or AI product is not eligible for inclusion solely because it exists. It must expose a genuine, documented API or MCP server that developers or compatible clients can use. List APIs in the appropriate API category and MCP servers in the existing MCP tools section. Do not list ordinary websites as APIs.

## Changes to the directory

For a new listing or a correction, modify only the relevant row in the main README or add a new row within its existing section. Preserve the existing categories, headings, table columns, formatting, and unrelated entries. Do not create new files, folders, categories, standalone product pages, generated data files, or additional documentation as part of a listing submission without prior maintainer approval. Changes to repository infrastructure or maintenance scripts require a separate, clearly scoped proposal.

Search the README before adding a resource. Avoid duplicate listings, alternate URLs for the same service, affiliate links, and unnecessary changes to existing content. Insert API entries alphabetically within their existing category.

## API entry format

Follow the existing five-column API table:

```markdown
| [Service name](https://example.com/docs) | Concise description of the API | `apiKey` | Yes | Unknown |
```

- **API:** Use the official service name and a direct link to its canonical API documentation. Avoid adding a redundant “API” suffix to the name.
- **Description:** Describe the actual developer-facing capability in neutral language. Capitalize the first character, use no more than 100 characters, and omit terminal punctuation.
- **Auth:** Use `apiKey`, `OAuth`, `X-Mashape-Key`, `User-Agent`, or No, as supported by the current validator. Enclose authentication methods in backticks; leave No unformatted.
- **HTTPS:** Use Yes or No. Verify the API endpoint's HTTPS support, not merely the provider's homepage.
- **CORS:** Use Yes, No, or Unknown. CORS refers to actual cross-origin access to API responses, not whether the provider's website loads in a browser. Provide relevant documentation or endpoint-level evidence for definitive claims; use Unknown when unverified.

Keep exactly one space on either side of each cell's content. The example above illustrates formatting only; it is not a resource to add.

## MCP entry format

Use the existing **MCP tools for AI workflows** table, not an ordinary API category.

```markdown
| [Service name](https://example.com/mcp) | Concise description of the available tools | `OAuth` | `HTTP` | [Setup](https://example.com/mcp/setup) |
```

Link to the official MCP documentation or source repository. Describe documented tool capabilities, identify authentication accurately, specify supported transports such as `stdio` or `HTTP`, and provide an official client setup or installation link where available. Use the existing dash convention if no installation link exists. Do not classify a REST API, SDK, or generic AI assistant as an MCP server without evidence of an actual MCP implementation.

## Evidence and editorial standards

Use official documentation, repository sources, or directly verifiable provider information. Confirm the intended service exists and the linked documentation is accessible. Verify claims about supported functionality, required authentication, and availability. Do not invent pricing, free-tier limits, access permissions, licensing, performance claims, or test results. Distinguish paid access, a limited trial, and genuinely free access where relevant.

Use original, factual descriptions rather than promotional content. Disclose a commercial affiliation or ownership of a submitted resource in the pull request. If automated tools assisted with a contribution, disclose their role accurately where relevant; the submitting contributor remains responsible for the changes and supporting evidence.

Never include passwords, private API keys, access tokens, private endpoint details, or personal data. Do not perform intrusive or unauthorized tests to demonstrate a service.

## Validate before opening a pull request

From the repository root, use the existing maintenance checks described in [scripts/README.md](scripts/README.md):

```bash
python -m pip install -r scripts/requirements.txt
python scripts/validate/format.py README.md
python scripts/validate/links.py README.md -odlc
```

The duplicate-link check does not validate every remote endpoint. Check the submitted link and relevant provider documentation directly. For a full link check, run `python scripts/validate/links.py README.md`. Report the checks actually performed and disclose any failures or unverified details. Do not weaken or bypass repository checks to obtain a passing result.

## Pull request requirements

Open a pull request against the default branch with a clear title and a short explanation of the change. Identify the resource, its category, official documentation, access requirements, and relevant verification evidence. Explain any removals or corrections separately.

Keep the diff narrowly scoped and review it before submission. Unrelated formatting changes, duplicate listings, unverified claims, promotional submissions, and unauthorized additions to the repository structure may be returned for revision or declined. Maintainers may request corrections before merging and may reject entries that do not meet these standards. Passing automated checks does not guarantee acceptance.

For a broken link, outdated entry, or proposed change requiring discussion, open an issue with the relevant README entry and credible supporting evidence.

## License

By contributing, you agree that your contribution is distributed under the repository's [MIT license](LICENSE). Only submit material you have the right to contribute. Inclusion in Awesome APIs is not an endorsement of any provider or a guarantee of availability, safety, or suitability.
