# Security Policy

## Supported Versions

Only the latest published release receives security updates. Upgrade to the latest version before reporting an issue where possible.

| Version | Supported |
| --- | --- |
| Latest release | Yes |
| Older releases | No |

## Verify Official Releases

Download NS Code only from the [official GitHub Releases page](https://github.com/nyxaraindia/ns-code-releases/releases). Releases publish a SHA-256 checksum alongside the official `.exe` installer. Verify the downloaded file before running it:

```powershell
Get-FileHash .\NS-Code-Setup.exe -Algorithm SHA256
```

Compare the resulting `Hash` value with the SHA-256 checksum published for that exact release and installer. Do not run the installer if the values differ. If a release does not provide a checksum, wait for confirmation from the maintainers rather than treating an unverified file as official.

## Report a Vulnerability Privately

Please do not report security vulnerabilities in public issues. Report them privately using either:

- GitHub's **Report a vulnerability** option on the repository's **Security** tab (Security Advisories), if available; or
- Email **amalkunnumpurth@gmail.com** with a description of the issue and steps needed to reproduce it.

Please include the affected NS Code version and relevant impact details. Avoid sending sensitive personal data. We appreciate responsible disclosure and ask that you give the maintainers a reasonable opportunity to investigate and address a report before publicly disclosing it.