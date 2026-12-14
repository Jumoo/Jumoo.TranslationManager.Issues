# Changelog

All notable changes to Translation Manager for Umbraco v18, by release tag.

## 18.7.0 (`v18.7.0`)

Brings the 17.13.0 changes to the v18 line: connector settings such as API keys are now stored encrypted, what users can see in Translation Manager follows their section access and translation permissions, and the update check sends less. We recommend upgrading.

- Add: connector settings such as API keys and passwords are stored encrypted, using ASP.NET Data Protection (the same approach as Umbraco.AI). Settings you already have are encrypted the next time you save the connector's settings. If you copy a database to another site without its Data Protection keys, those settings read as not set, and the connector's settings page names the ones to enter again
- Add: a `Translation:EncryptSensitiveSettings` setting. Set it to `false` in appsettings.json to keep connector settings unencrypted, as before
- Change: what users can see in Translation Manager follows their section access and translation permissions. Jobs and pages in the Translation section need access to that section, and setup and licence screens need the Settings section. Sending to translation needs the Translation or Settings section, or a translation permission. Users with the Manage permission but no Translation section can still use the content app
- Fix: a local site with no licence showed as unlicensed until it was restarted
- Change: the update check sends only the installed version, and `Translation:AddOnPing` turns it off

## 18.6.0 (`v18.6.0`)

Brings the 17.12.0 features and fixes to the v18 line: a Content Status page that shows what is missing, out of date or in a job, auto translate that you turn on per set, and Translation Manager settings you can edit in the backoffice. On v18, Content Status also works for Library element sets. We recommend upgrading. This release moves to Jumoo.Processing 18.4, so if you also run uSync.Complete, update that to its latest v18 release at the same time.

