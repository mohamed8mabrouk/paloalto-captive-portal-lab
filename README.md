[README.md](https://github.com/user-attachments/files/35571519/README.md)
# Palo Alto Networks Captive Portal Lab (PA-VM)

A hands-on lab that documents how to configure **User-ID with Captive Portal** (redirect mode) on a **Palo Alto Networks VM-Series (PA-VM)** firewall, so that LAN users must authenticate before they can reach the internet, and are then filtered by an application-based security policy.

> 📄 A full PDF write-up is available in [`docs/Palo-Alto-Captive-Portal-Lab.pdf`](docs/Palo-Alto-Captive-Portal-Lab.pdf).

---

## Table of contents

1. [Lab overview](#lab-overview)
2. [Topology](#topology)
3. [Configuration summary](#configuration-summary)
4. [Step-by-step configuration](#step-by-step-configuration)
5. [Testing and results](#testing-and-results)
6. [Observations and recommendations](#observations-and-recommendations)
7. [Repository structure](#repository-structure)

---

## Lab overview

| Item | Value |
|------|-------|
| Platform | Palo Alto Networks PA-VM (virtual firewall) |
| Feature | User-ID / Captive Portal (**redirect** mode) |
| Authentication | Local database via authentication profile `Captive-Portal` |
| Client | Windows machine in the LAN zone using Microsoft Edge |
| Goal | Force users to log in, then allow only selected applications |

## Topology

```mermaid
flowchart LR
    C["Windows Client<br/>LAN"] -->|"LAN 192.168.2.0/24"| FW
    subgraph FW["PA-VM Firewall"]
        direction TB
        E2["ethernet1/2 - zone LAN<br/>192.168.2.2/24<br/>Mgmt profile: Captive MGMT"]
        E1["ethernet1/1 - zone WAN<br/>192.168.1.20/24"]
        E2 --- E1
    end
    FW -->|"WAN 192.168.1.0/24"| I(("Internet"))
```

## Configuration summary

### Interfaces (`Network > Interfaces`)

| Interface | Type | IP address | Virtual router | Zone | Mgmt profile |
|-----------|------|-----------|----------------|------|--------------|
| ethernet1/1 | Layer3 | 192.168.1.20/24 | default | WAN | - |
| ethernet1/2 | Layer3 | 192.168.2.2/24 | default | LAN | Captive MGMT |

### Zones (`Network > Zones`)

| Zone | Type | Interface | Packet buffer protection | User-ID enabled |
|------|------|-----------|--------------------------|-----------------|
| LAN | layer3 | ethernet1/2 | Yes | **Yes** |
| WAN | layer3 | ethernet1/1 | Yes | No |

### Interface management profiles (`Network > Network Profiles > Interface Mgmt`)

| Profile | Ping | HTTP | HTTPS | Response Pages | User-ID |
|---------|:----:|:----:|:-----:|:--------------:|:-------:|
| `pro` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `Captive MGMT` | ✅ | - | - | ✅ | ✅ |

`Response Pages` must be enabled on the LAN interface profile, otherwise the captive portal login page cannot be served to users.

### Authentication profiles (`Device > Authentication Profile`)

| Name | Method | Allow list | Notes |
|------|--------|-----------|-------|
| Local | Local | `ali`, `group` | General local users |
| LDAP-Profile | LDAP | `all` | Server profile `LDAP`, password-expiry message 7 days |
| samir | Local | `samir` | Per-user profile |
| **Captive-Portal** | Local | `Guest-Group` | **Used by the Captive Portal** |

### Captive Portal settings (`Device > User Identification > Captive Portal Settings`)

| Setting | Value |
|---------|-------|
| Enable Captive Portal | ✅ Enabled |
| Timer (min) | 60 |
| Idle Timer (min) | 15 |
| Authentication Profile | `Captive-Portal` |
| GlobalProtect Network Port (UDP) | 4501 |
| Mode | **redirect** |
| Session Cookie | Enabled, timeout 1440 min, roaming true |
| Redirect Host | 192.168.2.2 |
| SSL/TLS Service Profile | *(none)* |
| Certificate Profile | *(none)* |

### Security policy (`Policies > Security`)

| # | Name | From → To | Source address | Application | Action | Notes |
|---|------|-----------|----------------|-------------|--------|-------|
| 1 | SRV | LAN → WAN | `SR...` (server object) | dns | Allow | application-default |
| 2 | Internet | LAN → WAN | `PC` | facebook, linkedin, ssl, web-browsing | Allow | ~6.7k hits |
| 3 | Publish Server | WAN → LAN | any → 192.168.1.25 | web-browsing | Allow | **Disabled** |
| 4 | intrazone-default | intrazone | any | any | Allow | Default rule |
| 5 | interzone-default | interzone | any | any | **Deny** | Default rule |

## Step-by-step configuration

1. **Configure interfaces and zones**
   - `ethernet1/1` → Layer3, `192.168.1.20/24`, zone **WAN**.
   - `ethernet1/2` → Layer3, `192.168.2.2/24`, zone **LAN**.
2. **Enable User-ID on the LAN zone** (`Network > Zones > LAN > Enable User Identification`).
3. **Create an Interface Management Profile** (`Captive MGMT`) with *Response Pages* and *User-ID* (and Ping for testing), and attach it to `ethernet1/2`.
4. **Create the authentication profile** `Captive-Portal` (type Local) and add the `Guest-Group` to its allow list. Create the local users / group (for example `Guest-01`).
5. **Enable Captive Portal** (`Device > User Identification > Captive Portal Settings`): mode `redirect`, authentication profile `Captive-Portal`, redirect host `192.168.2.2`.
6. **Create an Authentication policy rule** (`Policies > Authentication`) that matches LAN → WAN web traffic and uses the captive portal authentication enforcement object. *(This rule is not shown in the screenshots, see the note below.)*
7. **Create the security policy** so that authenticated users can use only the approved applications (rule `Internet`), and keep the default `interzone-default` deny rule.
8. **Commit** the configuration.

## Testing and results

| # | Test | Expected | Result | Screenshot |
|---|------|----------|--------|-----------|
| 1 | Browse to a website from the LAN client | Redirected to the *Login Required* captive portal page | ✅ `https://192.168.2.2:6081/php/uid.php?...` | [01](images/01-captive-portal-login-page.png) |
| 2 | Log in with `Guest-01` | Authentication succeeds | ✅ | [01](images/01-captive-portal-login-page.png) |
| 3 | Open **Facebook** | Allowed by rule `Internet` | ✅ Page loads | [02](images/02-test-facebook-allowed.png) |
| 4 | Open **YouTube** | Not in the allowed application list → denied | ✅ Blocked ("no internet connection" page) | [03](images/03-test-youtube-blocked.png) |
| 5 | Open **LinkedIn** | Allowed by rule `Internet` | ✅ Page loads | [04](images/04-test-linkedin-allowed.png) |

## Observations and recommendations

- **Certificate warning:** The portal page shows *Not secure* because no *SSL/TLS Service Profile* and no *Certificate Profile* are configured. For production, create a certificate (ideally signed by an internal or public CA), bind it through an SSL/TLS Service Profile, and use a redirect host that matches the certificate name.
- **Authentication policy:** The *Authentication* section in the policy menu has a configuration marker, but the rule itself was not captured in the screenshots. Add a screenshot of it if you want the lab to be fully reproducible.
- **Rule 2 `Internet`:** The *User* column is `any`. Consider restricting it to `known-user` or to the `Guest-Group` so that access is bound to the authenticated identity.
- **Rule 3 `Publish Server`:** Currently disabled (8 hits, last on 2026-11-25).
- **Security profiles:** The Profile column is `none` on all allow rules. Attach Antivirus, Anti-Spyware, Vulnerability Protection and URL Filtering profiles for real-world use.
- **Logging:** Make sure log forwarding is enabled on rules 1 and 2 so that User-ID events can be reviewed under `Monitor`.

## Repository structure

```
paloalto-captive-portal-lab/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   └── Palo-Alto-Captive-Portal-Lab.pdf
└── images/
    ├── 01-captive-portal-login-page.png
    ├── 02-test-facebook-allowed.png
    ├── 03-test-youtube-blocked.png
    ├── 04-test-linkedin-allowed.png
    ├── 05-security-policies.png
    ├── 06-network-interfaces.png
    ├── 07-security-zones.png
    ├── 08-interface-mgmt-profiles.png
    ├── 09-authentication-profiles.png
    └── 10-captive-portal-settings.png
```

> **Privacy note:** Personal information (email and profile names) visible in the browser screenshots has been blurred. Never commit real passwords, API keys or firewall configuration exports containing secrets.

## License

Released under the [MIT License](LICENSE).
