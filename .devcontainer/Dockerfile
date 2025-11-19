FROM mcr.microsoft.com/devcontainers/base:ubuntu-24.04


# Install Terragrunt (optional)
RUN apt-get update && apt-get install -y wget unzip && \
    wget -O /usr/local/bin/terragrunt https://github.com/gruntwork-io/terragrunt/releases/latest/download/terragrunt_linux_amd64 && \
    chmod +x /usr/local/bin/terragrunt
