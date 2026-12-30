# Pelican image for a TinyIce radio station (TinyIce, Apache 2.0).
# The official TinyIce image, pinned, with Pelican's way of starting: Wings
# mounts the server's folder at /home/container, runs the container as its own
# user, and puts the egg's startup line in STARTUP.
ARG TINYICE_VERSION=v2.12.3
FROM ghcr.io/datanoisetv/tinyice:${TINYICE_VERSION}

USER root
# jq writes the config, htpasswd (apache2-utils) hashes the passwords.
# TinyIce keeps its listener location database (the panel's audience map) in a
# fixed place, which is read-only under Wings: point it into the server's folder.
RUN apk add --no-cache bash jq apache2-utils \
    && rm -rf /var/lib/tinyice \
    && ln -s /home/container/.tinyice /var/lib/tinyice
COPY --chmod=755 entrypoint /usr/local/bin/radio-entrypoint
COPY --chmod=755 radio-start /usr/local/bin/radio-start
ENV USER=container HOME=/home/container
WORKDIR /home/container
# Wings sets its own user; this one is for running the image by hand.
USER 10001
ENTRYPOINT ["/usr/local/bin/radio-entrypoint"]
CMD []
