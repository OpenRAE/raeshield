# Project maintainers

This reference identifies the project owner and reporting routes.
raeshield currently has one maintainer:

| Maintainer | Role | Access |
| --- | --- | --- |
| Brad Edwards ([GitHub](https://github.com/Brad-Edwards)) | Maintainer | Repository administrator |

The maintainer reviews changes and makes releases.
The maintainer also handles private security reports and decides the scope.

Use [SUPPORT.md](SUPPORT.md) for ordinary reports.
Use [SECURITY.md](SECURITY.md) for private vulnerability reports.
Use [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md#report-a-concern) for conduct concerns.

## Manage the repository credentials

This section tells you how to store, access, and rotate the credentials that the workflows use.

| Name | Location | Purpose | Permissions |
| --- | --- | --- | --- |
| `SONAR_TOKEN` | Repository secret | SonarCloud scoped organization token `raeshield-ci` | Execute analysis on the `OpenRAE_raeshield` project only |
| `RELEASE_PLEASE_PRIVATE_KEY` | Repository secret | Private key of the `raeshield-release-please` GitHub App. release-please and the `secret-scanning-alerts` check use it. | See the next table |
| `RELEASE_PLEASE_CLIENT_ID` | Repository variable | Client ID of the same app. It is not secret. | None |

The `raeshield-release-please` app is installed only on `OpenRAE/raeshield` and has these repository permissions:

| Permission | Access |
| --- | --- |
| Contents | Read and write |
| Issues | Read and write |
| Pull requests | Read and write |
| Secret scanning alerts | Read |

Each workflow asks the app only for the permissions that it needs.

### Store a credential

Store credentials only in GitHub Actions secrets. Do not put a credential in a file, an issue, or a log.
The commands ask for the value, so the value does not go into the shell history:

```shell
gh secret set SONAR_TOKEN --repo OpenRAE/raeshield
gh variable set RELEASE_PLEASE_CLIENT_ID --repo OpenRAE/raeshield
```

Read the private key from the downloaded file, then delete the file:

```shell
gh secret set RELEASE_PLEASE_PRIVATE_KEY --repo OpenRAE/raeshield < private-key.pem
```

### Access a credential

GitHub does not show the value of a stored secret. Repository administrators can replace it.
Workflows from forks and from Dependabot cannot read the secrets.

### Rotate a credential

`SONAR_TOKEN` expires on 2027-12-25. The app key does not expire.
Rotate a credential before it expires. If a credential leaks, revoke it first.

1. Create a new credential with the same permissions in SonarCloud or GitHub.
2. Store the new value with the commands in this guide.
3. Run the workflow that uses the credential and make sure that it passes.
4. Revoke the old credential.
