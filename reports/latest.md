# Latest run

Run at 2026-12-23T17:43:17+00:00 UTC.

12 patches drafted, 21 findings left for review, 0 findings deliberately not patched.

## Targets

| Target | Type | Revision | Gates |
| --- | --- | --- | --- |
| stripe-docs | pages |  | page_fetch:ok |
| mcp-spec | contribution | fb2bcf7 | checkout:ok, links:ok, prose:skipped, jsonschema:ok, dedupe:ok |
| mcp-python-sdk | contribution | 528341b | checkout:ok, links:ok, prose:skipped, generation:skipped |
| mcp-typescript-sdk | contribution | 67bff62 | checkout:ok, links:ok, prose:skipped |
| stripe | benchmark |  | fetch:ok, artie:error |

## Drafted patches

In `reports/proposals/2026-12-23/`. Nothing has been opened.

| ID | Target | File | Verified by |
| --- | --- | --- | --- |
| 359d824eed | mcp-spec | README.md | Requested https://modelcontextprotocol.io, followed redirects to https://modelco |
| 9400e69adf | mcp-spec | docs/community/interest-groups/agents.mdx | Requested https://github.com/modelcontextprotocol/agents-wg, followed redirects  |
| 7238c4ca57 | mcp-python-sdk | README.md | Requested https://modelcontextprotocol.io, followed redirects to https://modelco |
| f5955136df | mcp-python-sdk | README.md | Requested https://modelcontextprotocol.io/specification/latest, followed redirec |
| d99cbd1a33 | mcp-python-sdk | docs/advanced/low-level-server.md | Requested https://modelcontextprotocol.io/specification/latest/basic#json-schema |
| 5081d9f289 | mcp-python-sdk | docs/advanced/skills.md | Requested https://agentskills.io/, followed redirects to https://agentskills.io/ |
| d676ebedb3 | mcp-python-sdk | docs/get-started/installation.md | Requested https://anyio.readthedocs.io/, followed redirects to https://anyio.rea |
| 41c25f8393 | mcp-python-sdk | docs/get-started/installation.md | Requested https://opentelemetry-python.readthedocs.io/, followed redirects to ht |
| b168171a30 | mcp-python-sdk | docs/get-started/installation.md | Requested https://typing-extensions.readthedocs.io/, followed redirects to https |
| 2d67178b6a | mcp-typescript-sdk | README.md | Requested https://modelcontextprotocol.io/specification/latest, followed redirec |
| a5b8a997e4 | mcp-typescript-sdk | README.md | Requested https://modelcontextprotocol.io/docs, followed redirects to https://mo |
| 2fa5d50fba | mcp-typescript-sdk | docs/advanced/opentelemetry.md | Requested https://modelcontextprotocol.io/community/seps/414-request-meta, follo |

## Findings needing a human

Real findings where the correct fix is not derivable from the document.

| Target | Kind | Location | Finding |
| --- | --- | --- | --- |
| stripe-docs | page_too_thin | https://docs.stripe.com/api/cash_balance: | page carries 100 words, below the 250 word floor for supporting an integration task |
| stripe-docs | page_has_no_examples | https://docs.stripe.com/api/cash_balance: | page contains no code block, so a model working from it writes the call signature from tra |
| stripe-docs | page_is_an_index | https://docs.stripe.com/api/cash_balance: | page reads as an index rather than a document: 2 links, no code, 100 words. The content an |
| stripe-docs | page_omits_auth | https://docs.stripe.com/api/cash_balance: | page never mentions authentication, so generated code has to guess the scheme |
| stripe-docs | page_omits_parameters | https://docs.stripe.com/api/cash_balance: | page names endpoints but documents no parameters, so generated calls are assembled from as |
| stripe-docs | page_too_thin | https://docs.stripe.com/api/charges: | page carries 193 words, below the 250 word floor for supporting an integration task |
| stripe-docs | page_has_no_examples | https://docs.stripe.com/api/charges: | page contains no code block, so a model working from it writes the call signature from tra |
| stripe-docs | page_is_an_index | https://docs.stripe.com/api/charges: | page reads as an index rather than a document: 8 links, no code, 193 words. The content an |
| stripe-docs | page_omits_auth | https://docs.stripe.com/api/charges: | page never mentions authentication, so generated code has to guess the scheme |
| stripe-docs | page_omits_parameters | https://docs.stripe.com/api/charges: | page names endpoints but documents no parameters, so generated calls are assembled from as |
| stripe-docs | page_too_thin | https://docs.stripe.com/api/customers: | page carries 102 words, below the 250 word floor for supporting an integration task |
| stripe-docs | page_has_no_examples | https://docs.stripe.com/api/customers: | page contains no code block, so a model working from it writes the call signature from tra |
| stripe-docs | page_is_an_index | https://docs.stripe.com/api/customers: | page reads as an index rather than a document: 8 links, no code, 102 words. The content an |
| stripe-docs | page_omits_auth | https://docs.stripe.com/api/customers: | page never mentions authentication, so generated code has to guess the scheme |
| stripe-docs | page_omits_parameters | https://docs.stripe.com/api/customers: | page names endpoints but documents no parameters, so generated calls are assembled from as |
| mcp-spec | redirected_link | docs/community/communication.mdx:12 | https://discord.gg/modelcontextprotocol redirects to https://discord.com/invite/modelconte |
| mcp-spec | redirected_link | docs/community/interest-groups/auth.mdx:18 | 3 occurrences of the same pattern in docs/community/interest-groups/auth.mdx: https://www. |
| mcp-spec | redirected_link | docs/community/governance.mdx:10 | https://www.lfprojects.org/policies/ redirects to https://lfprojects.org/policies/ (redire |
| mcp-spec | redirected_link | docs/community/interest-groups/enterprise-managed-authorization.mdx:68 | https://discord.gg/xw55W9Sw5s redirects to https://discord.com/invite/xw55W9Sw5s (redirect |
| mcp-python-sdk | redirected_link | docs/get-started/installation.md:30 | https://docs.pydantic.dev/ redirects to https://pydantic.dev/docs/ (redirect crosses hosts |
| mcp-typescript-sdk | dead_link | docs/advanced/opentelemetry.md:7 | https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/mcp.md  |

---

`error` on a gate means this pipeline failed, not that the documentation did. Those are never reported as findings.
