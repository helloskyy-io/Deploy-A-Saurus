# Human Test Checklist: Monitored Substrate

Monitored templates have a thin human-test surface — nearly all of the delta is
machine-checkable via `tests/automated.yaml` (DAS Template Standard §D.2). This
checklist covers the operator sanity checks automation cannot easily assert.

This is a **derived** template (§5.4): it is built by cloning the published
`platform-substrate-server` K3s substrate and applying only the monitored delta. The
§2 universals AND the K3s prerequisites are inherited from the parent, not
re-applied — but §6.4 layered
conformance still asserts they survived the delta.

## What this class is for, in one line

A K3s cluster node clones this instead of `platform-substrate-server`, so the
Zabbix agent is already present and the clone does not install it over an
unattended path. Every cluster-type profile declares `monitoring: true`, and the
`system` profile says in as many words that no node of it may be invisible.

## Stage 1: Configuration Test (the delta)

After `das_monitored_substrate.yml` has run against the cloned build VM:

- [ ] `dpkg-query -W zabbix-agent2` reports the package installed.
- [ ] `systemctl is-active zabbix-agent2` reports `inactive`.
- [ ] `systemctl is-enabled zabbix-agent2` reports `disabled`.
- [ ] `/etc/zabbix/zabbix_agent2.conf` does **not** exist.
- [ ] A Zabbix source file is registered under `/etc/apt/sources.list.d/`.
- [ ] `lsmod | grep br_netfilter` still shows the module — the K3s prerequisite
      inherited from the parent. A derive that lost it yields a template that
      looks monitored and cannot run K3s, and the failure would not surface until
      cluster join.

## Stage 2: Image Test (against the booted clone)

**The one check that cannot move into Stage 1.** The role asserts the sealed
state at bake time — before `virt-sysprep`, before sealing, before any clone has
booted. Only a booted clone proves the state SURVIVED that:

- [ ] On a freshly booted clone, `systemctl is-active zabbix-agent2` still reports
      `inactive`. **The Debian postinst enables and starts this unit**, and a
      `systemctl preset-all` anywhere in the seal path would silently re-enable
      it. If this clone comes up with the agent running, the class is doing the
      opposite of its job and every VM cloned from it — including ones declaring
      `monitoring: false` — will report as monitored.
- [ ] No host object appeared in Zabbix for the build VM's hostname during the
      bake or the test boot. **Autoregistration is enabled on this MDC**, so an
      agent that started with a rendered config would have registered itself under
      whatever name the config carried.

## Stage 3: What to check after publishing

- [ ] `<desired-state>/common/das-versions.yaml` records this template with its
      `parent_version` matching the `derive_from` pin in `recipe.yaml`.
- [ ] A per-VM file that declares `monitoring: true` and names this template
      deploys, and its agent comes up configured and running — proving the
      deploy-time half still works against a baked, unactivated agent.

## What this class does NOT do

It does not stop a clone contacting the vendor. A clone still refreshes apt
against the registered Zabbix repository, which **is** keyring-verified. What it
no longer does is install an unsigned `.deb` fetched from a URL. The remaining
contact sits at the unattended-fetch condition's stated baseline rather than
below it, and a package proxy is still owed. Do not read a green run here as
having closed that.
