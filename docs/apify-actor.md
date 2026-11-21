# Agnostos Research Discovery on Apify

The [public Agnostos Research Discovery Actor](https://apify.com/avinashistoocool/agnostos-research-discovery)
is a separate cloud-based discovery tool, not the local Agnostos sender. It searches
OpenAlex for researchers by topic and country, with recent publications and seniority
data. An optional public-page lookup returns **email suggestions**, not proof of
ownership or deliverability. An optional Groq-powered step creates **unsent**
subject/body drafts in the run dataset. The Actor never connects to SMTP or IMAP,
uploads a CV, checks replies, or sends email. A researcher result is not proof
that the person is a professor; verify identity and affiliation yourself.

Provide `topics` (separated by semicolons or newlines) and optionally `countries`,
`maxResults` (1-50), `maxPagesPerTopic` (1-10), `minHIndex`, and an
`openalexApiKey`. `verifyEmails` is off by default. To opt in to drafts, set
`draftEmails` and supply your own Groq API key and truthful applicant details,
including degree, institution, interests, target period, and confirmed facts.
Review every suggestion and draft before using it elsewhere. The Actor does not
feed the local workbook or initiate a local scheduled send.

The Actor uses pay-per-event pricing for saved researcher results, with a higher
event price for results containing opted-in drafts; Groq usage may have separate
costs. Check the [current Store listing](https://apify.com/avinashistoocool/agnostos-research-discovery)
for prices before running it. Run inputs and dataset items can contain personal
information: keep runs private, put keys only in secret fields, and do not
publish datasets of drafts without consent.

For actual outbound mail, use the [local CLI workflow](https://github.com/Avinashistoocool/Agnostos-v2#quick-start):
discover or supply leads, verify addresses, draft and review a workbook, then
explicitly run or schedule `send --live` against your configured SMTP account.
Follow-up replies require separate approval and `replies --send --live`;
the Actor performs none of these steps.
