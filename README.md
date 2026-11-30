# @teqfw/email

<img src="skills/teqfw-email/assets/teqfw.png" alt="TeqFW" width="64">

[![npm version](https://img.shields.io/npm/v/@teqfw/email)](https://www.npmjs.com/package/@teqfw/email)
[![License](https://img.shields.io/npm/l/@teqfw/email)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-included-blue)](skills/teqfw-email/SKILL.md)

> **Human-governed. Agent-built. Agent-ready.**

Reusable SMTP submission and optional localized templates give Node.js applications a shared email capability.

## Why use it

Application features share one submission path for prepared text or HTML and localized templates. The host controls configuration, credentials and recipients.

## Getting started

Requires Node.js 20 or newer. Initialize an npm project and install the packages:

```sh
npm init -y
npm install @teqfw/email @teqfw/di
```

Create `main.mjs` at the project root and run `node main.mjs`. The host discovers installed namespace metadata and constructs its Container:

```js
import fs from 'node:fs/promises';
import path from 'node:path';
import Container from '@teqfw/di';
import NamespaceRegistry from '@teqfw/di/node/registry/namespace';

const entries = await new NamespaceRegistry({fs, path, appRoot: process.cwd()}).build();
const container = new Container({
  namespaces: entries.map(({prefix, dirAbs, ext}) => ({prefix, target: dirAbs, defaultExt: ext})),
});
const source = await container.get('TeqFw_Cfg_Source_Object$');
const loader = await container.get('TeqFw_Cfg_Loader$');
await loader.load([source.create({
  TEQFW_EMAIL__FROM: 'sender@example.test',
  TEQFW_EMAIL__SILENT_MODE: true,
})]);
const send = await container.get('TeqFw_Email_Back_Act_Send$');
const result = await send.act({to: 'recipient@example.test', subject: 'Hello', text: 'Hello!'});
console.log(result.success, result.simulated); // true true
```

This validates and simulates submission without network traffic. Application components should receive the action through declared `__deps__`. For SMTP, see the [configuration guide](skills/teqfw-email/references/configuration.md).

## Agent Skill

The version-matched [teqfw-email skill](skills/teqfw-email/SKILL.md) covers integration and package contracts. The host controls discovery:

```sh
mkdir -p .agents/skills
ln -s ../../node_modules/@teqfw/email/skills/teqfw-email .agents/skills/teqfw-email
```

Installation does not activate the skill. A globally installed skill is also an option; the local mount tracks the installed package version.

## Scope and limitations

Success means SMTP acceptance or explicit simulation, not final delivery. The host owns startup, recipients and credentials. The package has no queue, delivery tracking, automatic retries, attachments, CC/BCC or OAuth. TLS certificate validation is required; an unknown post-DATA outcome may already have been accepted.

## Part of Tequila Framework

Tequila Framework (TeqFW) is an open-source JavaScript platform for building and
evolving modular web applications with AI coding agents under human direction.
Alex Gusev created and governs the platform; Codex agents write and maintain its
code under his direction. Package Agent Skills give coding agents version-matched
guidance; deployed applications do not require an agent to run.

[TeqFW website](https://teqfw.com/) · [TeqFW packages](https://github.com/teqfw) ·
[ADSM](https://leanpub.com/adsm-en) ·
[Platform Agent Skill on npm](https://www.npmjs.com/package/@flancer32/skill-teqfw-platform) ·
[Alex Gusev](https://wiredgeese.com/) · [GitHub](https://github.com/flancer64)

## License

[Apache License 2.0](LICENSE).
