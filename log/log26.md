
### Completions PR by Miles

The PRs need to be reviewed in the order they were submitted (lowest first). 

I am adding this note here so that I can follow the individual PRs

Thanks to @fdncred for making up this list...

- #19710 (fix/completion-adjacent-bugs)
- #19711 (refactor/completion-groundwork)
- #19712 (feat/command-facts)
- #19713 (docs/examples)
- #19714 (feat/completion-language)
- #19715 (feat/completion-engine)
- #19716 (docs/completion-language)

If there are any other relevant PRs please add them as well so we have them documented...

### How Nushell handles flags in scripts

- [ref1](https://github.com/stormasm/nunotes/blob/main/flags.md)
- [ref2](./../flags.md)

### How to suppress linker messages

```rust
RUSTFLAGS="-Alinker-messages" cargo run   
```

This goes in the file .cargo/config.toml

```rust
[target.aarch64-apple-darwin]
# We can guarantee that this target will always run on a CPU with _at least_
# these capabilities, so let's optimize for them
rustflags = ["-Ctarget-cpu=apple-m1", "-Alinker-messages"]
```

- [located here -> config.toml](https://github.com/stormasm/nunotes/blob/main/config.toml)

### Miles amazing description of how completions work

- [Unified Completions Descriptions](https://github.com/nushell/nushell/pull/18791)


### Corporate Overview Incredibuild

- [ref incredibuild](https://docs.google.com/document/d/e/2PACX-1vT4GeXvborUk-cp2_PFguSNtqgL-F8b46ADpeqKGhAMmUDC8TCcECEEdKXYQbQeV96AZrOUAxQr1wBm/pub)

### Debug Adapter Protocol

- https://zed.dev/docs/debugger
- now available in nushell 2026 summer
- you can step through nushell scripts

### Reserved Special Variables / Words in Nushell

In keeping with the flavor of our reserved special variables / words
- $in
- $nu
- $env
- $it

We are going to add
- $ans

---

- [How the Repl gets called](https://github.com/stormasm/nunotes/blob/main/repl.md)

---

```rust
help commands | where {|row| $row.command_type == keyword}
help commands | where command_type == "keyword"
help commands | where command_type == keyword
help commands | where command_type == custom
help commands | where category == filters
```

- [this is when we first introduced ratatui](https://github.com/nushell/nushell/pull/8952)
