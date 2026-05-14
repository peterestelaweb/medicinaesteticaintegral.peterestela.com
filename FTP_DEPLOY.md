# FTP Deploy

Use this project with a captive FTP account for the `soulclinic.peterestela.com` subdomain.

## Final values used

- `FTP_HOST`: `ftp.llcparaextranjeros.com`
- `FTP_USERNAME`: `soulclinic@peterestela.com`
- `FTP_PORT`: `21`
- `FTP_SECURE`: `false`
- `FTP_REMOTE_DIR`: the document root of the `soulclinic.peterestela.com` subdomain on the server
- `SITE_URL`: `https://soulclinic.peterestela.com`

## What we validated

- The FTP account connects with the captive user above.
- The web root is the subdomain root, not the public URL string.
- `index.html` is the entry file.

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

- `FTP_USER`: the captive account user, for example `soulclinic@peterestela.com`
- `FTP_REMOTE_DIR`: the real document root on the server, not the public URL
- `SITE_URL`: the public URL you will open in the browser, for example `https://soulclinic.peterestela.com`

## Notes

- Do not commit `.env.local`.
- Keep the remote directory aligned with the subdomain root shown by cPanel or your hosting panel.
- For static deploys, `index.html` is the entry file.
- Do not confuse this FTP flow with Netlify. Netlify was only a copy for preview/testing.
