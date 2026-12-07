FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    xfce4 \
    xfce4-goodies \
    xfce4-terminal \
    thunar \
    tigervnc-standalone-server \
    tigervnc-common \
    novnc \
    websockify \
    dbus-x11 \
    x11-xserver-utils \
    xfonts-base \
    sudo \
    curl \
    nano \
    ca-certificates \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

RUN useradd -m -s /bin/bash vscode \
    && echo "vscode ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers

USER vscode
WORKDIR /home/vscode

RUN mkdir -p /home/vscode/.vnc

RUN printf 'vscode\nvscode\nn\n' | vncpasswd \
    && chmod 600 /home/vscode/.vnc/passwd

RUN printf '#!/bin/sh\nunset SESSION_MANAGER\nunset DBUS_SESSION_BUS_ADDRESS\nexec startxfce4\n' \
    > /home/vscode/.vnc/xstartup \
    && chmod +x /home/vscode/.vnc/xstartup

USER root

COPY .devcontainer/start-desktop.sh /usr/local/bin/start-desktop.sh

RUN chmod +x /usr/local/bin/start-desktop.sh

ENV DISPLAY=:1
ENV VNC_RESOLUTION=1440x900

EXPOSE 6080

USER vscode

CMD ["/usr/local/bin/start-desktop.sh"]
