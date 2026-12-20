# Models

Holds model assets and notes used by the BunnyEra Community AI stack.

## Purpose

The runtime model list and routing order live in [`config/bunnyera-model-pool.yaml`](../config/bunnyera-model-pool.yaml). This directory is reserved for model-specific assets that are not configuration, for example prompt/response fixtures, evaluation notes, or local image-model checkpoints metadata.

## Contents

Current state: placeholder, no model assets committed yet.

## Rules

- Never commit API keys, tokens, or `.env` files. Models are referenced by `key_env` name only.
- Keep large weight files out of git; reference them by source URL and checksum instead.
- Document any model added here with provider, license, and intended routing tag.

## Related

- Routing config: `config/bunnyera-model-pool.yaml`
- Agent client: `services/agentcore_client.rb`