- Add: a **Content Status** tab in the Translation section. Pick a set and a language to see every page as missing, out of date (with how many versions behind), in a job, or up to date. Click a tile to filter the list. You can pick pages across the list and send them to translation together, or send one from its row. A page in a job links to the job, and a page with changes waiting in the pending queue links to those changes
- Add: Content Status works for Library element sets. It lists the elements under the set's folder, and an element changed after it was translated shows as out of date
- Add: **auto translate** per set. Turn it on in a set's settings, and pages queued when they're saved or published go to the set's default connector without anyone creating a job. If the separate AutoTranslate package is installed, it keeps doing the work instead, so content isn't sent twice ([#111](https://github.com/Jumoo/Jumoo.TranslationManager.Issues/issues/111))
- Add: Translation Manager's settings and notification settings can be edited and saved in the backoffice. A value set in appsettings.json still wins, and is shown as "Set in appsettings.json". "Translate on save" is now called "Queue changes", which is what it does
- Add: the starter set created on install has Quick translate on, and the first machine connector you set up becomes its default connector, so Quick translate works without editing the set
- Add: the Connectors list in Settings groups connectors into AI, Machine translation, File based and Translation services
- Add: the Translation view on a page flags languages that have changes waiting in the pending queue, and block values in the item view show as blocks instead of a list of raw values
- Change: a tidy-up of every Translation Manager screen, with clearer labels, coloured status tags, and toggles for on/off settings
- Fix: saving a connector's settings lost any setting not shown on its settings page. For example, DeepL's Map Glossaries setting was lost, and a disabled connector came back on the next time its settings were saved ([#110](https://github.com/Jumoo/Jumoo.TranslationManager.Issues/issues/110))
- Fix: approving a job for a page that had no translated version yet failed when the job came from the pending queue
- Fix: approving in the background reported every page as published, even when one failed. It now shows what was approved and what failed. With background approval turned on, the approve dialog's "Approve in background" option decides how each approval runs
- Fix: Quick translate said the page was translated and published when the connector hadn't returned the translation yet. It now says the job was sent and is waiting
- Fix: working out whether a translation is out of date is more accurate. Publishing a page no longer makes its translation look out of date straight away, and Translation Manager's own saves during approval no longer count as changes
- Fix: archiving a job that was never approved no longer makes its pages show as translated, and bulk translation only sends the pages you picked
- Fix: the Quick translate button only shows when the page's set can use it
- Update: the bundled DeepL connector is now 18.2.2 and the Google connector 18.0.2. Jumoo.Processing is 18.4.2, which puts much less load on the database during long runs and adds columns to its own table when the site starts

## 18.5.0 (`v18.5.0`)

Brings the 17.11.0 features and fixes to the v18 line: a button to resend a job's notification emails, a temporary licence for older keys, much faster translation memory, and Clone to Language fixes for block properties. We recommend upgrading.

- Add: a bell button in the job page footer resends the notification emails for the job's current stage, for when a translator has lost the original email. Received and reviewing jobs resend the Received email, approved and closed jobs the Approved one. Only the email is resent, so nothing else that runs at that stage, such as auto approval, runs again ([#109](https://github.com/Jumoo/Jumoo.TranslationManager.Issues/issues/109))
- Add: when the licence key is for an older version of Translation Manager, the licence page shows a warning with a button to get a one-off temporary licence. If the licence is set in appsettings, nothing is saved and the page shows the new key and domains to copy there
- Fix: translation memory slowed down a lot once it held many rows. With 500,000 rows, approving a job no longer scans the memory table for every translated value, and listing, counting and deleting memory now runs in the database. A migration adds two indexes to the memory table
- Fix: Clone to Language left a culture-variant Block List, Block Grid, Single Block or rich text block property's blocks in the source language, so on the target page they showed as drafts with no content. An invariant block property on a culture-variant page wasn't cloned at all. Both are now cloned to the target language, including nested blocks
- Fix: the Quick translate button never showed in the Languages box on a page's Translation view
- Fix: a failed backoffice API call now shows the error notification, instead of being treated as an empty result
- Fix: the `@jumoo/translate` npm package was missing most of its types in 18.3.2 and 18.4.0, so packages building against it failed with `TS2307`
- Fix: creating a job failed on SQL Server when the job's name was longer than 255 characters, which a long page name could cause. Job names are now cut to 255 characters when they're saved
- Fix: when translating a page and its children, the suggested job name lost the page's name. It's now "{page name} & Children"
- Fix: a licence within a month of expiry was replaced with a blank one when the renewal check found no new key. The existing licence is now kept
- Fix: saving Translation Manager's settings, licence, connector settings or translation sets needed the "Manage translations" permission. Anyone with access to the Settings section can now save them
- Update: the bundled connectors now need their latest v18 releases (Google 18.0.1, Microsoft 18.2.1, Xliff 18.0.2, Passthrough 18.0.1, DeepL 18.2.0, AI 18.4.1). Before, NuGet picked the lowest matching version, so sites kept getting older connectors

## 18.4.0 (`v18.4.0`)

Brings the fixes and new approval options from 17.9.4 and 17.10.0 to the v18 line. If you use a separate content tree for each language, translate culture-variant pages with nested blocks, or want more control over what happens when an approval fails, we recommend upgrading. This release moves to Jumoo.Processing 18.3, so if you also run uSync.Complete, update that to its latest v18 release at the same time. If you run a custom connector that approves translations itself, read the note about failed saves below before you upgrade.

- Fix: on sites with a separate content tree for each language, links in rich text and Multi URL Picker properties on a translated page kept pointing at the pages in the main site after approval. They now point at the matching page in the translated site ([#108](https://github.com/Jumoo/Jumoo.TranslationManager.Issues/issues/108))
- Fix: links to content in rich text are now updated on the translated site when the link is written in a slightly different form (an upper case id, or url encoded), matching how Umbraco itself reads them
- Fix: links are kept when a translator edits a value in Translation Manager's rich text editor, which now has link and unlink buttons
- Fix: a block containing a nested Block List that varies by language (or a rich text editor with blocks that varies by language), on a culture-variant page, wasn't fully translated. The items inside the nested list weren't sent for translation and were hidden in the translated language. They're now translated and shown like the rest of the block
- Fix: translating a block property that varies by language no longer leaves the original language's values in the translated page, where they could show up as untranslated text if the block's element type was later changed to not vary
- Fix: on a site upgraded from an older version, a property could be sent to translation twice, for example as two identical segments in an XLIFF file. Affected items correct themselves the next time they're updated ([#87](https://github.com/Jumoo/Jumoo.TranslationManager.Issues/issues/87))
- Fix: dates in the backoffice, such as in a job's list of items, were shown in UTC rather than your own time zone. They now show local time
- Fix: with background approval switched on, approving with "Approve in Background" ticked left the approval dialog blank. It now shows the progress and the results
- Fix: background translation tasks that fail or are cancelled now show the error, instead of "Processing in background" forever
- Fix: on a new install where another package publishes content as the site starts (for example a uSync import at startup), Translation Manager no longer logs database errors for each item
- Add: a "Save only (do not publish)" option under "Automatic approval" in a translation set's processing options. With it on, automatically approved translations are saved as drafts rather than published, so someone can check them before they go live
- Add: a `Translation:ContinueOnApprovalError` setting (in appsettings, off by default). With it on, approving a job skips any item that fails to save or publish, notes the reason in the job history, and carries on with the rest. The approval results then list the skipped items, so only those need approving again ([#81](https://github.com/Jumoo/Jumoo.TranslationManager.Issues/issues/81))
- Change: a save or publish that fails quietly - cancelled by a notification handler, the target's parent not being published in that language, or invalid content - now counts as a failed approval, with the reason in the job history, instead of the item being marked as approved when nothing was published. **If you run a custom connector that approves translations itself**, a failure that used to pass silently now stops the approval, unless `Translation:ContinueOnApprovalError` is on
- Change: the job's "approved" and "published" notifications and history entries now happen once every item on the job is approved, rather than for each page of a paged approval
- Add: on Umbraco 18.3 and later, a separator sits above Translation Manager's actions in the content actions menu
- Change: the link updater writes a debug log line for each link it updates, and says why when it leaves one unchanged, so link problems are easier to track down
- Update: Jumoo.Processing is now 18.3.0

## 18.3.2 (`v18.3.2`)

A bug-fix release, bringing the fixes from 17.9.2 and 17.9.3 to the v18 line. If you run a website-only (delivery) tier, publish translations on culture-variant pages that use blocks, use a custom connector, or run Translation Manager alongside uSync.Complete, we recommend upgrading.

- Fix: on a website-only boot (a site running without the Umbraco backoffice, common in load-balanced setups), several parts of Translation Manager (the link updater, the property copier, and Xliff file handling) still tried to register services that depend on the backoffice, and Umbraco's own health-check discovery found Translation Manager's health checks regardless of our own checks. Both are now skipped correctly, so a website-only site starts cleanly
- Fix: on a fresh install, approving and publishing a translation could fail with "You do not have publish permissions for one or more target node", even for an administrator, until the site was restarted. The new approval permissions now take effect straight away, on every server in a load-balanced setup
- Fix: after publishing a translation of a culture-variant page that contains a Block List (or a rich text editor with blocks), the default language could stay flagged as having unpublished changes. Translated block content is now saved exactly as Umbraco saves it on publish. One case remains: a rich text editor that doesn't vary by culture but contains blocks that do can still show pending changes, because of how Umbraco itself orders those values on publish
- Fix: a custom connector that imports translations directly, rather than through the backoffice, stopped saving them to Umbraco in 18.3.0. It works as it did before again, and the backoffice still won't let you approve pages that are waiting on a translation
- Fix: saving translation processing settings could fail with a 400 error ("unrecognized type discriminator id") when Translation Manager is installed alongside another Jumoo package, such as uSync.Complete, that uses a different version of the shared processing library. Existing settings carry on working unchanged
- Fix: the pending items list now shows the most recently updated items first, so an item you've just re-triggered moves back to the top rather than staying buried under newer ones ([#84](https://github.com/Jumoo/Jumoo.TranslationManager.Issues/issues/84))
- Fix: in a translation job, selecting every item on the current page is now a "Select page" button next to "Select All" and "Clear Selection", and "Select All" makes clear that it selects items on every page of the job
- Build: this package now ships with a matching, current version of its Xliff serialization component rather than an older one pulled in indirectly through a connector
- Build: the `@jumoo/translate` npm package (for developers building backoffice extensions) now comes from npmjs.org, and its version matches the NuGet package

## 18.3.1 (`v18.3.1`)

A performance fix for large multi-site, multi-culture installs.

- Fix: browsing the content tree in the backoffice could make the site progressively slower over the course of a day — sometimes badly enough to freeze the backoffice and lose editor work — on a site with a translation set spanning several sites and cultures. Each node loaded in the tree triggered a lookup whose response kept growing, because a duplicate site entry was being added to that set's cached data every time and never cleared. Fixed by comparing against the right culture when checking whether an entry already existed, and by making sure that kind of per-request lookup can no longer write back into the shared cache at all, regardless of what changes there in future

## 18.3.0 (`v18.3.0`)

A global Glossary for keeping terminology consistent across translations, granular permissions for Glossary and Translation Memory, and a round of reliability fixes.

- Add: Glossary — a global list of terminology you control per language pair, importable/exportable as CSV, so translations use your preferred wording instead of the connector's own choice
- Add: `jumoo-view-glossary` and `jumoo-view-translation-memory` permissions, so access to these areas can be granted independently of general backoffice access
- Fix: a partially-approved translation job could show the wrong status, or let a node be approved before it was actually ready
- Fix: jobs with nothing left to translate now show a normal "nothing to do" message instead of an error
- Fix: the create-job dialog now requires a connector to be selected before you can continue
- Fix: duplicate labels on the glossary on/off toggles
- Improve: translation requests now retry only on genuine transient network failures, reducing unnecessary retries

## 18.2.1 (`v18.2.1`)

Fixes carried forward from the v17 line: a first-install translation set guess, a connector auto-select fix, and a licence-check identification header.

- Fix: 18.2.0's build could pull in unused ASP.NET Core dependencies that broke installation on some sites; the build pipeline now pins an exact .NET SDK version and verifies its full dependency graph on every release, so this can't recur unnoticed
- Add: on a fresh install with no translation set configured yet, Translation Manager now guesses and selects a starter set automatically
- Fix: the create-job dialog now auto-selects the connector when a translation set has only one available, instead of leaving it unselected (fixes #94)
- Fix: licence check requests now identify themselves with a Translation Manager user agent header instead of .NET's default

## 18.2.0 (`v18.2.0`)

A bulk translation dashboard for the Content section, and access-level aware connector settings.

- Add: bulk translation dashboard in the Content section — pick a page tree and language, review what's pending, and send it all to translation in one go
- Improve: connector settings lookups now respect the current user's Settings-section access, so job creation only requests the detail it actually needs
- Fix: a manual job check failure now shows one clear error instead of a generic message

## 18.1.2 (`release/v18.1.2`)

Translation memory correctness fixes, a job-cancel crash guard, and a provider-selection validation fix.

- Fix: approved translation memory could silently revert to pending when shared source text was re-translated by another node, and editing a single value on a node incorrectly deleted memory for every other property on that node; approval is now monotonic and edit-invalidation only removes memory rows that no longer match the node's current source text
- Fix: guard against a `NullReferenceException` in `TranslationJobService.Cancel` and `MachineConnectorBase.SubmitInternal` when acting on a job whose `Nodes` collection isn't loaded; cancel now self-heals by reloading nodes from the database
- Fix: the choose-provider step could let job creation proceed before an async default-connector resolution finished, saving a job with no `providerKey` when a set has no default connector
- Fix: stop log flooding from benign no-set-match cases during node creation on invariant doctypes and culture-only saves
- Build: bump `Jumoo.TranslationManager.Microsoft` to 18.1.0, `Jumoo.TranslationManager.AI` to 18.1.1, and `Jumoo.Processing` to 18.1.0

## 18.1.1 (`release/v18.1.1`)

Fix a rich text property crash caused by empty markup round-tripping as `null`.

- Fix: an RTE property with empty markup (e.g. a block-only rich text value) could come back from translation as `{"markup": null, "blocks": ...}` instead of `{"markup": "", "blocks": ...}`, which made the node unopenable in the backoffice

## 18.1.0 (`release/v18.1.0`)

Translate in place, granular translation permissions, an editable rich-text HTML view, and set-level connector locking.

- Feat: "Translate in place" — translate a node's own content into another language with no configured Translation Set, overwriting it in place (works for both culture-varying and invariant doctypes); off by default behind a new `inPlaceTranslation` setting (fixes #95)
- Feat: split "publish" out of the existing translation-approve permission, so a translator can be given approve rights without also being able to publish the result back to the site (fixes #101)
- Fix: mutating job/node/set/memory/connector endpoints previously only required generic backoffice access — they now require the appropriate translation permission. **Behaviour change on upgrade:** a group holding only `jumoo-send-to-translation` can no longer archive, remove or reset jobs, or edit sets
- Feat: edit HTML (`htmlControl`) translation values with a Tiptap rich text editor instead of a raw-markup textarea
- Feat: "Lock connector" option on translation sets — a set's default connector is now a starting point rather than the only option; tick "Lock connector" to keep the old forced/read-only behaviour (existing sets default to locked, so behaviour is unchanged until someone opts out)
- Change: rework the settings page into a two-column layout, rename "Translate on save" to "Pending Translations", and surface the translate-in-place toggle
- Fix: approved node memories were incorrectly deleted in some cases
- Build: bump the Xliff connector dependency to 18.0.1; other bundled connectors remain at 18.0.0

## 18.0.1 (`release/v18.0.1`)

Fix a duplicate custom-element registration that could appear after upgrading, caused by the backoffice client being loaded twice from browser cache.

- Fix: align the `@jumoo/translate` import-map entry with the versioned backoffice entrypoint URL, so a stale cached copy can no longer load alongside the fresh build and register custom elements twice (e.g. `jumoo-tm-settings-connector-menu has already been used with this registry`)

## 18.0.0 (`release/v18.0.0`)

Umbraco v18 release, adding support for translating Library elements (`IElement` / `IElementContainer`).
