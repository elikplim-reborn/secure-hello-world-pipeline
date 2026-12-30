# Procedure: Server Hardening

Replace `user`, `SERVER_IP` and `PORT` with your own values.

## 1. Back up the SSH configuration (server)

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
```

Also take a VM snapshot.

## 2. Set up key authentication (client)

```bash
ssh-keygen -t ed25519
ssh-copy-id user@SERVER_IP
ssh user@SERVER_IP
```

## 3. Harden SSH (server)

Edit `/etc/ssh/sshd_config`:

```
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
AllowAgentForwarding no
AllowTcpForwarding no
```

## 4. Configure the firewall (server)

```bash
sudo ufw allow PORT/tcp
sudo ufw enable
sudo ufw status verbose
```

## 5. Validate and apply (server)

```bash
sudo sshd -t
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
sudo systemctl restart ssh
```

## 6. Verify (client)

```bash
ssh -p PORT user@SERVER_IP
nmap -p PORT SERVER_IP
```
