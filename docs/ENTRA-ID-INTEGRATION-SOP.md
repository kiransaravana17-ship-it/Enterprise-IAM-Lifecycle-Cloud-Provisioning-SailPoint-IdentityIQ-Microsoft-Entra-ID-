# Standard Operating Procedure (SOP): Microsoft Entra ID Integration with SailPoint IdentityIQ

| Document Metadata | Details |
| :--- | :--- |
| **SOP ID** | IAM-SOP-ENTRA-001 |
| **Target Application** | Microsoft Entra ID (Azure Active Directory) |
| **Connector Type** | SailPoint IdentityIQ Microsoft Entra ID Connector |
| **Capabilities** | Account Aggregation, Group Aggregation, JML Provisioning (Create/Modify/Enable/Disable) |

---

## 1. Prerequisites
1. **Entra ID Administrative Access:** Global Administrator or Application Administrator + Privileged Role Administrator in the target Microsoft Entra tenant.
2. **Outbound HTTPS (TCP 443):** Connectivity from the IdentityIQ Tomcat server to `https://login.microsoftonline.com` and `https://graph.microsoft.com`.
3. **Authoritative Source:** `HR Feed` delimited file aggregation active in IdentityIQ so identity attributes (`firstname`, `lastname`, `email`, `department`, `status`) populate prior to correlation.
4. **TLS Certificates:** DigiCert Global Root G2/G3 certificates trusted in the IdentityIQ JVM `cacerts` keystore.

---

## 2. Phase 1: Microsoft Entra ID Configuration (Entra Admin Center)

### Step 2.1: Register the SailPoint Enterprise Application
1. Sign in to **Microsoft Entra Admin Center** (`https://entra.microsoft.com`).
2. Go to **Identity > Applications > App registrations > New registration**.
3. Configure:
   * **Name:** `SailPoint-IIQ-Connector`
   * **Supported account types:** *Accounts in this organizational directory only (Single tenant)*
   * **Redirect URI:** Leave blank
4. Click **Register** and record the **Application (client) ID** and **Directory (tenant) ID**.

![Entra App Registration](screenshots/01_iiq_entra_registration.png)

### Step 2.2: Generate Client Secret
1. Navigate to **Certificates & secrets > Client secrets > New client secret**.
2. Set a description (`IIQ-Connector-Secret`) and expiry, click **Add**, and copy the secret **Value**.

### Step 2.3: Assign Microsoft Graph API Permissions
1. Navigate to **API permissions > Add a permission > Microsoft Graph > Application permissions**.
2. Add:
   * `User.ReadWrite.All`
   * `Group.ReadWrite.All`
   * `Directory.ReadWrite.All`
3. Click **Grant admin consent for [Tenant Name]** and verify green checkmarks appear for all rows.

![Entra Graph Permissions](screenshots/02_iiq_entra_graph_permissions.png)

---

## 3. Phase 2: SailPoint IdentityIQ Application Onboarding

### Step 3.1: Create & Test `Corporate-Entra-ID`
1. Log in to SailPoint IdentityIQ as `spadmin` and navigate to **Applications > Application Definition > Add New Application**.
2. Set **Name** to `Corporate-Entra-ID` and **Application Type** to `Microsoft Entra ID`.
3. Under **Configuration**, enter **Tenant ID**, **Client ID**, and **Client Secret** (`Grant Type: Client Credentials`).
4. Click **Test Connection** and confirm **`Test Connection Succeeded`**.

![IIQ Test Connection](screenshots/03_iiq_test_connection.jpeg)

### Step 3.2: Discover Schema & Configure Provisioning
1. Under **Schema**, discover **Account Schema** (`objectId` as Identity Attribute, `userPrincipalName` as Display Attribute, `groups` as Entitlement + Multi-Valued) and **Group Schema** (`objectId` / `displayName`).
2. Configure **Correlation** matching `mailNickname` / `userPrincipalName` prefix to IdentityIQ `name` or `email`.
3. Configure **Create Provisioning Policy** (`userPrincipalName`, `mailNickname`, `displayName`, `accountEnabled`, `password`, `forceChangePasswordNextSignIn`, `usageLocation`).

![IIQ Schema Discovery](screenshots/04_iiq_schema_discovery.jpeg)


---

## 4. Phase 3: Aggregation & JML Lifecycle Validation
1. Run **Account Group Aggregation** (`Promote managed attributes` enabled) to load Entra security groups into the Entitlement Catalog.
2. Run **Account Aggregation** to link existing Entra accounts to Identity Cubes.
3. Validate **Joiner** and **Leaver** triggers using `HR Feed` status changes and Business/IT Role mappings (`BR-Active-Employee`, `BR-Engineering-Employee`, `BR-Finance-Employee` -> `IT-Entra-Base-Access`, `IT-Entra-Engineering-Access`, `IT-Entra-Finance-Access`).

![IIQ Aggregation Verification](screenshots/05_iiq_aggregation_verification.png)

---

## 5. Error Handling & Troubleshooting Runbook

| Error Code / Symptom | Root Cause | Resolution |
| :--- | :--- | :--- |
| **`AADSTS7000215: Invalid client secret provided`** | Secret ID pasted instead of Secret Value, or secret expired. | Generate a new client secret in Entra Portal, copy the **Value**, update IIQ Application Configuration, and re-test connection. |
| **`HTTP 403 Forbidden: Insufficient privileges`** | Missing Graph Application permission or admin consent not granted. | Confirm permissions are **Application** type (not Delegated) and click **Grant admin consent**. |
| **`Request_BadRequest: userPrincipalName already exists`** | UPN collision with an active or soft-deleted account in Entra ID. | Purge stale account from Entra **Deleted users** or add collision suffix logic in the Create Provisioning Policy. |
| **`Request_BadRequest: mailNickname contains invalid characters`** | HR `firstname` or `lastname` contains spaces or special characters. | Sanitize `mailNickname` using `.replaceAll("[^a-zA-Z0-9._-]", "")`. |
| **`HTTP 429 Too Many Requests`** | Microsoft Graph API throttling during bulk aggregation/provisioning. | Reduce task partition threads and configure `retryableErrors` (`429`, `TooManyRequests`) with `maxRetryCount="3"`. |
| **`Invalid usage location` on license group assignment** | M365 license group assigned without 2-letter ISO `usageLocation`. | Populate `usageLocation` (e.g., `"IN"` or `"US"`) in the Create Provisioning Policy. |
| **`SSLHandshakeException: PKIX path building failed`** | JVM truststore missing Microsoft Graph TLS root/intermediate cert. | Import `graph.microsoft.com` certificate chain into `%JAVA_HOME%\lib\security\cacerts` via `keytool` and restart Tomcat. |