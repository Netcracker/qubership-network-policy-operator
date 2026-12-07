FROM ghcr.io/netcracker/qubership-docker-kubectl:0.0.12@sha256:a6c448cde49716a4376dfe77b304271a1ea4d82d8396e4b36ce6138bd4b248ac

LABEL maintainer=""

USER 0

RUN set -x \
        && apk add --update --upgrade --no-cache openssl envsubst 

USER 1001
