# Live-only lab changes (not yet fully scripted in the repo)

This lists changes made directly on the lab (Ludus host, sensor, Elastic) that are not yet reproducible from the repo alone. Items marked IN REPO are already scripted. Items marked TODO still need to be added to the repo or to a script.

## On the Ludus host and sensor
- Zeek `ignore_checksums` for mirrored (SPAN) frames: IN REPO (ot_sensor template otlab-site.zeek.j2).
- Suricata Modbus parser on in `suricata.yaml`: IN REPO (ot_sensor suricata.yml).
- Suricata eve-log `modbus` transaction logging: IN REPO (ot_sensor suricata.yml, blockinfile).
- Suricata rule list `enable.conf` and `--enable-conf` rebuild: IN REPO.
- Suricata classtype `ot-policy-violation` in classification.config: IN REPO (ot_sensor suricata.yml, lineinfile).
- Rule SID 9000003 simplified to any coil write: IN REPO.
- Classtypes on the five SIDs (9000003 and 9000033 attempted-admin; 9000012, 9000040, 9000041 ot-policy-violation): IN REPO.
- Mirror script clears a stale priority-49 tc filter before re-adding it: IN REPO (scripts/ludus-host/ot-span.sh).
- Ludus Elastic container healthcheck accepts HTTP/1.1 and the agent uninstall step tolerates failure: IN REPO (scripts/ludus-host/patches/apply-elastic-patches.sh). Run it on the Ludus host after the role copies are added.
- CA certificates added to the OpenPLC and sensor role package lists: IN REPO.
- Elastic agent on the sensor was re-enrolled with a new Fleet enrollment key; the old key was revoked and stale offline agent records were removed in the Fleet UI. TODO: document the re-enrollment steps in a runbook (manual; the enrollment key must not be stored in the repo).

## In Elastic / Fleet
- Fleet integrations for Zeek and Suricata were added to the agent policy `Ludus-Agent-Policy` (the sensor's policy). Before this, they were on another policy and no logs-zeek.* or logs-suricata.* indices existed. TODO: script this (scripts/elastic/fleet-add-ot-integrations.sh adds to the first non-Fleet policy, so check it picks Ludus-Agent-Policy).
- Custom Logs (Filestream) integrations on `Ludus-Agent-Policy`: `otlab-icsnpp` (Zeek ICSNPP JSON), `otlab-process` (/var/log/ot-process/*.jsonl), `otlab-hmi-audit` (/var/log/ot-hmi/*.jsonl). TODO: script (see docs/04-elastic.md section 2).
- Ingest pipeline `otlab-attack-ics`: copies `suricata.eve.alert.metadata.attack_ics` to `suricata.eve.alert.attack_ics` (keyword) so ES|QL can query it. Chained through a component template `logs-suricata.eve@custom` with `default_pipeline` `otlab-suricata-chain` (runs the Fleet default pipeline and then `otlab-attack-ics`). TODO: export the pipeline and template to the repo (scripts/elastic/) and script the install.
- The Suricata data stream was rolled over once after the pipeline change. Future rollovers use the template.
- Kibana timeline `OT lab attack 10.2.99.10 - 2026-11-27 16:20-16:41Z` (id 63759501-b00a-4604-93ad-be5f4618447c) and its query are in docs/investigations/timeline-ot-attack-10.2.99.10-howto.md.

## Ludus range
- The assumed-breach firewall rule is commented out in `ludus/range-config.lite.yml`. It was switched on and off for the 2026-11-27 tests and was OFF at the end of each.

## Not in the repo, by design
- Enrollment keys, API keys, passwords, and the Ludus admin key. They are kept in the OpenBot key store or on the host.
- Pcaps (ignored by .gitignore). The 2026-11-27 attacker-to-PLC capture is in Allen's Shared folder.
