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
