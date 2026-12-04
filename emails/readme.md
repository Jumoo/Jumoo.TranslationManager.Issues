# Email templates

Copies of the templates Translation Manager can use for its notification emails, one per
stage of a translation job: `pending.html`, `submitted.html`, `received.html` and
`approved.html`.

To change an email, copy the file into one of these folders on your site, under the site's
root or under `wwwroot`, and edit it:

- `translations/emails/`
- `emails/`

If there's no file for a stage, Translation Manager uses its own built-in template.

Values in braces, such as `{jobname}`, `{source}`, `{target}`, `{status}` and
`{serverName}`, are filled in when the email is sent.
