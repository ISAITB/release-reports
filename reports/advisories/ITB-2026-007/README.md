# ITB-2026-007: Privilege escalation possible for low-privilege account via crafted HTTP header and parameter manipulation

- **Severity:** high (CVSS 8.8)
- **CVSS vector:** `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H`
- **Weakness:** [CWE-639](https://cwe.mitre.org/data/definitions/639.html), [CWE-269](https://cwe.mitre.org/data/definitions/269.html)
- **Published:** 2026-11-30T00:00:00Z

## Description

A malicious user can exploit a low-privilege account to achieve a privilege escalation by means of a crafted HTTP header, or by means of parameter manipulation in the account update screen.

We would like to thank Robbe Verbruggen (R4UB3R) for responsibly reporting the security vulnerability and providing a proof of concept that helped us identify and address the issue.

## Details

The gitb-ui application uses a custom HTTP header to identify the requesting user account. This is determined server-side by evaluating a received token from the frontend application, against its internal session store through which the user identifier matching takes place. Although user resolution takes place server-side, the mechanism used to propagate the identifier for downstream processing is the injected HTTP header. This is never expected to be provided by the frontend application, but if it is provided by an attacker, it can take precedence over the legitimate identifier resulting from the user resolution. The result of this, is that a potentially low privilege user that obtains a valid token can use this to pass the authorization check, and then inject the identifier of a user having a higher role to achieve the privilege escalation.

A related vulnerability comes from the operation used to update organisation user accounts. This operation accepts an identifier which is not validated server-side, allowing an organisation user to achieve a higher-privilege role.

## Recommendation

Users are advised to upgrade their GITB Test Bed software to release 1.30.6 or later. As of this release:
- Unexpected HTTP headers are rejected, and user identity propagation uses a mechanism that cannot be externally influenced.
- Resolved identifiers when updating user accounts are controlled to ensure no privilege escalation is possible.

If users are unable to upgrade, a temporary mitigation for the above is as follows:
- Configure your reverse proxy exposing the gitb-ui application to remove a received `GITB-USER-ID` HTTP header.
- As part of the community's permissions, disable user management for organisation users.

## Affected software

- `pkg:maven/com.gitb/GITB`: `vers:maven/<1.30.6`

## References

- <https://cwe.mitre.org/data/definitions/269.html>
- <https://cwe.mitre.org/data/definitions/639.html>

## Files

- Machine-readable advisory (CycloneDX): [ITB-2026-007.json](ITB-2026-007.json)
- Signature: [ITB-2026-007.json.sigstore.json](ITB-2026-007.json.sigstore.json)

Verify with `cosign verify-blob --key cosign.pub --bundle ITB-2026-007.json.sigstore.json ITB-2026-007.json` (see the
repository README for details).
