# Common Setup Errors and Fixes

A catalog of frequently encountered errors during local dev setup, organized by category.
For each error: the symptom, the cause, and the autonomous fix to attempt.

## Table of Contents
1. [Git / GitHub Errors](#git--github-errors)
2. [Node.js / npm / Yarn Errors](#nodejs--npm--yarn-errors)
3. [Python Errors](#python-errors)
4. [Docker Errors](#docker-errors)
5. [Port Conflicts](#port-conflicts)
6. [Permission Errors](#permission-errors)
7. [Database Errors](#database-errors)
8. [Environment / Config Errors](#environment--config-errors)
9. [Platform-Specific (macOS)](#platform-specific-macos)
10. [Platform-Specific (Linux)](#platform-specific-linux)

---

## Git / GitHub Errors

### "Repository not found" or 403 on clone

**Symptom:** `fatal: repository 'https://github.com/org/repo.git/' not found`
**Cause:** User doesn't have access, or repo name is wrong.
**Fix:**
1. Verify the repo name: `gh search repos "repo-name" --json fullName --limit 5`
2. Check auth: `gh auth status`
3. If authenticated but still 403 → user needs repo access. **Stop and tell the user.**

### "Permission denied (publickey)"

**Symptom:** `git@github.com: Permission denied (publickey).`
**Cause:** SSH key not set up or not added to GitHub.
**Fix:** Switch to HTTPS cloning:
```bash
gh repo clone org/repo-name  # gh uses HTTPS by default
```
If the user specifically needs SSH, they'll need to set up SSH keys — this requires user action.

### "Filename too long" (Windows / WSL)

**Symptom:** `error: unable to create file <path>: Filename too long`
**Fix:**
```bash
git config --system core.longpaths true
```

---

## Node.js / npm / Yarn Errors

### "node: command not found"

**Cause:** Node.js not installed or not in PATH.
**Fix:** Install via Volta or nvm (see prerequisites.md).

### Wrong Node version

**Symptom:** Errors like `SyntaxError: Unexpected token ??=` or engine compatibility warnings.
**Fix:**
1. Check required version: `cat .nvmrc || cat .node-version || grep '"node"' package.json`
2. Install it: `volta install node@<version>` or `nvm install <version>`

### "EACCES: permission denied" on npm install

**Symptom:** `npm ERR! Error: EACCES: permission denied, mkdir '/usr/local/lib/node_modules'`
**Fix:** Never use `sudo npm`. Instead, fix npm's directory:
```bash
mkdir -p ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```
Or better: use Volta which handles this automatically.

### "ERESOLVE unable to resolve dependency tree"

**Symptom:** Peer dependency conflicts during `npm install`.
**Fix (try in order):**
1. `npm install --legacy-peer-deps`
2. If that fails: `npm install --force`
3. Check if the project uses a specific npm version: `cat package.json | grep '"npm"'`

### "node-gyp" build errors

**Symptom:** `gyp ERR! build error` — native addon compilation failed.
**Fix (macOS):**
```bash
xcode-select --install
```
**Fix (Ubuntu):**
```bash
sudo apt-get install -y build-essential python3
```

### Yarn "Couldn't find the binary" / wrong Yarn version

**Symptom:** `error Couldn't find the binary git` or unexpected Yarn behavior.
**Fix:**
- Check if project uses Yarn Classic (1.x) or Berry (2+): look for `.yarnrc.yml` (Berry) vs `.yarnrc` (Classic)
- Install the correct version:
  - Classic: `volta install yarn@1` or `npm install -g yarn`
  - Berry: `corepack enable && yarn set version berry`

### "ENOENT: no such file or directory" during install

**Symptom:** `npm ERR! enoent ENOENT: no such file or directory`
**Cause:** Usually a corrupted cache or missing lockfile.
**Fix:**
```bash
rm -rf node_modules
npm cache clean --force
npm install
```

### "Module not found" after install

**Symptom:** App starts but immediately crashes with module resolution errors.
**Fix:**
1. `rm -rf node_modules && npm install` (or yarn)
2. If monorepo: make sure you installed from the root
3. Check for workspace hoisting issues

---

## Python Errors

### "No module named X"

**Cause:** Dependencies not installed or wrong virtual environment.
**Fix:**
```bash
# Create and activate venv if not present
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### "externally-managed-environment" (Python 3.12+)

**Symptom:** `error: externally-managed-environment`
**Fix:** Use a virtual environment (always best practice anyway):
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Poetry "not found" after install

**Fix:** Add Poetry to PATH:
```bash
export PATH="$HOME/.local/bin:$PATH"
```

---

## Docker Errors

### "Cannot connect to the Docker daemon"

**Symptom:** `Cannot connect to the Docker daemon at unix:///var/run/docker.sock`
**Cause:** Docker isn't running.
**Fix:**
- **macOS:** Tell the user to open Docker Desktop. The agent cannot start it.
- **Linux:** `sudo systemctl start docker`

### "port is already allocated"

**Symptom:** `Bind for 0.0.0.0:5432 failed: port is already allocated`
**Fix:** See [Port Conflicts](#port-conflicts) below.

### "no space left on device"

**Cause:** Docker images/volumes consuming disk space.
**Fix:**
```bash
docker system prune -f
docker volume prune -f
```

### docker-compose vs docker compose

**Symptom:** `command not found: docker-compose`
**Cause:** Newer Docker uses `docker compose` (with a space) as a plugin.
**Fix:** Try `docker compose` instead of `docker-compose`. If neither works, install the plugin:
```bash
sudo apt-get install docker-compose-plugin
```

---

## Port Conflicts

### "EADDRINUSE: address already in use :::3000"

**Fix:**
1. Find what's using the port:
```bash
lsof -ti:3000
```
2. Kill it:
```bash
kill -9 $(lsof -ti:3000)
```
3. If that feels risky, start on a different port:
```bash
PORT=3001 npm run dev
```

---

## Permission Errors

### General "Permission denied" on project files

**Fix:**
```bash
sudo chown -R $(whoami) .
```

### "EACCES" on global npm installs

See the npm section above. Never use `sudo npm install -g`. Use Volta instead.

---

## Database Errors

### "FATAL: role 'X' does not exist" (PostgreSQL)

**Fix:**
```bash
createuser -s $(whoami)  # Create a superuser role matching your username
```
Or via Docker, which creates the role for you.

### "Can't connect to MySQL server"

**Cause:** MySQL not running.
**Fix:**
- `brew services start mysql` (macOS)
- `sudo systemctl start mysql` (Linux)
- Or use Docker: `docker run -d --name mysql-dev -p 3306:3306 -e MYSQL_ROOT_PASSWORD=dev mysql:8`

### "Redis connection refused"

**Cause:** Redis not running.
**Fix:**
- `brew services start redis` (macOS)
- `sudo systemctl start redis-server` (Linux)
- Or Docker: `docker run -d --name redis-dev -p 6379:6379 redis:7`

---

## Environment / Config Errors

### "Missing environment variable X"

**Symptom:** App crashes on startup with "X is not defined" or "Missing required config".
**Fix:**
1. Check for `.env.example` or `.env.sample`:
```bash
ls .env* 2>/dev/null
```
2. Copy the example:
```bash
cp .env.example .env
```
3. Tell the user which values need real data (API keys, secrets, database URLs).

### ".env file not being read"

**Cause:** Some frameworks need a specific `.env` loader.
**Fix:** Check if the project uses `dotenv`:
```bash
grep -r "dotenv" package.json
```
If not present, it might need installing, or the framework handles it differently (Next.js, Vite, etc. have built-in .env support).

---

## Platform-Specific (macOS)

### "xcrun: error: invalid active developer path"

**Symptom:** Git or build tools fail with Xcode errors.
**Fix:**
```bash
xcode-select --install
```

### Rosetta / ARM compatibility issues (Apple Silicon)

**Symptom:** Native modules fail to build on M1/M2/M3 Macs.
**Fix:**
```bash
# Ensure Homebrew is the ARM version
arch -arm64 brew install <package>
```
If a specific package doesn't support ARM, try under Rosetta:
```bash
arch -x86_64 npm install
```

### "zsh: command not found" after installing a tool

**Cause:** Tool not added to PATH, or shell profile not reloaded.
**Fix:**
```bash
source ~/.zshrc
# or
source ~/.zprofile
```

---

## Platform-Specific (Linux)

### "E: Unable to locate package"

**Fix:**
```bash
sudo apt-get update
sudo apt-get install -y <package>
```

### Build tools missing

**Symptom:** Compilation errors during `npm install` or `pip install`.
**Fix:**
```bash
sudo apt-get install -y build-essential libssl-dev libffi-dev python3-dev
```

### libc / glibc version mismatches

**Symptom:** `GLIBC_2.XX not found`
**Cause:** System libraries too old for the binary.
**Fix:** This usually means the OS is too old. The user may need to upgrade their system or use Docker.
Tell the user — this is not autonomously fixable.
