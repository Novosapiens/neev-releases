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
