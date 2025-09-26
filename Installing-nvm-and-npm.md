# Ubuntu 24.04 — Durable Node/npm Setup with nvm (and npm 11)

A compact, copy‑pasteable guide that survives reboots and avoids `sudo npm` pitfalls.

---

## 0) Prerequisites
```bash
sudo apt update
sudo apt install -y build-essential python3 make g++ pkg-config git curl ca-certificates
```

## 1) Install `nvm`
```bash
curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

## 2) Initialize `nvm` on every shell start (bash + login shells)
```bash
# ~/.bashrc (interactive shells)
if ! grep -q '<<< nvm initialize <<<' "$HOME/.bashrc"; then
  cat <<'EOF' >> "$HOME/.bashrc"

# >>> nvm initialize >>>
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
[ -s "$NVM_DIR/bash_completion" ] && . "$NVM_DIR/bash_completion"
# <<< nvm initialize <<<
EOF
fi

# ~/.profile (login shells)
if ! grep -q '<<< nvm initialize <<<' "$HOME/.profile"; then
  cat <<'EOF' >> "$HOME/.profile"

# >>> nvm initialize >>>
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
# <<< nvm initialize <<<
EOF
fi

# Load into the current shell without reboot
export NVM_DIR="$HOME/.nvm"; . "$NVM_DIR/nvm.sh"
```
> If you use **zsh**, place the init block in `~/.zshrc` instead of `~/.bashrc`.

## 3) Install Node 22 and make it default
```bash
nvm install 22
nvm alias default 22
node -v
npm -v
```

## 4) Remove conflicting distro Node (if ever installed)
```bash
sudo apt purge -y nodejs npm
hash -r
```

## 5) Fix `.npmrc` collisions (prefix/globalconfig)
If you see messages like:
> Your user’s .npmrc has a `globalconfig` and/or a `prefix` setting, which are incompatible with nvm.

Do:
```bash
# back up
cp -a ~/.npmrc ~/.npmrc.bak.$(date +%F_%H%M%S) 2>/dev/null || true
# remove only the conflicting keys
sed -i.bak '/^\s*prefix\s*=/d;/^\s*globalconfig\s*=/d' ~/.npmrc 2>/dev/null || true
# drop env overrides
unset NPM_CONFIG_PREFIX npm_config_prefix NPM_CONFIG_GLOBALCONFIG npm_config_globalconfig
# let nvm reset npm's prefix for this Node
nvm use 22
nvm use --delete-prefix v22.20.0 --silent
# confirm
npm config get prefix
```
Expected prefix: somewhere under `~/.nvm/versions/node/v22.20.0`.

## 6) Upgrade npm to match `npm doctor` (11.6.1 at time of writing)
```bash
nvm use 22
npm i -g npm@11.6.1
which npm
npm -v
```

## 7) (Optional) Keep user-local bin on PATH (no `sudo npm -g`)
```bash
grep -q 'export PATH="$HOME/.local/bin:$PATH"' ~/.bashrc || \
  echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
. ~/.bashrc
```
> With `nvm`, you **do not** need to set `npm config prefix`. Leave it to the Node version.

## 8) Sanity checks
```bash
which node
which npm
node -v
npm -v
npm doctor
```
Paths should be under `~/.nvm/versions/node/v22.20.0/...` and `npm doctor` should report OK for the npm version.

## 9) After reboot / new terminal checklist
```bash
which node && which npm
node -v && npm -v
```
If `node`/`npm` are missing or point to `/usr/bin`, your shell isn’t loading the init block. Ensure you’re using bash (or add the block to the shell you actually use) and that terminals source `~/.bashrc`.

## 10) Non‑interactive contexts (systemd, cron, CI)
Rc files aren’t sourced automatically. Either:
```bash
# source nvm explicitly
bash -lc '. "$HOME/.nvm/nvm.sh"; node -v; npm ci'
```
**or** use the absolute Node path:
```bash
"$(nvm which 22)" myscript.js
```

## 11) Quick troubleshooting
```bash
ps -p $$ -o comm=; echo "$SHELL"; echo $0
command -v nvm; nvm current
npm config get prefix; npm config get globalconfig
cat -n ~/.npmrc | sed -n '1,120p'
env | grep -i npm
```
Look for stray `prefix`/`globalconfig`, env overrides, or wrong shell/rc file.

---

### TL;DR
1) Install nvm. 2) Add init blocks to `~/.bashrc` and `~/.profile`. 3) `nvm install 22 && nvm alias default 22`. 4) Remove `.npmrc` prefix/globalconfig and env overrides. 5) `npm i -g npm@11.6.1`. 6) Verify with `npm doctor`. 