# Use a lightweight, official Ubuntu base image
FROM mcr.microsoft.com/devcontainers/base:noble

# This Dockerfile's base image has a non-root user with sudo access. Use the "remoteUser"
# property in devcontainer.json to use it. On Linux, the container user's GID/UIDs
# will be updated to match your local UID/GID when using the image or dockerFile.
# See https://aka.ms/vscode-remote/containers/non-root-user for details.
ARG USERNAME=vscode

# Install LÖVE and any other dependencies we need
RUN apt-get update && export DEBIAN_FRONTEND=noninteractive \
    && apt-get -y install --no-install-recommends love lua5.3 libffi-dev libsdl2-dev