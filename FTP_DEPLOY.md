# FTP Deploy

Use this project with a captive FTP account for the `medicinaesteticaintegral.peterestela.com` subdomain.

## Final values used

- `FTP_HOST`: `ftp.llcparaextranjeros.com`
- `FTP_USERNAME`: `sagrxtar@medicinaesteticaintegral.peterestela.com`
- `FTP_PORT`: `21`
- `FTP_SECURE`: `false`
- `FTP_REMOTE_DIR`: `/` for the captive FTP account. The account home is `/home/sagrxtar/medicinaesteticaintegral.peterestela.com`.
- `SITE_URL`: `https://medicinaesteticaintegral.peterestela.com`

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

- `FTP_USER`: the captive account user, for example `sagrxtar@medicinaesteticaintegral.peterestela.com`
- `FTP_REMOTE_DIR`: the real document root on the server, not the public URL
- `SITE_URL`: the public URL you will open in the browser, for example `https://medicinaesteticaintegral.peterestela.com`

## Notes

- Do not commit `.env.local`.
- Keep the remote directory aligned with the subdomain root shown by cPanel or your hosting panel.
- For static deploys, `index.html` is the entry file.
- Do not confuse this FTP flow with Netlify. Netlify was only a copy for preview/testing.
- Do not confuse this deploy target with `lifepluspacks.vitallinkplus.com`. That site needs a separate deploy to the specific `Life Plus Packs` folder/directory on the hosting account.
