# FTP Deploy

Use this project with a captive FTP account for the `soulclinic.peterestela.com` subdomain.

## Local variables

Copy [.env.example](/Users/maykacenteno/Development/SOULCLINIC/.env.example) to `.env.local` and fill in:

- `FTP_HOST`
- `FTP_PORT`
- `FTP_USER`
- `FTP_PASSWORD`
- `FTP_SECURE`
- `FTP_REMOTE_DIR`
- `SITE_URL`

## Expected values

- `FTP_USER`: the captive account user, for example `soulclinic`
- `FTP_REMOTE_DIR`: the real document root on the server, not the public URL
- `SITE_URL`: the public URL you will open in the browser, for example `https://soulclinic.peterestela.com`

## Notes

- Do not commit `.env.local`.
- Keep the remote directory aligned with the subdomain root shown by cPanel or your hosting panel.
- For static deploys, `index.html` is the entry file.
