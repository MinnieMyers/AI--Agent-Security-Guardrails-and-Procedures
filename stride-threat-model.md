# SKILL.md — stride threat model

**Description**: Creates a STRIDE threat model of the current project with ASCII diagrams and outputs a `threat.md` file. Used when analyzing system security, designing architectures, or identifying threats in applications.

## Step by Step Procedure

1. **System overview**. Briefly describe the system, components, actors, and trust boundaries.
2. **Architecture diagram**. Use ASCII art to show components, data flows, and trust boundaries.
3. **Apply STRIDE**. Identify threats for each component and data flow across the six categories: Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, and Elevation of Privilege.
4. **Threat mapping diagram**. Overlay threats on the architecture diagram using ASCII labels (S, T, R, I, D, E).
5. **Generate threat.md**. Include System Overview, Architecture Diagram, Threat Mapping, a Threat Table (ID, STRIDE category, Component, Threat, Impact, Likelihood, Mitigation), Key Risks (top 3 to 5), and Recommended Controls.

## STRIDE Category Reference

| Letter | Category | Focus |
|---|---|---|
| S | Spoofing | Impersonating a user, component, or system identity |
| T | Tampering | Unauthorized modification of data or code |
| R | Repudiation | Denying having performed an action, lack of audit trail |
| I | Information Disclosure | Exposing information to unauthorized parties |
| D | Denial of Service | Degrading or denying service availability |
| E | Elevation of Privilege | Gaining higher access than intended |

**Guidance**: keep the threat model concise, practical, and focused on real world attack scenarios relevant to the project's actual architecture.
