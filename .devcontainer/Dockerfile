FROM node:22-bookworm-slim AS node
RUN npm install --global @openai/codex && codex --version

FROM rocker/r-ver:4.6.2

RUN apt-get update && apt-get install -y --no-install-recommends \
    curl git openssh-client python3 wget \
    libcurl4-openssl-dev libfontconfig1-dev libfreetype6-dev \
    libfribidi-dev libharfbuzz-dev libjpeg-dev libpng-dev \
    libssl-dev libtiff-dev libuv1-dev libxml2-dev \
    && /rocker_scripts/install_quarto.sh 1.8.25 \
    && useradd --create-home --shell /bin/bash vscode

COPY --from=node /usr/local/ /usr/local/
USER vscode
