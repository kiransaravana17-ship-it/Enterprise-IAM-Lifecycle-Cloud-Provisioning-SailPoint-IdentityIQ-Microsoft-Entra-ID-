# Enterprise IAM Lifecycle & Cloud Provisioning (SailPoint IdentityIQ & Microsoft Entra ID)

End-to-end Identity Governance and Administration (IGA) implementation integrating **SailPoint IdentityIQ 8.5** with **Microsoft Entra ID (Azure AD)** using an authoritative **HR Feed** to automate Joiner, Mover, and Leaver (JML) cloud provisioning and Role-Based Access Control (RBAC).

---

## Architecture & Provisioning Flow

```text
[ Authoritative HR Feed (CSV) ]
               │
               ▼
[ SailPoint IdentityIQ 8.5 ]
   ├── Identity Cube Refresh & Correlation
   ├── Lifecycle Triggers (Joiner / Leaver)
   └── RBAC Role Assignment (Business Roles ──► IT Roles)
               │
               ▼  (Microsoft Graph API / OAuth 2.0 Client Credentials)
[ Corporate-Entra-ID Tenant ]
   ├── Automated Account Creation & Disablement
   └── Security Group & Entitlement Provisioning