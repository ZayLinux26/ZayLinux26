<a id="top"></a>

<div align="center">

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:0A2540,100:0078D4&height=210&section=header&text=Isaiah%20%22Zay%22%20Herard&fontSize=46&fontColor=ffffff&animation=fadeIn&desc=Identity%20and%20Privileged%20Access%20Engineering&descAlignY=66&descSize=18)

[![Typing](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=0078D4&center=true&vCenter=true&width=760&lines=I+build+identity+systems+in+live+tenants.;Then+I+break+them+on+purpose.;Azure+IDM+%2B+CyberArk+PAM+%2B+SailPoint+IIQ+%2B+Entra+ID;KPMG+IDM+(Azure)+Automation+Developer+%7C+SC-300+%7C+SC-500+%7C+PMP)](https://github.com/ZayLinux26/meridian-jml-engine)

[![LinkedIn](./assets/badges/linkedin.svg)](https://www.linkedin.com/in/isaiah-herard)
[![Email](./assets/badges/email.svg)](mailto:isaiahherard26@gmail.com)
[![Portfolio](./assets/badges/portfolio.svg)](https://github.com/ZayLinux26/iam-analyst-portfolio)
![Profile views](https://komarev.com/ghpvc/?username=ZayLinux26&style=for-the-badge&color=0078D4&label=Profile+views)

</div>

---

## About me

I'm an **PAM Forensic Analyst at Fiserv** based in Chicago, building enterprise identity automation, privileged access architectures, and verifiable governance controls.

I came to identity through audit and PAM forensics. At Giesecke+Devrient I tested logical access controls for PCI-DSS and ISO 27001, at LOG(N) Pacific I delivered IAM and PAM engagements, and at Fiserv I ran privileged account forensic classification at enterprise scale. So I build the way an auditor would check: every control comes with code, tests, and evidence that proves it works, and every failure gets written down. At KPMG I build automated Identity and Access Management (IAM) solutions to streamline provisioning, governance, and enterprise security within a Microsoft Azure (Entra ID) environment.

Everything on this profile runs in live labs — real **Microsoft Entra ID** tenants, **Active Directory** domain controllers, **Okta**, **CyberArk PAM Self-Hosted 15.0.1**, and **SailPoint IdentityIQ 8.2p1** on RHEL 9.

<div align="center">

[![Projects shipped](./assets/badges/projects-shipped.svg)](https://github.com/ZayLinux26/iam-analyst-portfolio)
[![Identity providers](./assets/badges/identity-providers.svg)](https://github.com/ZayLinux26/meridian-okta-entra-identity-fabric)
[![Leaver cutoff](./assets/badges/leaver-cutoff.svg)](https://github.com/ZayLinux26/meridian-okta-entra-identity-fabric)
[![Users provisioned](./assets/badges/users-provisioned.svg)](https://github.com/ZayLinux26/sailpoint-iiq-hr-jml-active-directory)

</div>

---

## Start here: The Meridian IAM & PAM Program

An end-to-end enterprise identity lab spanning **Azure / Entra ID**, **CyberArk PAM Self-Hosted**, **SailPoint IdentityIQ**, and **AI Agent Identity Governance**.

### Azure IDM, Entra & Hybrid Lifecycle
| Project | What it proves |
|---|---|
| [**meridian-jml-engine**](https://github.com/ZayLinux26/meridian-jml-engine) | PowerShell 7 + Microsoft Graph JML engine for hybrid AD and Entra ID — idempotent, rollback-safe, leaver-first containment, with CI |
| [**meridian-okta-entra-identity-fabric**](https://github.com/ZayLinux26/meridian-okta-entra-identity-fabric) | Okta federated into Entra over SAML 2.0, JIT admin via PIM, timed outage drill, and 13 documented break/fixes |
| [**aks-pim-jit-access**](https://github.com/ZayLinux26/aks-pim-jit-access) | Zero standing cluster-admin on AKS — one-hour Entra PIM elevation with MFA, approval, and hard expiry |
| [**iam-azure-key-vault-secrets-governance**](https://github.com/ZayLinux26/iam-azure-key-vault-secrets-governance) | Azure RBAC data-plane least privilege for Key Vault with PIM JIT crypto access and native key rotation |

### CyberArk PAM Self-Hosted
| Project | What it proves |
|---|---|
| [**cyberark-self-hosted-pam-install**](https://github.com/ZayLinux26/cyberark-self-hosted-pam-install) | CyberArk PAM 15.0.1 built from scratch (Vault, PVWA, CPM, PSM, replicating DR Vault, enterprise CA cert) on nested Hyper-V in Azure with 9 documented fixes |
| [**cyberark-safes-rbac-rest-onboarding**](https://github.com/ZayLinux26/cyberark-safes-rbac-rest-onboarding) | Tiered Safes, LDAP RBAC, CSV-to-REST bulk onboarding, CPM reconcile break/fix, Jira alerts on CPM failure, and Entra SAML SSO + MFA |

### SailPoint IdentityIQ & Non-Human / AI Agent Identity
| Project | What it proves |
|---|---|
| [**sailpoint-iiq-hr-jml-active-directory**](https://github.com/ZayLinux26/sailpoint-iiq-hr-jml-active-directory) | SailPoint IIQ 8.2p1 on RHEL 9 driving 5,039 authoritative HR identities into 4,922 AD accounts, with 14 real failures and fixes |
| [**agent-identity-control-plane**](https://github.com/ZayLinux26/agent-identity-control-plane) | Identity, delegated OAuth 2.1 token exchange, MCP resource server, and policy-as-code governance for AI agents as first-class non-human identities |
| [**meridian-okta-ad-lifecycle**](https://github.com/ZayLinux26/meridian-okta-ad-lifecycle) | Closed an Okta AD import leaver gap — cuts off terminated identities in 1.3 seconds |

[![See all projects](./assets/badges/see-all-projects.svg)](https://github.com/ZayLinux26/iam-analyst-portfolio)

---

## Field notes

Things I found by building, that the vendor docs don't put up front.

| What I found | Where |
|---|---|
| Okta's scheduled AD import never sees a leaver who was moved out of its OU scope. The console only catches up when someone looks the user up. | [okta-ad-lifecycle](https://github.com/ZayLinux26/meridian-okta-ad-lifecycle#finding-1-the-leaver-gap) |
| With delegated auth on, Okta can let a user sign in for up to five days while every AD agent is down. AD isn't asked at all. | [okta-ad-lifecycle](https://github.com/ZayLinux26/meridian-okta-ad-lifecycle#finding-2-the-agent-outage-and-the-credential-cache) |
| Over SAML 2.0, Entra ignores an MFA claim sent as an attribute. It only reads `AuthnContextClassRef`, and Okta's UI can't set Microsoft's value there. | [okta-entra-identity-fabric](https://github.com/ZayLinux26/meridian-okta-entra-identity-fabric#7-what-broke-and-how-i-fixed-it) |
| Okta's Microsoft 365 connector writes as a directory sync engine, so flipping a user to cloud-managed in Entra blocks Okta from updating them. | [okta-entra-identity-fabric](https://github.com/ZayLinux26/meridian-okta-entra-identity-fabric#7-what-broke-and-how-i-fixed-it) |
| Disabling a user doesn't remove their PIM eligibility. The entitlement just sits there until someone reviews it. | [okta-entra-identity-fabric](https://github.com/ZayLinux26/meridian-okta-entra-identity-fabric#8-findings) |
| A Global Administrator can still show "Unauthorized" on an Azure subscription. Entra roles and Azure RBAC are separate planes. | [Azure custom RBAC](https://github.com/ZayLinux26/iam-analyst-portfolio#shipped-work) |

---

## Skills

**Proven in my public repos**

![Microsoft Entra ID](./assets/badges/microsoft-entra-id.svg)
![Entra PIM](./assets/badges/entra-pim.svg)
![Conditional Access](./assets/badges/conditional-access.svg)
![CyberArk](./assets/badges/cyberark.svg)
![Okta](./assets/badges/okta.svg)
![Active Directory](./assets/badges/active-directory.svg)
![Keycloak](./assets/badges/keycloak.svg)
![SAML and OIDC](./assets/badges/saml-and-oidc.svg)
![Azure RBAC](./assets/badges/azure-rbac.svg)
![Key Vault](./assets/badges/key-vault.svg)
![AKS](./assets/badges/aks.svg)
![KQL](./assets/badges/kql.svg)
![PowerShell](./assets/badges/powershell.svg)
![Python](./assets/badges/python.svg)
![RHEL](./assets/badges/rhel.svg)
![Cloudflare Workers](./assets/badges/cloudflare-workers.svg)

*Also built in live labs:* SailPoint IdentityIQ 8.2p1 (BeanShell, HR JML, AD provisioning) · OAuth 2.1 / MCP AI Agent Identity Governance · CyberArk PVWA REST API

**Expanding next**

![Ansible](./assets/badges/ansible.svg)
![OpenShift](./assets/badges/openshift.svg)
![Cisco](./assets/badges/cisco.svg)

**Controls I map every project to**

![NIST](./assets/badges/nist.svg)
![HIPAA](./assets/badges/hipaa.svg)
![PCI-DSS](./assets/badges/pci-dss.svg)
![SOX](./assets/badges/sox.svg)
![ISO 27001](./assets/badges/iso-27001.svg)

---

## Certifications

**Earned**

![Security+](./assets/badges/security.svg)
![PMP](./assets/badges/pmp.svg)
![SC-500](./assets/badges/sc-500.svg)
![SC-300](./assets/badges/sc-300.svg)
![AZ-104](./assets/badges/az-104.svg)
![AZ-900](./assets/badges/az-900.svg)
![GFACT](./assets/badges/gfact.svg)
![OCI Foundations](./assets/badges/oci-foundations.svg)
![Oracle Autonomous DB](./assets/badges/oracle-autonomous-db.svg)

**Next, in order**

![1](./assets/badges/next-1.svg)
![2](./assets/badges/next-2.svg)
![3](./assets/badges/next-3.svg)
![4](./assets/badges/next-4.svg)
![5](./assets/badges/next-5.svg)
![6](./assets/badges/next-6.svg)

---

## Why identity, PAM, and Linux

```mermaid
flowchart TB
    U(["User, workload, or AI agent"]) --> ID["Identity & Governance<br/>Entra ID, SailPoint IIQ, Okta, AD<br/>who you are and why you have access"]
    ID --> PAM["Privileged Access<br/>CyberArk PAM, Entra PIM, Azure RBAC<br/>what you can touch, and for how long"]
    PAM --> INFRA["Infrastructure<br/>Azure, RHEL, Kubernetes<br/>where it actually runs"]
    INFRA -. "verifiable evidence" .-> AUD["Logs and policy-as-code<br/>NIST, HIPAA, PCI, SOX, ISO 27001"]
```

Identity is the perimeter. PAM is the safe inside. Linux is the floor the safe sits on. If you can't automate and verify all three together, you can't actually secure the enterprise.

---

## Right now

| | |
|---|---|
| **Role** | IDM (Azure) Automation Developer at KPMG |
| **Building** | `azure-entra-idm-accelerator`, `azure-enterprise-rbac-framework`, and the live SailPoint IIQ ↔ CyberArk SCIM bridge in `meridian-pam-program` |
| **Studying** | Palo Alto Networks PAM Self-Hosted Analyst (`PAM-SH-Analyst`, formerly CyberArk Defender) |
| **Recently shipped** | CyberArk PAM 15.0.1 DR Vault lab, SailPoint IIQ 8.2p1 (5,039 identities → 4,922 AD accounts), and `agent-identity-control-plane` |

---

## GitHub activity

<div align="center">

![GitHub stats](https://github-readme-stats.vercel.app/api?username=ZayLinux26&show_icons=true&theme=tokyonight&hide_border=true&count_private=true)
![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=ZayLinux26&layout=compact&theme=tokyonight&hide_border=true)

</div>

---

<div align="center">

## Let's talk

Working through an Azure IDM, Entra, CyberArk PAM, or SailPoint IdentityIQ architecture problem — or just following along with the Meridian labs? I'd love to connect.

[![Connect on LinkedIn](./assets/badges/connect-on-linkedin.svg)](https://www.linkedin.com/in/isaiah-herard)
[![Email me](./assets/badges/email.svg)](mailto:isaiahherard26@gmail.com)
[![Portfolio](./assets/badges/portfolio-2.svg)](https://github.com/ZayLinux26/iam-analyst-portfolio)

If something here helped you, star the repo. It helps other people find it too.

[![Back to top](./assets/badges/back-to-top.svg)](#top)

![Footer](./assets/footer.svg)

</div>
