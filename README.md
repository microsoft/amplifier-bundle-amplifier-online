# Amplifier Online Bundle (deprecated)

> **This bundle is deprecated. Use Amplifier Online from
> [microsoft/amplifier-online](https://github.com/microsoft/amplifier-online).**

## Use Amplifier Online

You need the Azure CLI, signed in (`az login`), and [uv](https://docs.astral.sh/uv/).

```bash
uv tool install git+https://github.com/microsoft/amplifier-online#subdirectory=cli
amplifier-online config          # once; press Enter to take the default
amplifier-online install-skill   # teaches your coding agent (Amplifier, Claude Code, Codex, OpenCode, ...)
```

There is nothing team-specific to configure: everyone uses the same Amplifier
Online, and `amplifier-online config` already points at it. You sign in with
your `az login` session. To give teammates access to a project, use
`amplifier-online owners add`.

Then ask your coding agent to "put this project online with Amplifier Online".
Or follow the [README](https://github.com/microsoft/amplifier-online#readme) and
[guide](https://github.com/microsoft/amplifier-online/blob/main/docs/guide.md).
If a project still has a `stack:` in its manifest, it's on v1: see
[upgrading from v1](https://github.com/microsoft/amplifier-online/blob/main/docs/upgrading-from-v1.md).

## If you installed this bundle

Remove it. The skill that `install-skill` installs now does everything the bundle did:

```bash
amplifier bundle remove amplifier-online-behavior
amplifier bundle remove amplifier-online
amplifier bundle remove amplifier-bundle-amplifier-online --app   # if you added it with --app
```

Until you remove it, its `/amplifier-online` mode installs the CLI and skill
and then hands off to the skill. Version 1.x of this bundle, which taught
Amplifier Online v1, is kept at the `v1` tag.
