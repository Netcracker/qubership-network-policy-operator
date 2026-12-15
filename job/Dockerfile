FROM ghcr.io/netcracker/qubership-docker-kubectl:0.0.13@sha256:d0f4865e0313da06c89517b0e47f6e1c24aa6c183818c1cc669aa64d41e76bad

LABEL maintainer=""

USER 0

RUN set -x \
        && apk add --update --upgrade --no-cache openssl envsubst 

USER 1001
