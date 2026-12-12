# OpenPremise Assure

Check a requirement against the files you choose. Start with `list_profiles` to see the checks and input limits available to you. This step sends no project files.

## Try it

- Ask “Which checks can I use for my stack?” to see your options.
- Ask “Which files would you need to check that my routes require sign-in?” to preview a code check.
- Ask “What do you need to check the TLS configuration for post-quantum cryptography?” to preview a cryptography check.

**Before you send files**, review the relative paths, contents and requirement. The plugin sends them to OpenPremise Assure over Streamable HTTP at `https://mcp.openpremise.com/mcp`. Select only the evidence needed for this check. Keep credentials, private keys, `.env` files and unrelated records out of the request.

**Save the result when it arrives.** How long Assure keeps records depends on the plan and the type of check. Review [what the service keeps](https://symbolia.ai/legal/data.md) before submitting. Your editor or chat client can keep its own history.

## Read the answer

| Tool | What to expect |
|---|---|
| `list_profiles` | Current profiles, post-quantum cryptography (PQC) packs and input limits. |
| `check_code` | A result for the selected profile or a check ID while the job runs. Keep that ID private. A pending job has no verdict yet. |
| `check_pqc` | A direct answer about the supplied declarations. Save the response. The same applies to a PQC profile passed to `check_code`. |

Read each requirement with its evidence. **Holds** applies within the stated scope and assumptions. **Disproven** points to a counterexample. **Not established** tells you what remains open. A configuration file alone cannot establish which settings a deployed system uses.

Check submissions can count against limits or credit. If a check is still running, an API key for the same account can retrieve it with `GET /v1/checks/{id}`. The keyless remote plugin has no follow-up lookup by ID. Repeating a submission can create another job.

If the response includes a signed proof link, keep it private. Anyone with the link can read the tree until it expires.

For a check that stays on your machine, use the [open-source kernel](https://github.com/OpenPremise/openpremise). If a rule is missing, [add an OpenPremise module](https://github.com/OpenPremise/openpremise/blob/v0.2.3/.github/skills/build-a-pack/SKILL.md). A local module needs separate review and release for hosted use.

[Setup and inputs](https://openpremise.com/docs) · [Data handling](https://symbolia.ai/legal/data.md) · [Privacy](https://symbolia.ai/legal/privacy)
