[![Coverage](https://pages.pvv.ntnu.no/Projects/roowho2/main/coverage/badges/for_the_badge.svg)](https://pages.pvv.ntnu.no/Projects/roowho2/main/coverage/)
[![Docs](https://img.shields.io/badge/rust_docs-blue?style=for-the-badge&logo=rust)](https://pages.pvv.ntnu.no/Projects/roowho2/main/docs/roowho2_lib/)

# roowho2

A modern reimplementation of some of the classic BSD/Linux netkit tools.

Our boxes at [PVV](https://www.pvv.ntnu.no/) still use tools like `rwho` and `finger`,
but the original implementations are unmaintained C code that run with excessive privileges.
This reimplementation keeps the old wire formats, while trying to extend the tools functionality.

## Programs reimplemented

> [!WARNING]
> The entire project is still very much work in progress

- [X] `rwho`/`ruptime`
- [X] `finger` (remote finger is still missing)
- [ ] `wall`/`write` (work has started)
- [ ] `rusers`/`rup`
- [ ] `rwall`

The query tools (`rwho`, `ruptime`, `finger`, ...) support `--json` output, and all clients ship with shell completions.

## Usage

### NixOS (recommended)

The flake provides a NixOS module for ease of use.

```nix
{
  inputs.roowho2.url = "git+https://git.pvv.ntnu.no/Projects/roowho2.git";

  outputs = { nixpkgs, roowho2, ... }: {
    nixosConfigurations.my-machine = nixpkgs.lib.nixosSystem {
      modules = [
        roowho2.nixosModules.default
        {
          nixpkgs.overlays = [ roowho2.overlays.default ];

          services.roowho2 = {
            enable = true;
            settings = {
              rwhod.ignoreUsers = [ "root" ];
              fingerd.ignoreUsers = [ "root" ];
            };
          };
        }
      ];
    };
  };
}
```

See [`nix/module.nix`](./nix/module.nix) for all options.

### Debian

Instructions will land here once [we publish a deb package](https://git.pvv.ntnu.no/Projects/roowho2/issues/6).

### Client programs

```console
$ rwho              # who is using various machines on LAN
$ rwho --all        # same as above, but also include idle users

$ ruptime           # uptime, load and user count for each machine
$ ruptime --json    # same as above, but machine readable

$ finger            # who are logged in on the current machine
$ finger alice      # detailed info about the user 'alice'
```

## Development

> [!NOTE]
> We have created some nix code to generate a QEMU VM with a setup similar to a production deployment
> There is not necessarily any VMs running in a production setup, and if so then at least not this VM.
> It is mainly there for easy access to interactive testing, as well as for testing the NixOS module.

You can easily start developing this with nix, by running the test VM:

```bash
nix run .#vm
```

You can also build the nix package, or run the executable directly:

```bash
# Build package
nix build .#

# Run the executable (after building package)
nix run .#
```

Within the VM, you will find several NixOS containers configured behind NAT with the container host, all running `roowhod`.
These containers and the container host (the VM itself) will broadcast rwhod content between them in order to simulate a LAN
with several machines connected. You can enter the different containers like this:

```bash
machinectl shell c1
# Press 'Ctrl + ]' 3 times rapidly in a row to exit
machinectl shell c2
```

<small>This product includes software developed by the University of California, Berkeley and its contributors.</small>
