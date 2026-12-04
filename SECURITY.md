# Security policy

## Supported versions

Translation Manager ships one release line per Umbraco major and follows the
[Jumoo support lifecycle](https://docs.jumoo.co.uk/SupportLifecycles). A version gets all
fixes until its end of standard support, security fixes only from then until its end of
life, and nothing after that.

| Version | Standard support ends | Security fixes end |
| --- | --- | --- |
| 19.x | June 2027 | December 2027 |
| 18.x | December 2026 | June 2027 |
| 17.x | November 2027 | November 2028 |
| 13.x | December 2025 | December 2026 |
| Older | Ended | Ended |

Security fixes are free for every version inside its support period, and never need an
active licence.

## Reporting a vulnerability

Please report security problems privately. Don't open a public issue in this repo.

The packages are public on nuget.org, so we want to have a fix ready before anything is
written down where everyone can read it.

Email **security@jumoo.co.uk** with:

- the package and version affected
- what the problem is and what an attacker could do with it
- steps to reproduce it, or a proof of concept

### What to mention

Translation Manager takes content out of Umbraco, sends it to translation services, and
merges what comes back into your pages, so a few areas get looked at ahead of everything
else. Please say if the issue touches:

- **Backoffice authorisation.** A management API endpoint that runs without the section
  access or permissions it should require.
- **Connector responses.** A crafted reply from a translation service, or an uploaded
  XLIFF file, that causes code execution, path traversal or a file written where it
  shouldn't be.
- **Merging translations back.** Translated values that inject script or markup into
  blocks, rich text or other properties on the translated page.
- **Connector settings and keys.** Anything that exposes API keys or other connector
  settings to someone who shouldn't see them.
- **Licensing.** Anything that gets round licence validation or domain checks.
- **Notification emails.** Anything that lets content or job details reach someone
  outside the people set up to receive them.

If the issue is in a connector that ships as its own package (for example
`Jumoo.TranslationManager.DeepL`), say which one. The fix may land in that package rather
than in Translation Manager itself.

## What happens next

1. We acknowledge your report within a few working days.
2. We confirm the problem, work on a fix, and keep you updated.
3. We agree a disclosure date with you, release the fix for every supported version it
   affects, and publish a GitHub security advisory. We credit you unless you would rather
   we didn't.
