# Changelog

All notable changes to Translation Manager for Umbraco v19, by release tag.

## 19.0.1 (`v19.0.1`)

The bundled connectors (Passthrough, Xliff, Google, Microsoft, DeepL and AI) are now their 19.0.0 releases, built for Translation Manager 19. Nothing else changed.

- Update: the bundled connectors move from their 18.x releases to 19.0.0

## 19.0.0 (`v19.0.0`)

Translation Manager for Umbraco 19. It runs on .NET 11, has everything from 18.6.0 (Content Status, per-set auto translate, settings you can edit in the backoffice), and handles the editors Umbraco 19 changes. Your v17 licence works with v19.

- Add: support for Umbraco 19's single URL picker (`Umbraco.UrlPicker.Single`). The Umbraco 19 upgrade moves your existing single link pickers to it, and their link titles and links keep translating
- Add: the link updater handles multiple document pickers and Single Block properties
- Fix: a block that pointed at a Library element (in a block list, block grid, single block or rich text) was removed from the target page when a translation was applied. The reference now stays. The element's own content isn't sent with the page, so translate it through a set on the Element Library
- Fix: values for a named segment inside a block could be sent for translation instead of the default value. Only the default segment is translated now, the same as properties on a page
- Change: **for connector developers**, the constructors marked obsolete in v18 are gone from `ApplicationStartingNotificationHandler`, `ContentNotificationHandler`, `TranslationJobService`, `AutoApproverNotificationHandler` and `HtmlDocumentMapper`. DI creates all of these, so this only affects code that calls the constructors itself
- Update: Umbraco 19, Jumoo.Processing 19.0.0 and Jumoo.Json 19.0.0. The bundled connectors stay on their 18.x releases, which run on Translation Manager 19. Their 19.0.0 releases are bundled in 19.0.1
