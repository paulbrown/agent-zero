# Minimal Debian base image for the dev container.
FROM debian:stable-slim

ARG DEBIAN_FRONTEND=noninteractive

# Install the system packages required to run the pi coding agent.
RUN apt-get update && \
    apt-get upgrade -y && \
    apt-get install -y --no-install-recommends git curl nodejs npm ca-certificates && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Create a dedicated non-root user for interactive development.
RUN groupadd -g 10001 agents && \
    useradd -u 10001 -g agents -m -s /bin/bash agent

# Prepare the workspace and ensure the agent user owns it.
RUN mkdir -p /app && chown -R agent:agents /app
WORKDIR /app

USER agent
ENV HOME=/home/agent
# Keep global npm packages in the user's home directory instead of system paths.
ENV NPM_CONFIG_PREFIX=$HOME/.npm-global
ENV PATH=$PATH:$HOME/.npm-global/bin

# Install the pi CLI used by the devcontainer terminal profile.
RUN npm install -g @earendil-works/pi-coding-agent

CMD ["bash"]