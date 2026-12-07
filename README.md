# dizauth docs

A relationship-based authorization service in Rust, with PostgreSQL as the only stateful dependency, REST and gRPC front doors, and a React console.

Start with the [design challenges](risks/design-challenges.md), then the [architecture overview](architecture/overview.md).

| Folder | What goes there | Documents |
| --- | --- | --- |
| `business/` | Market, positioning, pricing | [market-landscape](business/market-landscape.md), [positioning](business/positioning.md) |
| `risks/` | Open challenges and risk tracking | [design-challenges](risks/design-challenges.md) |
| `product/` | Console and product specs | [console](product/console.md) |
| `architecture/` | Planes, request path, storage, stack, availability | [availability](architecture/availability.md), [overview](architecture/overview.md), [request-path-and-consistency](architecture/request-path-and-consistency.md), [stack](architecture/stack.md), [storage](architecture/storage.md) |
| `api/` | gRPC and REST interfaces | [interfaces](api/interfaces.md) |
| `security/` | Controls and threat model | [controls](security/controls.md), [threat-model](security/threat-model.md) |
| `engineering/` | Repositories and conventions | [repositories](engineering/repositories.md) |
| `roadmap/` | Build order | [build-order](roadmap/build-order.md) |
| `decisions/` | Decisions and ADRs | [open-decisions](decisions/open-decisions.md) |
| `operations/` | Runbooks (empty) | [README](operations/README.md) |
| `compliance/` | SOC 2 and audit (empty) | [README](compliance/README.md) |
| `research/` | Benchmarks and interviews (empty) | [README](research/README.md) |
| `legal/` | Licensing and terms (empty) | [README](legal/README.md) |

The original design page is kept at [archive/authz-platform-design.html](archive/authz-platform-design.html).
