# SSH Connection Setup Guide

This guide provides step-by-step instructions to set up SSH key-based authentication between a client and server, allowing secure passwordless connections.

---

## Table of Contents
1. [Client Setup - Generate SSH Keys](#client-setup---generate-ssh-keys)
2. [Server Setup - Install and Configure OpenSSH](#server-setup---install-and-configure-openssh)
3. [Configuration - Add Public Key to Server](#configuration---add-public-key-to-server)
4. [Connect to Server](#connect-to-server)
5. [Optional - Create SSH Aliases](#optional---create-ssh-aliases)

---

## Client Setup - Generate SSH Keys

### Step 1: Generate the SSH Key Pair

On your local client machine, generate a public/private key pair using `ssh-keygen`:

```bash
ssh-keygen
```

### Step 2: Specify Key Storage Location

When prompted, enter the file path where you want to store the key files. Press Enter to use the default location (`~/.ssh/id_rsa`).

### Step 3: Set a Passphrase (Optional)

Enter a passphrase to protect your private key, or leave it empty for passwordless authentication.

### Result

Two files will be generated:
- **`id_rsa`** (or your chosen name) - Your **private key** (keep this secure, never share)
- **`id_rsa.pub`** - Your **public key** (this will be sent to the server)

---

## Server Setup - Install and Configure OpenSSH

### Step 1: Install OpenSSH

Update your package manager and install OpenSSH server and client:

```bash
sudo apt install openssh-client openssh-server
```

### Step 2: Verify SSH Daemon is Running

Check if the SSH daemon process (`sshd`) is running:

```bash
ps -A | grep sshd
```

If the process is not running, start the SSH service:

```bash
sudo systemctl start ssh.service
```

Or for some systems:

```bash
sudo systemctl start sshd.service
```

---

## Configuration - Add Public Key to Server

### Step 1: Add Your Public Key to the Server

On the server, add your client's public key to the authorized keys file:

```bash
cat >> ~/.ssh/authorized_keys < your_public_key.pub
```

Or manually copy the contents of your public key file into `~/.ssh/authorized_keys`.

### Step 2: Verify SSH Configuration File

Edit the SSH configuration file to ensure public key authentication is enabled:

```bash
sudo nano /etc/ssh/sshd_config
```

Make sure the following lines are uncommented (remove `#` if present):

```
PubkeyAuthentication yes
AuthorizedKeysFile      .ssh/authorized_keys
```

### Step 3: Restart SSH Service

Apply the configuration changes:

```bash
sudo systemctl restart ssh
```

---

## Connect to Server

### Option 1: Default Key Location

If you used the default SSH key location, simply connect using:

```bash
ssh username@server_address
```

**Example:**
```bash
ssh john@192.168.1.100
```

### Option 2: Custom Key Location

If you stored your private key in a custom location, specify it with the `-i` flag:

```bash
ssh -i /path/to/private_key username@server_address
```

**Example:**
```bash
ssh -i ~/.ssh/my_key john@192.168.1.100
```

---

## Optional - Create SSH Aliases

To simplify connections and avoid typing the username, address, and key path every time, create an SSH configuration alias.

### Step 1: Create SSH Config File

Create or edit the SSH config file on your **client machine**:

```bash
nano ~/.ssh/config
```

### Step 2: Add Alias Configuration

Add the following configuration:

```
Host my_server
    HostName 192.168.1.100
    User john
    IdentityFile ~/.ssh/id_rsa
```

Replace:
- `my_server` - The alias name you want to use
- `192.168.1.100` - Your server's IP address
- `john` - Your username on the server
- `~/.ssh/id_rsa` - Path to your private key

### Step 3: Connect Using Alias

Connect to your server using just the alias:

```bash
ssh my_server
```

---

## Summary

Your SSH connection is now configured! You can securely connect to your server using key-based authentication without needing to enter a password each time.

## DevOps Roadmap project

https://roadmap.sh/projects/ssh-remote-server-setup