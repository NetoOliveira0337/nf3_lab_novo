FROM mcr.microsoft.com/devcontainers/python:1-3.12-bookworm

RUN for f in /etc/apt/sources.list.d/*; do \
      if [ -f "$f" ] && grep -q 'dl.yarnpkg.com' "$f"; then \
        rm -f "$f"; \
      fi; \
    done
