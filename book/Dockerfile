
# Pinned by digest. This is the image that the "latest" tag pointed to on 2026-12-13
# (built 2020-02-18). Check for updates now and then, and change the digest on purpose.
FROM readthedocs/build:latest@sha256:3bc8a04cafd51ca7520b1c0c4b002f6aaac52695fa4d9f69c3ee92fac689678c
# https://hub.docker.com/r/readthedocs/build/dockerfile
# texlive, python2, python3, miniconda2, miniconda3

ARG uid=1000
ARG user="app"
ARG home="/home/${user}"

USER root
RUN useradd ${user} -d ${home} -s /usr/bin/bash -u ${uid} -m
RUN apt-get install -y hevea && rm -rf /var/lib/apt/lists/*

USER ${uid}
VOLUME ${home}
CMD ["/bin/bash"]
