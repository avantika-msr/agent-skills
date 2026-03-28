# Prerequisites Installation Reference

Platform-specific instructions for installing common development prerequisites.
The agent should check if each tool is already installed before attempting installation.

## Table of Contents
1. [Homebrew (macOS)](#homebrew)
2. [Git](#git)
3. [GitHub CLI](#github-cli)
4. [Node.js Version Managers](#nodejs-version-managers)
5. [Node.js Package Managers](#nodejs-package-managers)
6. [Python](#python)
7. [Ruby](#ruby)
8. [Go](#go)
9. [Rust](#rust)
10. [Java](#java)
11. [Docker](#docker)
12. [Google Cloud CLI](#google-cloud-cli)
13. [AWS CLI](#aws-cli)
14. [Databases](#databases)

---

## Homebrew

**Check:** `brew --version`

**Install (macOS/Linux):**
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
After install on Apple Silicon, add to path:
```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

---

## Git

**Check:** `git --version`

**macOS:** Comes with Xcode Command Line Tools. Install if missing:
```bash
xcode-select --install
```

**Ubuntu/Debian:**
```bash
sudo apt-get update && sudo apt-get install -y git
```

---

## GitHub CLI

**Check:** `gh --version`

**macOS:**
```bash
brew install gh
```

**Ubuntu/Debian:**
```bash
(type -p wget >/dev/null || (sudo apt update && sudo apt-get install wget -y)) \
  && sudo mkdir -p -m 755 /etc/apt/keyrings \
  && wget -qO- https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null \
  && sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
  && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
  && sudo apt update \
  && sudo apt install gh -y
```

**Authentication:**
```bash
gh auth login
```
This opens a browser for OAuth. The user must complete this step manually.

---

## Node.js Version Managers

Prefer Volta over nvm for new setups — it's faster, handles package managers, and requires less configuration.

### Volta (recommended)

**Check:** `volta --version`

**Install (macOS/Linux):**
```bash
curl https://get.volta.sh | bash
```
Then restart shell or source profile.

**Pin a Node version (reads .node-version, .nvmrc, or package.json):**
```bash
volta install node@<version>
```

**Install Yarn via Volta:**
```bash
volta install yarn
```

### nvm (alternative)

**Check:** `nvm --version`

**Install:**
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```
Then restart shell or `source ~/.bashrc`.

**Use a specific version:**
```bash
nvm install <version>
nvm use <version>
```
If `.nvmrc` exists: `nvm install && nvm use`

---

## Node.js Package Managers

### Yarn (v1 Classic)

**Check:** `yarn --version` (should show 1.x)

**Install via Volta:** `volta install yarn@1`
**Install via npm:** `npm install -g yarn`
**Install via Homebrew:** `brew install yarn`

### Yarn (Berry / v2+)

Projects using Yarn Berry will have a `.yarnrc.yml` file and possibly a `.yarn/` directory.

**Enable:** `corepack enable` (requires Node 16.10+)
**Set version:** `yarn set version berry`

### pnpm

**Check:** `pnpm --version`

**Install via Volta:** `volta install pnpm`
**Install via npm:** `npm install -g pnpm`
**Install via Homebrew:** `brew install pnpm`

---

## Python

### pyenv (recommended)

**Check:** `pyenv --version`

**Install (macOS):**
```bash
brew install pyenv
echo 'eval "$(pyenv init -)"' >> ~/.zshrc
source ~/.zshrc
```

**Install (Ubuntu):**
```bash
sudo apt-get update
sudo apt-get install -y make build-essential libssl-dev zlib1g-dev \
  libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm \
  libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev \
  libffi-dev liblzma-dev
curl https://pyenv.run | bash
```

**Install a Python version:**
```bash
pyenv install <version>
pyenv local <version>   # or pyenv global <version>
```

### Poetry

**Check:** `poetry --version`

**Install:**
```bash
curl -sSL https://install.python-poetry.org | python3 -
```

### Pipenv

**Check:** `pipenv --version`

**Install:** `pip install --user pipenv`

---

## Ruby

### rbenv (recommended)

**Check:** `rbenv --version`

**Install (macOS):**
```bash
brew install rbenv ruby-build
echo 'eval "$(rbenv init -)"' >> ~/.zshrc
source ~/.zshrc
```

**Install a Ruby version:**
```bash
rbenv install <version>
rbenv local <version>
```

---

## Go

**Check:** `go version`

**macOS:** `brew install go`

**Ubuntu:**
```bash
sudo apt-get update && sudo apt-get install -y golang
```

Or install a specific version from https://go.dev/dl/

---

## Rust

**Check:** `rustc --version`

**Install (all platforms):**
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

---

## Java

**Check:** `java -version`

### SDKMAN (recommended)

**Install SDKMAN:**
```bash
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
```

**Install Java:**
```bash
sdk install java <version>
```

### Homebrew (macOS)
```bash
brew install openjdk
```

---

## Docker

**Check:** `docker --version` and `docker compose version`

**macOS:** Install Docker Desktop from https://www.docker.com/products/docker-desktop/
The agent cannot install Docker Desktop itself — tell the user to download and install it.

**Ubuntu:**
```bash
sudo apt-get update
sudo apt-get install -y docker.io docker-compose-plugin
sudo systemctl start docker
sudo usermod -aG docker $USER
```
User needs to log out and back in for group changes to take effect.

**Verify Docker is running:**
```bash
docker info
```

---

## Google Cloud CLI

Only for local development — NEVER run production commands.

**Check:** `gcloud --version`

**macOS:** `brew install --cask google-cloud-sdk`

**Ubuntu:**
```bash
echo "deb [signed-by=/usr/share/keyrings/cloud.google.asc] https://packages.cloud.google.com/apt cloud-sdk main" | \
  sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | \
  sudo tee /usr/share/keyrings/cloud.google.asc
sudo apt-get update && sudo apt-get install google-cloud-cli
```

**Auth (requires browser — user must interact):**
```bash
gcloud auth login
gcloud auth application-default login
```

**Set project (local dev only):**
```bash
gcloud config set project <dev-project-id>
```

SAFETY: Never run `gcloud app deploy`, `gcloud run deploy`, or any command that pushes to production.

---

## AWS CLI

**Check:** `aws --version`

**macOS:** `brew install awscli`

**Ubuntu:**
```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

**Configure (requires credentials — user must provide):**
```bash
aws configure
```

---

## Databases

### PostgreSQL

**Check:** `psql --version`

**macOS:** `brew install postgresql@16 && brew services start postgresql@16`

**Via Docker (preferred for isolation):**
```bash
docker run -d --name postgres-dev -p 5432:5432 -e POSTGRES_PASSWORD=dev postgres:16
```

### MySQL

**macOS:** `brew install mysql && brew services start mysql`

**Via Docker:**
```bash
docker run -d --name mysql-dev -p 3306:3306 -e MYSQL_ROOT_PASSWORD=dev mysql:8
```

### Redis

**Check:** `redis-cli --version`

**macOS:** `brew install redis && brew services start redis`

**Via Docker:**
```bash
docker run -d --name redis-dev -p 6379:6379 redis:7
```

### MongoDB

**macOS:** `brew tap mongodb/brew && brew install mongodb-community && brew services start mongodb-community`

**Via Docker:**
```bash
docker run -d --name mongo-dev -p 27017:27017 mongo:7
```
