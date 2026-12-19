# Documentation and article standard

Every substantial topic should be documented using this sequence.

1. **Problem statement** — the business or operational need.
2. **Prerequisites and scope** — assumptions, region, address family, and what is out of scope.
3. **Fundamentals** — define terms before using them.
4. **Architecture** — show trust boundaries, subnets, services, routes, and dependencies.
5. **Traffic flow** — describe request and response paths in order.
6. **Component responsibilities** — explain why each component exists.
7. **Implementation** — Console walkthrough, CLI, and Terraform where appropriate.
8. **Verification** — expected state and commands that prove the design works.
9. **Troubleshooting** — symptoms, likely causes, and diagnostic steps.
10. **Security** — least privilege, exposure, secrets, logging, and threat boundaries.
11. **Production considerations** — availability, scale, operations, monitoring, recovery, and cost.
12. **Alternatives and decision record** — compare options and explain when to use them.
13. **Knowledge check** — scenario-based questions with explanations.
14. **References** — prefer official vendor documentation and clearly distinguish facts from lab observations.

## Diagram standard

- Label VPCs, CIDRs, subnets, Availability Zones, and route targets.
- Use solid arrows for request paths and a separate indication for return traffic where useful.
- Show security boundaries and whether a connection is inbound, outbound, or initiated by a workload.
- Do not imply that a security group makes a subnet public or private.
- Avoid putting real account IDs, public IPs, private keys, or personal data in diagrams.
- Keep editable source (`.drawio`, `.mmd`, `.puml`) beside exported images.

## Quality checklist

- [ ] A beginner can explain the problem after reading the introduction.
- [ ] Every acronym is expanded on first use.
- [ ] Diagrams match the written traffic flow.
- [ ] The return path is explained.
- [ ] Commands are safe, scoped, and copyable.
- [ ] Production limitations are explicit.
- [ ] Costs and cleanup are mentioned.
- [ ] References support the technical claims.
- [ ] No credentials or sensitive identifiers are committed.
