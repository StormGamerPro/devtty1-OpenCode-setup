FROM archlinux:latest

RUN groupadd -g 1000 devtty1 && \
    useradd -m -u 1000 -g 1000 -s /bin/bash devtty1 && \
    mkdir /home/devtty1/.config && chown -R devtty1 /home/devtty1/.config

ENV HOME=/home/devtty1

RUN  pacman -Syu --noconfirm opencode npm git curl wget python base-devel nodejs \
     cmake gcc ninja make pkgconf ca-certificates jq ripgrep grep fd nano tree less zip unzip \
     file which procps-ng iproute2 chromium && \
     pacman -Scc --noconfirm

USER 1000:1000

WORKDIR /project

CMD ["opencode", "serve", "--hostname", "0.0.0.0", "--port", "4096"]
