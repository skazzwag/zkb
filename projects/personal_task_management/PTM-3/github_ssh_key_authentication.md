## Step 1 - Generate new SSH key pair 

```
ssh-keygen -t ed25519 -C "your_email@example.com"
```
    
## Step 2 -  Add SSH key to SSH agent

```
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/<ssh-key-file-name>  # Only if given a passphrase!
```

## Step 3 - Copy the SSH public key

```
cat ~/.ssh/<ssh-key-file-name>.pub
```

## Step 4 - Add the SSH key to GitHub

1. Go to GitHub SSH Keys Settings.
2. Click New SSH Key.
3. Give it a title (e.g., "My Laptop").
4. Paste your public key into the "Key" field.
5. Click Add SSH Key.

## Step 5 - Add new key to `.ssh/config`

```
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/<ssh-key-file-name>
```

## Step 6 - Test the connection

```
ssh -T git@github.com
```

---

## Optional extras and notes

The steps above are the complete straightforward method and work on their own. Everything below is optional.

### Controlling key complexity

The `-b` (bits) flag of `ssh-keygen` controls key size, but only for some key types:

- `ed25519`: fixed at 256-bit (Curve25519), no bits to adjust. This is not a weakness: 256-bit Ed25519 is roughly equivalent in strength to ~3072-bit RSA.
- `rsa`: fully adjustable, e.g. `ssh-keygen -t rsa -b 3072` (or `-b 4096` for extra margin).
- `ecdsa`: adjustable curves (256/384/521 bits), rarely the best choice.

GitHub policy in effect since 14 October 2026:

- Newly uploaded RSA keys must be at least 3072 bits.
- RSA signatures using SHA-1 (the `ssh-rsa` signature type) are being removed on 13 January 2027; modern OpenSSH signs with SHA-2 (`rsa-sha2-256`/`rsa-sha2-512`) automatically.
- GitHub recommends `ed25519` for all new keys.

More bits rarely make you meaningfully safer: an `ed25519` or 3072-bit RSA key cannot be brute-forced. Real-world compromises come from stolen private key files, phished credentials, or leaked tokens, not from broken key math. An `ed25519` key with a passphrase (below) beats a bigger RSA key.

### Optional extra: protect the key with a passphrase

When Step 1 prompts "Enter passphrase", set a strong one. A stolen `~/.ssh/<ssh-key-file-name>` file is then useless on its own.

### Optional extra: cache the passphrase so you only enter it once

Step 2 starts `ssh-agent` manually, so the passphrase is asked again in each new terminal. To enter it once per session and then interact with GitHub freely (push, pull, fetch) on Ubuntu:

1. Extend the Step 5 block in `~/.ssh/config` so the key loads into the agent automatically on first use:

```
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/<ssh-key-file-name>
  AddKeysToAgent yes
```

2. Reuse a single persistent agent across all terminal sessions with `keychain`:

```
sudo apt install keychain
echo 'eval "$(keychain --eval --quiet --agents ssh ~/.ssh/<ssh-key-file-name>)"' >> ~/.bashrc
```

The first GitHub interaction of a session asks for the passphrase once; everything after that is passphrase-free until the next reboot. `keychain` is preferred over `eval "$(ssh-agent -s)"` in `~/.bashrc` because it reuses one agent instead of spawning a new one per shell.

`--quiet` (short form `-q`) makes keychain print only warnings, errors, and required prompts. This stops the "Found existing agent" message appearing every time a new terminal tab is opened, while the passphrase prompt still appears when genuinely needed. Optionally add `--quick` (`-Q`) as well: it skips re-verifying the key list when an agent is already running, so new tabs open faster and multiple tabs do not wait on each other.

To store the passphrase permanently instead, GNOME Keyring (Ubuntu desktop) can remember it and unlock it at login, trading a little security for convenience.

### Optional extra: hardware token

For the strongest protection, put the key on a hardware token (e.g. a YubiKey) so the private key never sits on disk.
