FROM ubuntu:24.04

# Avoid interactive prompts during package installation
ENV DEBIAN_FRONTEND=noninteractive

# Create non-root user with sudo access
RUN useradd -m -s /bin/bash opencode && \
	usermod -aG sudo opencode && \
	echo "opencode ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers

# Install system dependencies and Python
RUN apt-get update && apt-get install -y \
	curl \
	ca-certificates \
	gnupg \
	git \
	python3 \
	python3-pip \
	python3-venv \
	&& rm -rf /var/lib/apt/lists/*

# Install Node.js 24.x from NodeSource
RUN mkdir -p /etc/apt/keyrings \
	&& curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg \
	&& echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_24.x nodistro main" | tee /etc/apt/sources.list.d/nodesource.list \
	&& apt-get update \
	&& apt-get install -y nodejs \
	&& rm -rf /var/lib/apt/lists/*

# Install OpenCode globally
RUN npm install -g opencode-ai

# Expose the configurable port
EXPOSE 4096

# Healthcheck
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
	CMD curl -f http://localhost:4096/health || exit 1

# Switch to non-root user
USER opencode

# Create app directory
WORKDIR /home/opencode

# Run OpenCode web server
CMD ["opencode", "web", "--port", "4096", "--hostname", "0.0.0.0"]
