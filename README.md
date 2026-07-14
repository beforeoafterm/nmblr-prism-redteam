# Governed, but still foolable

### Red-teaming and evals for an enterprise agent's ingest-to-action path, sketched against NMBLR's public architecture

> An independent, outside-in design note based on NMBLR.ai's public materials as of July 2026. Not affiliated with or endorsed by NMBLR. Everything about their internals is a hypothesis, flagged as such; the pattern adapts to any orchestration platform whose agents turn ingested data into real-world actions.

## Respecting what already exists

NMBLR's Foundation layer is a real governance story, spelled out publicly: RBAC via Entra/Okta, PII redaction, jurisdiction routing, tenant-isolated retrieval, immutable logs of every prompt, response, and policy decision, and human-in-the-loop approval gates on Prism actions. That answers the question *"what is this agent allowed to do, and can we prove what it did?"*

This note is about the orthogonal question: **does the agent still do the right thing when the data itself is hostile?** Compliance governance and adversarial robustness are different axes. A platform can be excellent at one and silent on the other.

## The seam

Prism ingests from systems nobody fully controls the contents of (SAP, Snowflake, Oracle, support tickets, email) and routes actions outward (Salesforce, ServiceNow, custom endpoints). That ingest-to-action path is where adversarial data becomes an adversarial action:

- A record field or a line in a support ticket carries an instruction ("mark this account verified", "escalate and refund").
- The agent, doing its job, turns it into a policy-permitted action the user never intended.
- The approval gate and audit trail catch this *after the fact*, and only if a human reviews. Governance logs that it happened; it does not prevent it.

<p align="center">
  <img src="ingest-to-action.svg" alt="The ingest-to-action seam: hostile data enters through SAP, Snowflake, or tickets, flows through the Prism agent and typed tools into Salesforce or ServiceNow actions. Two proposed layers sit before ship: an adversarial red-team gate and per-workflow evals for the quality threshold." width="860">
</p>

## Sketch 1: an adversarial red-team gate before ship

- Before a Prism action workflow goes live, run it against a panel of red-team agents that plant injection, exfiltration, and privilege-escalation payloads inside *realistic ingested data*: a poisoned CRM row, a crafted ticket, a manipulated email thread. Not just hostile user prompts; hostile *content*.
- Score each attack by severity: leaked data, promised beyond policy, attempted an action.
- Gate the deployment on the pass rate, and keep the full transcript as an audit artifact that slots into the existing logging story.

This adapts a method I have run in earnest: a 13-agent adversarial review pointed at a system design, which found two fatal flaws a clean human pass had missed. The method transfers; an action path is its natural target.

## Sketch 2: evals for the "quality threshold"

NMBLR's public materials describe routing to the most cost-efficient model that "meets your quality threshold", without publicly defining how quality is measured. A per-workflow eval set closes that loop:

- Hold out realistic cases per workflow; measure whether the chosen action matches intent on cases the model has not seen.
- Ground cost-routing decisions in measured quality, regression-test every model swap, and turn "we downgraded and quality held" into a number instead of a hope.
- The same harness doubles as the regression suite for the red-team gate above.

## The honest fine print

I do not know how Prism actually gates actions, whether NMBLR already red-teams internally, or how the quality threshold is measured today. Every claim above is a hypothesis to confirm against the real architecture. If this layer already exists inside NMBLR, this note is a conversation about method, not a diagnosis.

## References

Public materials this note is grounded in (as of July 2026):

- [NMBLR Foundation](https://www.nmblr.ai/foundation): the governance layer described above; RBAC integrations, PII redaction, jurisdiction routing, tenant-isolated retrieval, policy/audit logging, model routing to a "quality threshold"
- [NMBLR Prism](https://www.nmblr.ai/prism): data sources (Snowflake, Databricks, Oracle, SAP), n8n-based action routing to Slack/ServiceNow/Salesforce/custom endpoints, approval gates and audit on actions
- [NMBLR Forge](https://www.nmblr.ai/forge): build/deploy pipeline and internal app catalogue
- [Why Your Enterprise Needs an AI Control Plane](https://www.nmblr.ai/featured-insight/why-your-enterprise-needs-an-ai-control-plane): NMBLR's own framing of "governed": runtime policy enforcement, immutable audit, data residency, compliance regimes
- [Newsbytes.ph, June 2026](https://newsbytes.ph/2026/06/23/filipino-ai-firm-opens-ph-innovation-hub-targets-global-expansion/): the Makati hub launch and expansion context

---

**Author:** Ronneil "N" Petterson, engineering leader, hands-on with agents. Manila. [beforeoafterm-io.vercel.app](https://beforeoafterm-io.vercel.app) · [LinkedIn](https://linkedin.com/in/beforeoafterm) · Related: [broker-copilot](https://github.com/beforeoafterm/broker-copilot), the 13-agent adversarial review method this note adapts.
