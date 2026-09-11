# Nsixrif Umbrel Apps

Personal Umbrel Community App Store.

Repository:

`https://github.com/Nsixrif/nsixrif-umbrel-apps`

## Included app

### GSS Miners

App ID: `nsixrif-gssm`

GSS Miners (GSSM) is published by MMFP Solutions and supports Bitaxe/AxeOS and Canaan Avalon Q miners.

The GSSM service listens on **container port 3000**. It is not published directly to host port 3000.
Umbrel's `app_proxy` exposes the app using the manifest port **24763**.

## Repository layout

```text
nsixrif-umbrel-apps/
├── .gitignore
├── README.md
├── umbrel-app-store.yml
└── nsixrif-gssm/
    ├── config.default.json
    ├── docker-compose.yml
    ├── icon.svg
    └── umbrel-app.yml
```

## 1. Check the Umbrel host port before installing

SSH into Umbrel and run:

```bash
sudo ss -lntp | grep ':24763 '
```

No output means port 24763 is currently unused.

If it is already in use, edit:

`nsixrif-gssm/umbrel-app.yml`

and change:

```yaml
port: 24763
```

to another unused TCP port before installing the app store.

The value in `APP_PORT: 3000` in `docker-compose.yml` should **not** be changed. That is GSSM's internal container port and does not conflict with other containers using port 3000.

## 2. Create the GitHub repository

On GitHub, create a new public repository named:

`nsixrif-umbrel-apps`

Do not initialize it with a README if you are going to push this folder directly.

Then, from a computer with Git installed:

```bash
cd nsixrif-umbrel-apps
git init
git branch -M main
git add .
git commit -m "Initial Umbrel community app store"
git remote add origin https://github.com/Nsixrif/nsixrif-umbrel-apps.git
git push -u origin main
```

## 3. Add the Community App Store to Umbrel

In the Umbrel web interface, open the App Store's community-store management screen and add:

`https://github.com/Nsixrif/nsixrif-umbrel-apps`

Umbrel requires every app ID in a community store to begin with the store ID. This store uses:

- Store ID: `nsixrif`
- App ID: `nsixrif-gssm`

## 4. Install GSS Miners

Install **GSS Miners** from the Nsixrif community store.

The first installation creates:

- `/app/config/config.json` inside GSSM from persistent Umbrel app data
- `/app/logs` for persistent GSSM logs

The starter configuration has no miners. Add miners using the GSSM WebUI.

### Bitaxe

Typical settings:

```text
Device type: axeos
Model: bitaxe
Protocol: HTTP
Port: 80
Address: http://MINER-IP
```

### Avalon Q

Typical settings:

```text
Device type: canaan
Model: avalonq
Protocol: TCP
Port: 4028
Address: MINER-IP
```

## 5. Migrate the already-working manual GSSM configuration

If the current manual installation is still stored at:

`/home/umbrel/gssm-docker/config/config.json`

install the Umbrel app first, then SSH into Umbrel.

Stop the manually-created GSSM container so it no longer binds host port 3000:

```bash
cd /home/umbrel/gssm-docker
sudo docker compose down
```

Find the installed Umbrel app data directory:

```bash
sudo find /home/umbrel -type d -path '*/app-data/nsixrif-gssm/data/config' 2>/dev/null
```

On a standard installation it will normally be similar to:

`/home/umbrel/umbrel/app-data/nsixrif-gssm/data/config`

Back up the Umbrel-generated config:

```bash
sudo cp /home/umbrel/umbrel/app-data/nsixrif-gssm/data/config/config.json \
  /home/umbrel/umbrel/app-data/nsixrif-gssm/data/config/config.json.factory
```

Copy the working configuration:

```bash
sudo cp /home/umbrel/gssm-docker/config/config.json \
  /home/umbrel/umbrel/app-data/nsixrif-gssm/data/config/config.json
```

Then restart GSSM from the Umbrel UI.

If the `find` command reports a different app-data path, use that path instead.

## 6. Verify miner connectivity

Once installed, both miners should remain reachable from the bridge-networked GSSM container because GSSM initiates outbound connections to them.

Bitaxe uses HTTP to the miner, normally port 80.

Avalon Q uses the Canaan/CGMiner-compatible TCP API, normally port 4028.

If the dashboard opens but a miner does not populate, inspect the app logs from Umbrel or test the miner from the Umbrel host.

## 7. Updating GSSM

The current package follows:

`ghcr.io/mmfpsolutions/gssm:latest`

For a personal store this is convenient, but for a more controlled deployment it is better to pin an explicit GSSM version/digest once MMFP publishes a stable image reference you want to hold.

Whenever you modify the app package, update the `version` and `releaseNotes` fields in `nsixrif-gssm/umbrel-app.yml`, commit, and push.

## Notes

- The app does not publish `3000:3000`.
- The only host-facing TCP port reserved by this app is the Umbrel proxy port in `umbrel-app.yml`.
- Persistent files are stored under `${APP_DATA_DIR}/data`.
- MMFP Solutions is the GSSM developer; this repository only packages it for a personal Umbrel Community App Store.
