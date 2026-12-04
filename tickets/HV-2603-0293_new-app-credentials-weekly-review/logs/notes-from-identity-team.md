# Notes from the identity team (as received)

- `HR-Sync Connector` secrets rotate every quarter by automation (`IdM Credential Rotation`), see the change calendar.
  The automation runs from the directory sync server and authenticates with a certificate.
- `Legacy Mailbox Archiver` was set up by a contractor for the 2023 mailbox migration. Its Mail.Read
  application permission was admin-consented back then. We are not sure who owns it now.
- `lucian.thornbury@harborview.example` holds Application Administrator and makes app registration changes regularly. They are out
  until Monday 03-16 and haven't answered our message yet.
- The Microsoft Graph activity log was switched on as part of the logging project (CHG-2603-017). Nothing
  from before that is in Sentinel.
- Mailbox audit for application access: we checked, and it isn't available on our current audit settings.
- No credentials have been removed or changed since the review flagged these two.
