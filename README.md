# Apache Solr for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Apache Solr](https://github.com/apache/solr)
— a search platform with an admin UI and HTTP APIs
for indexing and querying documents — for
TerraMaster NAS devices running TOS 7.0+.

Single standalone container (no SolrCloud or
external ZooKeeper), no external database. Packaged
from the official Apache Solr container image,
`solr:10.1.0`. Cores, indexes and configuration are
stored in the TOS data folder, and the bundled
`_default` configset is copied there on first start.

## License

Apache Solr is licensed under the **Apache License
2.0**; see `upstream-LICENSE.txt`.

## First run

Open the app from the TOS desktop. There is no login
by default and the connection is unencrypted HTTP, so
anyone who can reach the port can index, query and
delete documents. Use it only on a trusted LAN, never
expose it to the internet. The first download is
about 380 MB.

## Package contents

The submitted package
(`solr-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`, `solr-fe2131art.lang`
and `solr-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both packages
deterministically; the resulting sha256 values match
the submitted release assets.

## Links

- Upstream: https://github.com/apache/solr
- Official site: https://solr.apache.org/guide/

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-solr#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
