# nifr/bootstrap

This repository provides an initial [`mise bootstrap`](https://mise.jdx.dev/bootstrap.html) configuration for new machines.

## TLDR

```bash
mise \
  -E 'sshd' \
  bootstrap \
    --from 'https://github.com/nifr/bootstraps.git'
```

## Prepare the target machine

```bash
sudo apt update
sudo apt install -y curl
sudo sh -c "curl --fail-with-body -sLo- 'https://github.com/jdx/mise/releases/download/v2026.12.2/mise-v2026.12.2-linux-x64' | install --owner=root --group=root --mode=755 /dev/stdin /usr/local/bin/mise"
```

## How does it work?

It clones to `$MISE_DATA_DIR/bootstrap-repo` — normally `~/.local/share/mise/bootstrap-repo` — unless you pass `--from-dir <DIR>` to choose another location.

The checkout stays there and is reused on later runs; `--update` fast-forwards it first.

You can append `?ref=<branch|tag|commit>` to the URL to check out a specific ref instead of the default branch.

This is distinct from `--adopt`, which clones into `$MISE_CONFIG_DIR` (defaults to `~/.config/mise`) instead.

## Operating Systems

<details>
<summary>Debian / Ubuntu</summary>

* install apt package `openssh-server`
* create folder `/etc/ssh/sshd_config.d`
* template `/etc/ssh/sshd_config` to load `/etc/ssh/sshd_config.d/*.sshd_config`
* template `sshd` configuration in `/etc/ssh/sshd_config.d/*.sshd_config`
* install my SSH public key(s) to `$HOME/.ssh/authorized_keys`
* enable and start the `sshd` systemd service

</details>

## SSHD Configuration

After a fresh installation of Ubuntu Desktop 26.10 the `openssh-server` package is **not** installed.

```bash
apt-cache policy openssh-server
```

<details>
<summary>Output

```yaml
openssh-server:
  Installed: (none)
  Candidate: 1:10.5p1-1ubuntu3.1
  Version table:
     1:10.5p1-1ubuntu3.1 500
        500 http://archive.ubuntu.com/ubuntu stonking-updates/main amd64 Packages
        500 http://security.ubuntu.com/ubuntu stonking-security/main amd64 Packages
     1:10.5p1-1ubuntu2 500
        500 http://archive.ubuntu.com/ubuntu stonking/main amd64 Packages
```

</details>

The default `/etc/ssh/sshd_config` looks as follows

```bash /etc/ssh/sshd_config
sudo cat /etc/ssh/sshd_config
Include /etc/ssh/sshd_config.d/*.conf
KbdInteractiveAuthentication no
UsePAM yes
X11Forwarding yes
PrintMotd no
AcceptEnv LANG LC_* COLORTERM NO_COLOR
Subsystem	sftp	/usr/lib/openssh/sftp-server
```
