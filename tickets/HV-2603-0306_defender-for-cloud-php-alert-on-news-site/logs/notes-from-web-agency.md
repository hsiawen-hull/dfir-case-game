# Notes from the web agency (Lanternwick Digital), as received

From: support@lanternwick-digital.example, replying to the service desk on 2026-03-11

- We host and maintain `news.harborview.example` for Harborview on Azure App Service (`app-hv-news-prod`, Linux, PHP), behind Front Door
  (`afd-hv-public`). Database is `mysql-hv-news-prod`. Our office IP is `198.18.20.34`; our deploy pipeline uses the
  service principal `sp-lanternwick-deploy`.
- **Tuesday 10 March, about 10:10 Pacific**, we ran routine plugin updates from wp-admin (user `lanternwick_ops`):
  Keelson Member Directory, Brightline SEO and Tidepool Cache. Keelson runs a small database migration on update.
  We did **not** update Tidewell Event Forms: it is pinned because the events team's flyer template is customised.
- **Tuesday about 3:05 pm Pacific** we swapped the staging slot into production (theme tweaks for the spring
  calendar). That restarts the app.
- The Front Door WAF policy is in **Detection** mode while we tune false positives; our own plugin updates kept
  tripping it. The xmlrpc / wp-login noise in the WAF log is normal for any WordPress site.
- The IP in the Defender alert (`198.18.163.15`) is not one of ours.
- PHP can't run from `wp-content/uploads` on this setup, so we think the alert is a false positive from a flyer
  someone uploaded. We have not created any WordPress users this month and have not changed anything since the swap.
- WordPress admins we know of: `hvn-webadmin` (Harborview web lead), `lanternwick_ops` (us), and the comms editors.
