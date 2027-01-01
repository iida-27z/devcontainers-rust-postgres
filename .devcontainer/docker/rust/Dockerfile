FROM rust:1.101.0-slim-trixie

RUN rustup component add rustfmt \
    && rustup component add clippy \
    && rustup component add rust-src

RUN apt-get update && apt-get install -y --no-install-recommends git gh curl jq lld clang sudo postgresql-client \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

ARG USERNAME=dev
ARG USER_UID=1000
ARG USER_GID=1000
RUN if id -u ${USER_UID} >/dev/null 2>&1; then userdel -r $(id -nu ${USER_UID}); fi && \
    if getent group ${USER_GID} >/dev/null 2>&1; then groupdel ${USER_GID}; fi && \
    groupadd --gid ${USER_GID} ${USERNAME} && \
    useradd --uid ${USER_UID} --gid ${USER_GID} --create-home --shell /bin/bash ${USERNAME} && \
    echo "${USERNAME} ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/${USERNAME} && \
    chmod 0440 /etc/sudoers.d/${USERNAME}

USER ${USERNAME}
WORKDIR /workspace
