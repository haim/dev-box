FROM debian:13-slim

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      ca-certificates curl git openssh-client gnupg procps unzip libatomic1 \
 && install -dm 755 /etc/apt/keyrings \
 && curl -fsS https://mise.jdx.dev/gpg-key.pub -o /etc/apt/keyrings/mise-archive-keyring.asc \
 && echo "deb [signed-by=/etc/apt/keyrings/mise-archive-keyring.asc] https://mise.jdx.dev/deb stable main" \
      > /etc/apt/sources.list.d/mise.list \
 && apt-get update \
 && apt-get install -y --no-install-recommends mise \
 && rm -rf /var/lib/apt/lists/*

ENV MISE_USE_VERSIONS_HOST=false
ENV MISE_USE_VERSIONS_HOST_TRACK=false
ENV MISE_PARANOID=1
ENV MISE_DATA_DIR=/mise
ENV PATH=/mise/shims:$PATH

RUN useradd -m -s /bin/bash dev \
 && install -d -o dev -g dev /work /mise \
 && echo 'eval "$(mise activate bash)"' >> /home/dev/.bashrc

USER dev
WORKDIR /work
