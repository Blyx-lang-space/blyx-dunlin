<img src="assets/logo.png" width="112" height="112" alt="A rufous dunlin with a dark belly leans down to inspect the ground.">

# Dunlin

Audit a table export for duplicate parents and orphaned child rows. This Blyx workflow framework is part of the databases and migrations collection.

A child reference can look valid while the parent key is duplicated. Check uniqueness and referential integrity before a bulk import. [PostgreSQL, unique and foreign key constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-dunlin](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-dunlin.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-dunlin)

## Editor extension

Install **RahulChaube.blyx-dunlin** to run the worked example and use the framework’s function completions in a Blyx file. Open an empty `.blyx` file, enter `blyx-dunlin-demo`, then choose **Blyx: Run File**. [Editor downloads](https://www.blyx-lang.space/packages/dunlin#editor) · [Download the extension](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-dunlin-0.1.0.vsix) · [Starter with framework source](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-dunlin-starter-0.1.0.zip)

## Install and run

Install [Blyx 0.2.1](https://www.blyx-lang.space/download) with a Rust toolchain and host linker for native builds.

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-dunlin.git
cd blyx-dunlin
blyxc native-run example.blyx
blyxc native-run tests.blyx
```

[Run the editable browser example](https://www.blyx-lang.space/play?example=package-dunlin) · [Package page](https://www.blyx-lang.space/packages/dunlin) · [Handbook](https://doc.blyx-lang.space/guide/dunlin)

## Import the module

Run this in the directory containing your application's entry file.

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-dunlin.git vendor/dunlin
```

```blyx
use vendor::dunlin::dunlin;

fn main() {
    let parents = [1, 1, 3];
    let children = [1, 2, 2];
    let result = dunlin_check(parents, children);
    if len(result) == 0 { println!("invalid"); return; }
    let mut i = 0;
    while i < len(result) {
        println!(at(result, i));
        i += 1;
    }
}
```

Expected output

```text
0
1
2
1
```

## API

`dunlin_check(parents, children)`

Returns [load acceptable, duplicate parent rows, orphan child rows, first orphan row]. This local check complements database-enforced constraints. Invalid arguments and nonfinite results return an empty vector. Integers carried in numeric vectors use the exact range from −(2^53−1) to 2^53−1.

| Argument | Domain |
| --- | --- |
| parents | Vector of values, each a exact signed integer |
| children | Vector of values, each a exact signed integer |

## Run the command-line project

Run the example with your own numbers. Vector arguments accept up to 16 comma-separated entries; use `[]` for an empty vector. The imported API accepts longer vectors. Invalid arguments return a nonzero exit status.

```sh
blyxc native-run project.blyx -- "1,1,3" "1,2,2"
```

## Libraries

- [KeyDuplicates](https://github.com/Rahulchaube1/blyx-keyduplicates/tree/v0.1.0) — Find repeated primary-key occurrences in an offline table export.
- [ForeignMiss](https://github.com/Rahulchaube1/blyx-foreignmiss/tree/v0.1.0) — Count child rows referencing absent numeric parent keys.

This release includes identical copies of both library modules so a tagged clone can build offline.

## Verification and contributions

The regression suite in [tests.blyx](tests.blyx) checks the example, boundary cases and invalid inputs. Include a short reproducer and your compiler version in [an issue](https://github.com/Rahulchaube1/blyx-dunlin/issues). The source is dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE). The [artwork notice](assets/NOTICE.txt) records credits for earlier editions.

## Connect with Rahul Chaube

[Portfolio](https://www.rahulchaube1.com/) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Hugging Face](https://huggingface.co/oncody) · [X](https://x.com/RahulChaube_) · [EverestQ](https://www.everestqai.com/) · [Contact](https://www.rahulchaube1.com/contact)

[Blyx website](https://www.blyx-lang.space/) · [BlyxTorch](https://www.blyx-lang.space/packages/blyxtorch) · [Handbook](https://doc.blyx-lang.space/) · [Community](https://www.blyx-lang.space/community)

Support Rahul’s open-source work through [GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) or [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube).

<!-- blyx-installation-check -->
## Check the installation

After extracting the Nest archive, run this command from the directory containing `vendor/`. The check uses the Blyx 0.2.3 general native toolchain.

```sh
blyxc native-run vendor/dunlin/verify_install.blyx
```

On success it prints `dunlin: installation checks passed` and exits with status 0. A failure prints its check number and description on standard error and exits with status 1. The cases exercise the installed implementation with its reference inputs and edge cases.

To call the 5 checks from your own Blyx test program, import `vendor::dunlin::verification` and call `dunlin_verify_install()`. The function returns zero on success or the first failed check number. Pass the number to `dunlin_check_name(code)` to retrieve the description.

The [Blyx framework editor source](https://github.com/Rahulchaube1/blyxxxx/tree/framework-editors-2026.12/editors/frameworks) also documents the editor editions.

<!-- /blyx-installation-check -->

<!-- blyx-batch-api -->
## Batch records

Import `vendor::dunlin::batch` and call `dunlin_batch_record(row)` to apply `dunlin_check` to one tab-separated record. The columns, in order, are `parents`, `children`. Numeric vector fields use comma-separated finite numbers or `[]`. The result starts with zero followed by the operation's numeric output. Boolean decisions use 1 and 0. A positive first value gives the one-based index of a malformed field. Status −1 identifies the wrong column count and −2 an empty vector result from the domain operation.

To process a UTF-8 file, run `blyxc native-run vendor/dunlin/batch_cli.blyx -- vendor/dunlin/batch_sample.tsv` from the extracted Nest package. The first line must match `dunlin_batch_header()`. Every following physical line produces its line number, status and any output fields. The command continues past rejected rows, then exits with 0 for success, 1 for row errors, or 2 for an incorrect header or missing file. It reads one file into memory.

<!-- blyx-window-api -->
## Read named TSV columns

The batch command also accepts a wider table with the required columns in any order. For this operation include `parents, children`. Extra fields such as a trace identifier are ignored. Missing or repeated required column names reject the header. A row with a different physical field count receives status −1, and subsequent rows still run. Field-specific errors use the original operation's parameter order.

For imports, call `dunlin_bind_columns(header)` once and pass the result to `dunlin_bound_record(binding, row)` from `vendor::dunlin::window`. An empty binding signals an invalid header. Run `blyxc native-run vendor/dunlin/batch_cli.blyx -- vendor/dunlin/window_sample.tsv` to try a reordered export.

## Import UTF-8 spreadsheet exports

The TSV reader now accepts a UTF-8 byte order mark at the start of the header, including spreadsheet exports with reordered columns. Column names and row data retain their original contents.
