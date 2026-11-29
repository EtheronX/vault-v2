# Morpho Midnight Adapter — Security Threat Model

## Target and scope

- Protocol: Morpho Vault V2 — Midnight Adapter
- Competition commit: `bbeda7b27ae80abcf070e0158cb8a31e87bb2286`
- Primary scope: `src/adapters/midnight/`
- Pinned Midnight dependency: `4e2570e51171d09228645b2d5bdf84ef24b1720b`

## Protected assets

- Vault depositor assets and economic entitlements
- Midnight market credit positions
- Accuracy of vault and adapter accounting
- Authorization of trades and configuration changes
- Depositor in-kind redemption availability

## Trust boundaries

- Vault V2 ↔ Midnight Adapter
- Midnight Adapter ↔ Midnight protocol
- Midnight trading callbacks ↔ adapter state updates
- Curator, allocator and sentinel roles
- Ratifier approvals and trading offers
- Enter gates and temporary redemption permissions

## Security properties

1. Stored net credit and reported asset values must follow the documented accounting rules.
2. Cross-contract operations must preserve correct authorization and settlement.
3. Callback ordering must not produce economically inconsistent accounting.
4. Caps and duration constraints must be respected in the circumstances where they apply.
5. Interest, fees, losses and sale shortfalls must be accounted for correctly.
6. In-kind redemption must remain available under its documented supported configurations.
7. Temporary gate permissions must not persist beyond their intended operation.
8. Timelocked configuration changes must respect their specified execution conditions.

## Security review priorities

Examine financial accounting, cross-protocol integration, invariant violations, business logic, mathematical discrepancies, lifecycle behavior, economic entitlements, access control, and composability.

Use the actual pinned implementations and consider existing security checks and documented limitations.

Treat unexpected behavior as a hypothesis until supported by sufficient evidence. Distinguish genuine vulnerabilities from intended behavior, authorized administrative actions and accepted risks.

## Scope restrictions

Only report vulnerabilities affecting the authorized competition scope. Dependencies may be analyzed to establish the behavior of in-scope contracts. Do not treat unrelated dependency defects as independently eligible findings.
