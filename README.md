# Meeder File Agent

Distribution-only repo for **MeederFileAgent.exe** — the Windows companion to the
Meeder File Reorganizer in the internal portal at
[Meeder AI Portal](https://thankful-ocean-0211c980f.1.azurestaticapps.net/file-reorganizer).

The agent is a small Windows program that registers the `meeder://` URL scheme
and executes file-reorganization jobs handed off from the portal. It does
nothing except copy files between paths you specify.

## Download

The latest signed release is always available at:

```
https://github.com/jelkind-meeder/meeder-file-agent-dist/releases/latest/download/MeederFileAgent.exe
```

## Install

1. Download the `.exe` from the link above
2. Double-click `MeederFileAgent.exe`
3. Windows SmartScreen will warn — click **More info → Run anyway**
4. Confirmation message appears — close it, you're done

## Source

Source code is private (Meeder internal). For changes, see the parent project.
