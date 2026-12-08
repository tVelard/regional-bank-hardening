# Regional bank hardening: risk analysis & OpenStack mock-ups

Security assessment of a fictional regional bank (35 branches, 230 employees): risk analysis, then OpenStack mock-ups of the current and the hardened architecture, presented to a panel of auditors.

Télécom Paris, Project 04, Group 1.

## Approach

```mermaid
flowchart LR
    C["Specifications<br/>Banque Locale du Centre"] --> A["Risk analysis<br/>assets, threats, ANSSI rules"]
    A --> V1["OpenStack mock-up v1<br/>current architecture"]
    A --> V2["OpenStack mock-up v2<br/>hardened architecture"]
    V1 --> P["Presentation<br/>to auditors"]
    V2 --> P
```

1. **Risk analysis**: critical assets, threats and vulnerabilities, likelihood and impact, residual risk map, corrective measures based on the relevant ANSSI hygiene rules.
2. **Mock-up v1**: the current architecture, deployed on OpenStack.
3. **Mock-up v2**: the corrected architecture with the countermeasures (network segmentation, VPN with MFA, SIEM, EDR, IDS/IPS…).
4. **Presentation** to the auditors: method, technical choices, demo of both mock-ups, security benefits.

## Repository layout

| Path | Content |
|---|---|
| `risk-analysis/risk-analysis-bank.xlsx` | Risk analysis (assets, threats, likelihood, impact) |
| `architecture/v1-current-network-35-branches.svg` | Current network architecture (mock-up v1) |

> Work in progress: mock-up v2 and the final deliverables will be added as the project moves forward.

## Current architecture (mock-up v1)

![Current network architecture – 35 branches](architecture/v1-current-network-35-branches.svg)

```mermaid
flowchart LR
    subgraph AG["35 branches (identical layout)"]
        P1["Advisor / customer workstations<br/>legacy antivirus, no EDR"]
        S1["Local server<br/>incomplete logs"]
    end
    AG -->|"35 SSL VPN tunnels<br/>outdated, no MFA"| VPN
    subgraph HQ["Headquarters — central IS (no SIEM)"]
        VPN["VPN concentrator"] --> APP["Application servers<br/>SEPA, transactions"]
        VPN --> DB[("Databases<br/>financial history")]
        VPN --> INT["CRM, document management, scoring"]
    end
```

Traffic between branches only goes through headquarters, but without segmentation: one compromised branch workstation reaches the central IS.

## Main vulnerabilities

- Outdated SSL VPN without MFA → credential theft / credential stuffing
- No centralized **SIEM** → weak detection and correlation
- No **EDR** on workstations → silent persistence possible
- **Incomplete** local logs → hard post-incident investigation
- No network segmentation between branches and HQ → lateral ransomware spread
