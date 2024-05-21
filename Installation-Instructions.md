# Wiki Races Installation

Wiki Races is intended to be run on a Linux system.
It has been proven to work on Ubuntu Server 20.04.2 and 22.04.1, as well as Fedora 37 and 40.

A reverse proxy is also recommended, as the default configuration is to start on port 8443.

## Installing Wiki Races with Docker (Recommended)

First, [Install Docker](<https://docs.docker.com/engine/install/>).

Then, run the server:
```
# to build for the first time
docker compose up
# to detach output for deployment on server
docker compose up -d
# to rebuild after making chainges
docker compose build && docker compose up
# to shut down
docker compose down
```

For other installation options, see the guide in the Wiki.

## Running Wiki Races

## For Development

If you're developing this application locally, and you want to restart the server any time you make edits to a file, then you should use:
```bash
npm run-script dev-run
```

Overall, take a look through `package.json` and see if any of the scripts there seem useful to you.

## In Production
Run `npm install` in the project directory to install the dependencies.

Run `npm run-script test` to run the test suites.

Run `npm run-script run` to host the site for testing.

On the actual server, use pm2 to start the server with `npm run-script prod-run`

---

## Example Apache configuration.
```
<VirtualHost *:80>
        ServerName wiki-races.interalliance.org

        ServerAdmin webmaster@localhost
        ProxyPass / http://localhost:8443/
        ProxyPassReverse / http://localhost
        # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
        # error, crit, alert, emerg.
        # It is also possible to configure the loglevel for particular
        # modules, e.g.
        #LogLevel info ssl:warn

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

        # For most configuration files from conf-available/, which are
        # enabled or disabled at a global level, it is possible to
        # include a line for only one particular virtual host. For example the
        # following line enables the CGI configuration for this host only
        # after it has been globally disabled with "a2disconf".
        #Include conf-available/serve-cgi-bin.conf
</VirtualHost>

# vim: syntax=apache ts=4 sw=4 sts=4 sr noet
```
