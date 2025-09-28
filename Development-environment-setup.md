There are multiple ways of working with RISC-V repo:
1. Using WSL (Windows Subsystem for Linux) on Windows
2. Using a Linux distro
3. Using a devcontainer

While its also possible to use Quartus ecosystem on Windows to build the project, it is currently
not officially suported.

## Prerequisites

<details>
<summary>WSL</summary>

For setup instructions, see [WSL Onboarding](WSL-onboarding)

</details>

<details>
<summary>Linux</summary>
</details>

<details>
<summary>Devcontainer</summary>
</details>

## Installing dependencies

This subsection applies to those using WSL or Linux to interact with the RISC-V repo. Those using
devcontainer already have everything setup.

This doc assumes you are using a recent Ubuntu (e.g. 22.04); if you are using another distro
you can probably figure out how to modify the instructions accordingly.

1. Update your system
   ```bash
   sudo apt update
   sudo apt upgrade -y
   ```
2. Install some essentials
   ```bash
   sudo apt update
   sudo apt install -y \
     man make build-essential git zsh vim curl wget procps gnupg gnupg2 ca-certificates zip \
     software-properties-common autoconf gperf gcc g++ bison flex \
     python3 python3-pip python3-venv libpython3-dev unzip
   ```
3. (optional) [Set up
   `oh-my-zsh`](https://github.com/ohmyzsh/ohmyzsh?tab=readme-ov-file#basic-installation)
4. Biuld Icarus Verilog
   ```bash
   ICARUS_SRC_TAR="v12_0.tar.gz"
   ICARUS_SRC_URL="https://github.com/steveicarus/iverilog/archive/refs/tags/${ICARUS_SRC_TAR}"
   ICARUS_SRC_HASH='a68cb1ef7c017ef090ebedb2bc3e39ef90ecc70a3400afb4aa94303bc3beaa7d  v12_0.tar.gz'

   cd /tmp
   wget "${ICARUS_SRC_URL}"
   echo "${ICARUS_SRC_HASH}" | sha256sum -c
   tar -xzf "${ICARUS_SRC_TAR}"
   cd iverilog-*
   sh autoconf.sh
   ./configure
   make -j"$(nproc)"
   make check
   sudo make install
   cd ..
   rm -rf iverilog-* "${ICARUS_SRC_TAR}"

   # quick sanity check
   iverilog -V
   ```

### Smoke test

Run the following command while in the RISC-V repo and make sure that you don't see any errors:
```bash
make run_tb
```
