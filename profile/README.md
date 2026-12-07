<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.svg">
    <img alt="db-branch" src="assets/logo-light.svg" height="56">
  </picture>
</h1>

**Instant database branches for MySQL and PostgreSQL, built on ZFS clones.**

Create a copy-on-write branch of a production-sized database in seconds, break it, reset it, and throw it away, without copying any data.

[Website](https://db-branch.com) · [Documentation](https://db-branch.com/docs/getting-started/) · [API reference](https://db-branch.com/api-reference/) · [Live demo](https://demo.db-branch.com/) · [Plans](https://db-branch.com/plans/) · [日本語](https://db-branch.com/ja/)

## Get started

Ubuntu 24.04 LTS or 26.04 LTS, and a ZFS pool:

```sh
curl -fsSL https://apt.db-branch.com/db-branch.gpg | sudo tee /usr/share/keyrings/db-branch.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/db-branch.gpg] https://apt.db-branch.com stable main" | sudo tee /etc/apt/sources.list.d/db-branch.list
sudo apt update && sudo apt install db-branch
sudo db-branch init --pool <zpool>
```

db-branch is in Beta: APIs and command-line details may still change before 1.0.

## Repositories

- [db-branch](https://github.com/db-branch/db-branch): the core. CLI, REST API, web console and an MCP server for LLM agents. Apache-2.0.

## Free and paid

The core is free and open source. History, user accounts and roles, single sign-on, fsx storage and the audit log are paid modules. Free covers up to 5 people without a key, Team up to 20 people, and Business has no limit and adds the audit log. No plan limits the number of nodes. See the [plans](https://db-branch.com/plans/).

## Contact

- Plans and licences: sales@db-branch.com
- Bugs and ideas: [issues](https://github.com/db-branch/db-branch/issues)
- Security: use private vulnerability reporting in the [db-branch](https://github.com/db-branch/db-branch/security) repository

## 日本語

ZFS のクローンで、MySQL と PostgreSQL のデータベースを、数秒で Branch（コピーオンライトの複製）にします。大きなデータベースでも、データをコピーしません。詳しくは[日本語のサイト](https://db-branch.com/ja/)を見てください。
