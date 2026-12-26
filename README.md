# PartnerBeacon

**B2B partner discovery and qualification for better-informed commercial relationships.**

PartnerBeacon is a proposed B2B partner discovery and qualification workspace. Its stated purpose is to help organizations identify and compare potential **buyers, suppliers, and collaborators** using four broad considerations:

- **Product fit** — how closely an offering aligns with the other party's products or needs.
- **Purchasing or sales needs** — whether there is a relevant commercial need or opportunity.
- **Operational capacity** — whether the parties appear able to support the potential relationship.
- **Cooperation criteria** — whether the parties' stated requirements and conditions are compatible.

The intended outcome is a more structured way to discover relevant organizations and prioritize which potential relationships deserve further review. A ranking is a decision-support signal, not proof that a partnership will succeed.

## The problem

Finding a suitable B2B partner is more than collecting company names. A potential buyer, supplier, or collaborator may look relevant at first glance while differing materially in product fit, commercial needs, ability to deliver, or expectations for cooperation.

PartnerBeacon's product concept brings those considerations into one discovery and qualification view so that a user can compare candidates against explicit criteria rather than relying only on an unstructured list of contacts.

## Product concept

At a high level, the concept has three parts:

1. **Discover** potential buyers, suppliers, and collaborators relevant to a stated business offering or need.
2. **Qualify** candidates against product fit, purchasing or sales needs, operational capacity, and cooperation criteria.
3. **Prioritize** candidates for human review using a criteria-based ranking.

These are product-intent descriptions, not claims that corresponding application workflows or automated capabilities are already implemented in this repository.

## Intended scope

PartnerBeacon is focused on B2B partner discovery and qualification. It is not described here as a general CRM, a full procurement or sales execution suite, a contract-management system, or an automated partnership-negotiation service.

The product concept does not establish a particular industry, geography, company-size segment, data provider, integration, ranking formula, or scoring weight. Those choices require product discovery and explicit evidence.

## Current repository status

This repository currently contains a reusable engineering and repository-automation foundation. The available repository contents do not establish a working PartnerBeacon application, production data integrations, a validated matching or scoring model, customer deployments, or measured business outcomes.

Accordingly, this README documents the product direction and its boundaries. It does not represent proposed capabilities as delivered software.

## Documentation

- [Product overview](docs/product-overview.md) — problem, concept, and intended outcome.
- [Capability scope](docs/capability-scope.md) — established concept, hypotheses, and explicit non-claims.
- [Evidence and data boundaries](docs/evidence-and-data-boundaries.md) — responsible treatment of partner information and ranking evidence.
- [Candidate user journeys](docs/user-journeys.md) — workflows to validate during discovery, not implemented flows.
- [Product discovery questions](docs/product-discovery-questions.md) — decisions needed before detailed requirements or implementation.
- [Project positioning](docs/project-positioning.md) — concise positioning and repository metadata.
- [Documentation index](docs/product-documentation-index.md) — guide to the product documents.

## Product principles

- Make the criteria behind candidate prioritization understandable.
- Distinguish observed facts, organization-provided information, assumptions, and missing evidence.
- Treat ranking as assistance for human evaluation, not an autonomous decision about whether to enter a business relationship.
- Avoid implying that a candidate is capable, trustworthy, compliant, or commercially suitable without evidence for that specific claim.
- Keep the product focused on the discovery and qualification problem.

## Contributing

Product requirements should be grounded in validated user needs and documented evidence. Before implementing a matching rule, ranking factor, integration, or workflow, record its intended user, input evidence, limitations, and acceptance criteria. Do not introduce invented partner data or present illustrative examples as real organizations.

The repository's existing engineering checks can be run with:

```bash
make test
```

This validates the repository's current test suite; it is not evidence that a PartnerBeacon application workflow exists.
