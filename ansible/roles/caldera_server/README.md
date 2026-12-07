# caldera_server (draft, untested)

Installs MITRE Caldera 5.3.0 and the caldera-ot modbus plugin on a Debian 12 Ludus VM.

- Binds the UI to the VM's own lab IP (`caldera_bind_ip`), port 8888. Never 0.0.0.0.
- Generates red and blue passwords and API keys on the VM, once. They stay in `/opt/caldera/conf/local.yml` (mode 0600). Nothing is in the repo or in logs (`no_log`).
- Starts Caldera with no operations and no agents. No adversary profile is loaded.

## Unverified until tested on a VM
- caldera-ot repo layout: the role assumes a `modbus/` folder at the repo root.
- Write-capable abilities: the role does not enable or disable them. `caldera_ot_write_abilities_enabled: false` is a flag only. Someone must check the plugin's ability list and confirm no write abilities are loaded before it is used.
- `conf/local.yml` shape and plugin list: taken from the docs sample; check against `conf/default.yml` on the VM.
- Whether Caldera overwrites a `local.yml` it did not write. Check after first start that the keys survive.
- Node version: Debian 12 ships nodejs 18; Caldera docs ask for v16 or later.
- `caldera_ot_version` is `main`. Pin it to a reviewed commit before a real build.

## Verify after a run
- `systemctl status caldera`
- `ss -ltnp | grep 8888` shows the lab IP, not 0.0.0.0
- Log in at `http://<lab IP>:8888` as red. Do not paste the password in chat.
