FROM factalinc/postgres:15.17-trixie

ENV POSTGIS_MAJOR=3

## 3.7.0, repackage 1, pgdg for debian 13, +1.
## override with --build-arg POSTGIS_VERSION=<version>
## list available versions with: apt-cache madison postgresql-$PG_MAJOR-postgis-$POSTGIS_MAJOR
ARG POSTGIS_VERSION=3.7.0+dfsg-1.pgdg13+1
ENV POSTGIS_VERSION=$POSTGIS_VERSION

RUN apt-get update && apt-get install -y \
	"postgresql-$PG_MAJOR-postgis-$POSTGIS_MAJOR=$POSTGIS_VERSION" \
	"postgresql-$PG_MAJOR-postgis-$POSTGIS_MAJOR-scripts=$POSTGIS_VERSION"
