# Enterprise Identity Management Platform (EIMP)

> **IAM portfolio project | Cybernuggetz**  
> Workforce identity lifecycle, identity governance, provisioning, federation, and application access control.

## 1. Project overview

The Enterprise Identity Management Platform (EIMP) is a hands-on enterprise IAM lab built to demonstrate how workforce identities can be governed 
from an authoritative HR-style source through provisioning, authentication, application access, and periodic access review.

A CSV workforce dataset acts as the simulated HR source. 
MidPoint is the Identity Governance and Administration (IGA) platform: it ingests workforce records, correlates identities, applies role logic,
and provisions identities and entitlements to connected systems.
Keycloak provides central authentication and federation for downstream applications. 
Jenkins consumes OIDC authentication, while Nextcloud consumes SAML authentication.

The lab also includes directory integration, private-CA-backed TLS, role and group-based access, mover testing, separation-of-duties (SoD) controls,
and access certification.

This repository documents the implementation that was built and tested in the lab. It is a demonstration environment, 
not a production deployment or a claim of regulatory certification.

## 2. Objectives

- Establish a controlled workforce identity source using a structured CSV dataset.
- Use midPoint to correlate identities and manage lifecycle and role assignments.
- Automate department/subunit role assignment using identity attributes.
- Provision identity attributes and entitlements to connected target systems.
- Centralise downstream authentication through Keycloak.
- Demonstrate OIDC SSO with Jenkins and SAML SSO with Nextcloud.
- Apply group/role-based application authorisation and least privilege.
- Demonstrate mover processing, SoD policy behaviour, and access certification.
- Protect service endpoints with TLS and a locally trusted certificate authority.
- Retain configuration and test evidence so that the implementation can be reviewed.

## 3. Architecture

### 3.1 Logical architecture

```mermaid
flowchart LR
    HR["HR-style CSV<br/>Authoritative workforce data"]
    MP["midPoint<br/>IGA • correlation • lifecycle<br/>roles • governance"]
    KC["Keycloak<br/>Identity provider • realm: eimp"]
    J["Jenkins<br/>OIDC relying application"]
    NC["Nextcloud<br/>SAML service provider"]

    HR -->|"CSV resource / inbound mappings"| MP
    MP -->|"Provisioning / governed entitlements"| KC
    MP -->|"Keycloak connector / outbound mappings"| KC
    KC -->|"OIDC"| J
    KC -->|"SAML 2.0"| NC
```

### 3.2 Supporting infrastructure

- **Docker Compose** runs the containerised platform services.
- **Nginx Proxy Manager** provides the reverse-proxy entry points for the configured service hostnames.
- **mkcert** is used to create a locally trusted development CA and issue certificates for the lab hostnames.
- **VM / host networking and `/etc/hosts`** provide name resolution for the lab environment.
- **midPoint connector extension** is used for Keycloak integration because the connector is not included in the standard midPoint distribution
 used in this lab.


## 4. Technology stack

| Component | Purpose in the lab |
|---|---|
| midPoint | Identity governance, CSV ingestion, identity correlation, role assignment, provisioning, SoD, and certification |
| CSV workforce dataset | Simulated authoritative HR source |
| Keycloak | Identity provider, realm and client configuration, OIDC and SAML federation |
| Jenkins | OIDC-protected downstream application |
| Nextcloud | SAML-protected downstream application and group-based file access demonstration |
| Docker Compose | Container orchestration |
| Nginx Proxy Manager | Reverse proxy and service hostname routing |
| mkcert / private development CA | Local TLS certificate issuance and trust |
| Keycloak connector for midPoint | Enables midPoint to manage Keycloak through a connector resource |


## 5. Identity and access model

### 5.1 Authoritative identity data

The CSV dataset supplies workforce attributes such as:

- Employee identifier
- First and last name
- Work email
- Department/subunit
- Job title
- Employee type
- Manager status
- Location

# The employee identifier is mapped into the midPoint identity `name` property and is used as the identity correlation value in this implementation.

### 5.2 Attribute flow

| Workforce source attribute | midPoint property | Purpose |
|---|---|---|
| `employee_id` | `name` | Identity identifier / correlation |
| `work_email` | `emailAddress` | Work email |
| `firstname` | `givenName` | Given name |
| `lastname` | `familyName` | Family name |
| `subunit` | `extension/subunit` | Department/subunit role assignment |
| `isManager` | `extension/isManager` | Manager classification |
| `location` | `locality` | Workforce location |
| `employee_type` | `subtype` | Employment classification |
| `job_title` | `title` | Job title |

