# wspr-live-cache Dockerfile
#
# Copyright (C) 2026 Open HamClock Backend (OHB) Contributors
# License: GNU Affero General Public License v3.0 (AGPLv3)
# See LICENSE or <https://www.gnu.org/licenses/agpl-3.0.html>
#
FROM debian:13-slim

WORKDIR /app

COPY docker/package-list.txt /app/
RUN apt update && \
    apt upgrade -y && \
    apt install -y --no-install-recommends $(grep -v '^#' /app/package-list.txt) && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

RUN groupadd --gid 1002 wspr && \
    useradd  --uid 1002 --gid wspr --no-create-home --shell /sbin/nologin wspr

ARG GIT_VERSION

COPY wspr_live_cache /app/wspr_live_cache
RUN mkdir -p /data && \
    chown wspr:wspr /data && \
    echo $GIT_VERSION > /app/git.version

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

USER wspr

EXPOSE 5001
VOLUME ["/data"]

HEALTHCHECK --interval=60s --timeout=10s --start-period=15s --retries=3 \
    CMD python3 -c "import urllib.request; urllib.request.urlopen('http://localhost:5001/healthz').read()" || exit 1

CMD ["python3", "-m", "wspr_live_cache"]
