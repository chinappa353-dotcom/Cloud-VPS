
FROM mcr.microsoft.com/devcontainers/base:ubuntu

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    xfce4 \
    xfce4-goodies \
    tigervnc-standalone-server \
    tigervnc-common \
    novnc \
    websockify \
    dbus-x11 \
    xterm \
    firefox \
    sudo \
    && apt-get clean

ENV DISPLAY=:1
ENV VNC_RESOLUTION=1440x900x24

EXPOSE 6080 5901
