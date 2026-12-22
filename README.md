# HTSlib bindings for Rust

This sub-crate provides the raw HTSlib bindings, which are used for the high level Rust API for reading and writing BAM files provided by rust-htslib.

See [rust-htslib](https://github.com/rust-bio/rust-htslib) for details.

## Cloning
When cloning this repo and updating the binaries, the `htslib` submodule needs to be cloned recursively:

```
git clone --recurse-submodules ...
```

Alternatively, after a normal clone, update submodules with

```shell
git submodule update --init --recursive
```

## Building and testing

For building an testing, the most convenient approach is to use Pixi via

```shell
pixi run build
pixi run test
```

## Updating prebuilt bindings

When updating the htslib submodule or modifying `wrapper.h`, the prebuilt binding files need to be regenerated.
The **Update prebuilt bindings** workflow regenerates both binding platform files and creates or updates a pull request targeting the branch selected when manually dispatching the workflow. No pull request is created if the bindings are already up to date.
GitHub Actions must be allowed to create pull requests in the repository settings. Pull requests created with the default `GITHUB_TOKEN` do not automatically trigger pull request workflows.

### Local testing of binding update

Bindings can be builded locally with

```sh
pixi run bindings
```
