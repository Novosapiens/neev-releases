<p align="center"><img src="logo.svg" width="96" alt="neev-releases logo"></p>

# neev-releases

This repo holds ready-made programs, so anyone can download them with no GitHub login.
It has no source code: each release is made by the release job of the program it holds.

## Taqraar

Each `taqraar-v<version>` release holds [Taqraar](https://github.com/Novosapiens/taqraar) at that version, made by its `build/publish`:

- `taqraar`, the program: one bash file that needs git 2.38 or later and jq;
- `report.v1.json`, the JSON Schema of the report it prints;
- `SHA256SUMS`, each file's sha256.

A release's files never change once published.
Check a download against `SHA256SUMS`:

```sh
sha256sum --check --ignore-missing SHA256SUMS
```
## Jatayu

Each `jatayu-v<version>` release holds [Jatayu](https://github.com/Novosapiens/jatayu) at that version, made by its `build/publish`:

- `jatayu`, the program: one Perl file that needs only perl 5 and its core modules;
- `permissions.json`, its default lists of what an agent may run;
- `permissions.v1.json`, the JSON Schema of a permissions file;
- `SHA256SUMS`, each file's sha256.

A release's files never change once published.
Check a download against `SHA256SUMS`:

```sh
sha256sum --check --ignore-missing SHA256SUMS
```
## SampadaQ

Each `sampadaq-v<version>` release holds [SampadaQ](https://github.com/Novosapiens/sampadaq) at that version, made by its `build/publish`:

- `sampadaq.tar.gz`, one folder, `sampadaq/`: the Claude Code plugin (its two editing hooks), its program `bin/sampadaq` and the test-smell rules; it needs bash 4.4 or later, jq, perl and git, ast-grep for the test-smell hook, and markdownlint-cli2 for the Markdown hook;
- `SHA256SUMS`, its sha256.

A release's files never change once published.
Check a download against `SHA256SUMS`:

```sh
sha256sum --check --ignore-missing SHA256SUMS
```
## NaQalchi Bandar

Each `naqalchi-bandar-v<version>` release holds [NaQalchi Bandar](https://github.com/Novosapiens/naqalchi-bandar) at that version, made by its `build/publish`:

- `naqalchi-bandar.tar.gz`, one folder, `naqalchi-bandar/`: the Woodpecker clone step `bin/naqalchi` and its libraries; it needs bash 4.4 or later, git 2.35 or later and perl;
- `SHA256SUMS`, its sha256.

A release's files never change once published.
Check a download against `SHA256SUMS`:

```sh
sha256sum --check --ignore-missing SHA256SUMS
```
