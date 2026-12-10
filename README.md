# Translation Manager

[![Translation Manager versions](https://releases.jumoo.co.uk/badges/versions/Jumoo.TranslationManager.svg)](https://releases.jumoo.co.uk/package.html?name=Jumoo.TranslationManager)
[![Translation Manager downloads](https://releases.jumoo.co.uk/badges/downloads/Jumoo.TranslationManager.svg)](https://www.nuget.org/packages/Jumoo.TranslationManager)

This is the public issue tracker for Translation Manager. The source code is private, so bug reports, questions and feature requests all come here.

Translation Manager lets you send Umbraco content for translation and bring it back, from inside the backoffice. It pulls out the words that need translating, sends them to a translation service or a translator, and merges the results back into your pages, blocks and rich text.

- [Report a bug](https://github.com/Jumoo/Jumoo.TranslationManager.Issues/issues/new?template=bug_report.yml)
- [Ask for a feature](https://github.com/Jumoo/Jumoo.TranslationManager.Issues/issues/new?template=feature_request.yml)
- [Documentation](https://docs.jumoo.co.uk/tm/)
- [Product page and pricing](https://jumoo.co.uk/translate/)

## What it does

- **Translation sets** say which content and languages to translate, and which connector to use. Separate content trees per language and culture-variant pages both work.
- **Translation jobs** collect the pages to translate, send them off, and track them until the translations are back, reviewed and approved.
- **Connectors** do the translating. Google, DeepL, Microsoft, XLIFF and AI connectors come with the package, and [more are available](https://jumoo.co.uk/translate/connectors/), including one for [Umbraco.AI](https://www.nuget.org/packages/Jumoo.TranslationManager.UmbracoAi).
- **Quick translate** and **auto translate** send a page to a machine connector straight away, or as soon as it changes, without anyone building a job.
- **Content Status** shows, for each language, which pages are missing, out of date or in a job.
- **Pending queue** collects changed pages so you can send them for translation together.
- **Translation memory** reuses earlier translations so you don't pay for the same text twice.
- **Notification emails** tell translators and editors when a job moves on. You can [change the templates](emails/).

## Install

```
dotnet add package Jumoo.TranslationManager
```

That brings in the bundled connectors too. Without a licence you can have one translation set and two languages. On a local site (a domain ending in `.localhost` or `.local`) there are no limits. For more, you need a [licence](https://jumoo.co.uk/translate/buy/).

## Versions

Translation Manager follows the Umbraco major version.

| Umbraco | Translation Manager |
| --- | --- |
| 18 | 18.x |
| 17 | 17.x |

Support dates for each version are on the [Jumoo support lifecycle](https://docs.jumoo.co.uk/SupportLifecycles) page.

What changed in each release: [v17 changelog](CHANGELOG-V17.md), [v18 changelog](CHANGELOG-V18.md), [v19 changelog](CHANGELOG-V19.md).

Older versions are out of support, but their changelogs are still here: [v8](CHANGELOG-v8.md), [v9](CHANGELOG-v9.md), [v10](CHANGELOG-V10.md), [v11](CHANGELOG-V11.md), [v10 to v12](CHANGELOG-v10-12-SHARED.md).

## Before you open an issue

- Search the [open and closed issues](https://github.com/Jumoo/Jumoo.TranslationManager.Issues/issues?q=is%3Aissue) first. Someone may have hit it already.
- Include your Umbraco and Translation Manager versions, and the connector you use. A lot of bugs only show up on some of them.
- Security problems go by email, not here. See [SECURITY.md](SECURITY.md).

More in [CONTRIBUTING.md](CONTRIBUTING.md).

---

Translation Manager is made by [Jumoo](https://jumoo.co.uk).
