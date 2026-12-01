FROM mcr.microsoft.com/devcontainers/python:1-3.13-bookworm

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        libgl1 \
        libglu1-mesa \
        libxcursor1 \
        libxfixes3 \
        libxinerama1 \
    && rm -rf /var/lib/apt/lists/*
