# Troubleshooting and Common Questions

**I get an error that a feature requires login.** Filtering on genomic variants and retrieving participant-level data are not available with a public access key. Log in to the **API** page, copy your personal access token, and connect using `BDC_AUTHORIZED`.

**My code stopped working after I refreshed my token.** Refreshing creates a new token and deactivates the old one. Replace the contents of your token file with the new token everywhere you use it.

**I get an error when connecting to PIC-SURE.** Connection errors are often caused by an outdated version of the `picsure` package. Upgrade to the latest version and try again:

* **Python:** run `pip install --upgrade picsure`, then restart your notebook kernel.
* **R:** run `devtools::install_github("hms-dbmi/pic-sure-r-adapter-hpds", force=T)`, then restart your R session.

Versions of the Python and R API released before June 2026 are no longer supported. If you still see an error after upgrading, check that your credential is current and that you are using the connection option that matches it (`BDC_AUTHORIZED` for a personal access token, `BDC_OPEN` for a public access key).

**The examples won't run on Seven Bridges.** Make sure your project has network access enabled under the project's **Settings** tab.
