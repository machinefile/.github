Machinefile
-----------

> [!Note]
> Now part of the [Ducttape organization](https://github.com/ducttape-infra).

A simple executor that allows you to run `Dockerfile`/`Containerfile` commands directly on a local or remote host. This can be used with [`packer`](https://github.com/hashicorp/packer) or [`macadam`](https://github.com/crc-org/macadam) to create Virtual Machines based on a shared containerfile.

  - [packer-test](https://github.com/gbraad-dotfiles/packer-test), used in my [dotfiles](https://github.com/gbraad-dotfiles/upstream/blob/main/.github/workflows/reusable-build-diskimage-packer.yml) diskimage build
  - Updated diskimage build process using [macadam](https://github.com/gbraad-dotfiles/upstream/blob/main/.github/workflows/reusable-build-diskimage-machine.yml)
