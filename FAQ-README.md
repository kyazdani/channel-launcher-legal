# Frequently Asked Questions

The website's searchable [FAQ page](https://channellauncher.tv/faq.html) uses a public snapshot of the apps' FAQ. To preview it locally, run `python3 -m http.server 8765 --bind 127.0.0.1` from this repository and open `http://127.0.0.1:8765/faq.html`.

The source of truth is the **default JSON value** of `channel_launcher_faq` in the `channel-launcher` app project's Firebase Remote Config. Do not use conditional values if the site and apps should match. To refresh the snapshot manually, use a read-only Remote Config identity with Google Cloud application default credentials, then run:

```sh
node scripts/update-faq.mjs channel-launcher
```

The exporter uses the [Remote Config read endpoint](https://firebase.google.com/docs/reference/remote-config/rest/v1/projects/getRemoteConfig). It validates the value and writes only the public FAQ, never the full template or any credentials. Run it before deploying the static site, or add it to the site's build using a read-only CI identity. The static site does not contact Firebase from visitors' browsers. Until a new export is deployed, visitors see the previous snapshot.