The table above reflects the mapping documented in the implementation notes.

### 5.3 Role and entitlement model

- Baseline roles are created for the department/subunit values represented in the workforce dataset.
- An object template uses `extension/subunit` to assign the corresponding role to a user.
- Separate manager roles are used for manager-specific access and provisioning behaviour.
- Role inducements are used to provision target entitlements.
- Keycloak groups are mapped to downstream application groups/authorities.
- Nextcloud folder permissions are associated with the relevant groups.


## 6. Implemented capabilities

| Capability | Implementation in this lab | Evidence to link |
|---|---|---|
| Authoritative source ingestion | CSV resource configured in midPoint with inbound attribute mappings and synchronization rules | [evidence](https://github.com/yusufisiaqcyber/Enterprise-Identity-Management-Platform/blob/main/Screenshots/midpoint-inbound-mapping.png) |
| Identity correlation | Employee ID mapped to the midPoint identity identifier | [evidence](https://github.com/yusufisiaqcyber/Enterprise-Identity-Management-Platform/blob/main/Screenshots/user%20details.png) |
| Attribute extension | Custom midPoint extension attributes used for workforce-specific values | [evidence](https://github.com/yusufisiaqcyber/Enterprise-Identity-Management-Platform/blob/main/Screenshots/midpoint%20schema%20extension.png) |
| Dynamic role assignment | Object template assigns a subunit role based on `extension/subunit` | [evidence](https://github.com/yusufisiaqcyber/Enterprise-Identity-Management-Platform/blob/main/Screenshots/object%20template.png) |
| Keycloak provisioning | Keycloak connector resource and outbound attribute mappings | [evidence](https://github.com/yusufisiaqcyber/Enterprise-Identity-Management-Platform/blob/main/Screenshots/keycloak%20outbound%20mapping.png) |
| OIDC SSO | Keycloak realm/client integration with Jenkins | [evidence](https://github.com/yusufisiaqcyber/Enterprise-Identity-Management-Platform/blob/main/Screenshots/keycloak%20jenkins%20client%20configuration.png) |
| SAML SSO | Keycloak SAML client integration with Nextcloud | [evidence](https://github.com/yusufisiaqcyber/Enterprise-Identity-Management-Platform/blob/main/keycloak-nextclous%20federation.png) |
| Group-based access | Keycloak group/role claims used by downstream applications | [evidence](https://github.com/yusufisiaqcyber/Enterprise-Identity-Management-Platform/blob/main/Screenshots/saml%20downstream.png) |
| Separation of duties | MidPoint role policy rules define incompatible role combinations and policy actions | [evidence](https://github.com/yusufisiaqcyber/Enterprise-Identity-Management-Platform/blob/main/Screenshots/SoD%20conflict%20firing.png) |
| Mover scenario | Changing a user's subunit in the CSV caused the previous role-derived access to be removed and the new role-derived access to be applied | [evidence](https://github.com/yusufisiaqcyber/Enterprise-Identity-Management-Platform/blob/main/Screenshots/midpoint-users.png) |
| Access certification | A midPoint campaign was configured to review users associated with the Account role and their assignments | [evidence](https://github.com/yusufisiaqcyber/Enterprise-Identity-Management-Platform/blob/main/Screenshots/Access%20certification%20campaign.png) |




## 7. Deployment overview

The complete click-by-click configuration is maintained in `docs/implementation.md`. At a high level, the deployment follows this order:

1. Prepare service DNS names, host mappings, Docker networks, and reverse-proxy routes.
2. Create the local development CA and issue certificates for the service hostnames.
3. Configure Nginx Proxy Manager and verify HTTPS access to each service.
4. Deploy the Compose stack and verify service health.
5. Configure the CSV authoritative resource in midPoint and import the workforce dataset.
6. Configure inbound mappings, synchronization rules, extension attributes, roles, and the object template.
7. Install and configure the Keycloak connector for midPoint; establish certificate trust for the connector connection.
8. Configure the Keycloak realm, connector resource, account mappings, and group/entitlement provisioning.
9. Configure Jenkins as an OIDC client and validate group/role mapping.
10. Configure Nextcloud as a SAML service provider and validate attribute/group mapping.
11. Configure SoD policy rules and an access certification campaign.
12. Execute the test cases and capture redacted evidence.

### Prerequisites

- A Linux host with Docker Engine and Docker Compose.
- Nginx Proxy Manager already deployed and reachable.
- midPoint, Keycloak, Jenkins, Nextcloud, and any required directory services deployed or defined in the Compose/VM environment.
- Administrative access to configure each service.
- A controlled sample workforce CSV.
- `mkcert` installed on the host used to generate the local development certificates.
- DNS or host-file entries that resolve the configured service names from the browser and from any service that must connect to them.

### Important environment-specific settings

Do not copy the following values blindly from a README. Confirm them against your actual deployment:

- Docker volume names and container names.
- midPoint connector directory and keystore path.
- Keycloak realm, client IDs, client secret, and service-account permissions.
- Reverse-proxy hostnames and upstream ports.
- Nextcloud public URL, SAML entity ID, ACS URL, and SLO endpoints.
- CSV path inside the midPoint container.
- Certificate SANs and truststore locations.


## 8. Validation and test scenarios

The following scenarios should be maintained as repeatable test cases. Add the actual result, date, configuration version, and evidence path before describing a test as passed.

| Test ID | Scenario | Expected result |
|---|---|---|
| EIMP-01 | Import a valid workforce record | midPoint creates or correlates one identity and maps the expected attributes |
| EIMP-02 | Re-import an existing employee | No duplicate identity is created |
| EIMP-03 | Change a user's subunit | Previous subunit-derived role/access is removed and the new role/access is applied |
| EIMP-04 | Provision a user to Keycloak | The Keycloak account receives the expected mapped identity attributes and group/entitlement |
| EIMP-05 | Authenticate to Jenkins | User signs in through Keycloak using OIDC and receives only the intended application authority |
| EIMP-06 | Authenticate to Nextcloud | User signs in through Keycloak using SAML and receives the expected mapped attributes/groups |
| EIMP-07 | Attempt an incompatible role combination | The configured SoD policy action is triggered |
| EIMP-08 | Run the access certification campaign | Review items are generated for the intended population and decisions can be remediated |
| EIMP-09 | Test an unassigned user | User does not receive protected application access |
| EIMP-10 | Test certificate trust failure | The affected TLS connection fails rather than silently falling back to an untrusted connection |


## 9. Security considerations

- Treated the workforce CSV as a high-impact identity source. Restrict write access and validate records before import.
- Used a stable employee identifier for correlation; do not rely on display name or email as a unique key.
- Used dedicated connector/service identities with only the permissions required for the integration.
- Stored secrets outside source control and rotate default or lab credentials before sharing the repository.
- Restricted Keycloak administrative and service-account permissions to the minimum required by the connector.
- Used exact OIDC redirect URIs and SAML endpoint values.
- Validated token/assertion signatures, issuer, audience, expiry, and relevant protocol parameters.
- Used TLS with certificate and hostname validation. Do not disable validation to make a connector work.
- Applied least privilege to roles, groups, folder permissions, and application authorities.
- Reviewed SoD conflicts across effective/induced access, not only direct role assignments.
- Documented session and token behaviour during mover and leaver events.
- Redacted secrets, tokens, personal data, and internal addresses from screenshots and logs before publication.

## 10. Known limitations

- The HR source is a CSV simulation, not a live HRIS integration.
- The environment is a portfolio lab and is not designed for enterprise high availability.
- Local development certificates and host-file DNS are suitable for a controlled lab, not a production trust model.
- Downstream applications may retain an existing session or already-issued token until its expiry or revocation mechanism takes effect.
- The exact connector, application, and platform versions must be recorded to make the deployment reproducible.
- This project does not claim formal compliance with SOX, NIST, ISO 27001, or any other certification framework.


## 11. Project ownership

**Project:** Enterprise Identity Management Platform  
**Portfolio:** Cybernuggetz IAM Portfolio  
**Maintainer:** Yusuf Isiaq

This project is maintained as a practical demonstration of IAM engineering, identity governance, federation, and access-control implementation. Configuration and evidence are provided for learning and technical review; secrets and sensitive operational data are intentionally excluded.
