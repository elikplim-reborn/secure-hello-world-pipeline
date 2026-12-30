# Troubleshooting: Server Hardening

## 1. A new client user could log in with a password

- **Symptom:** a new user on Kali was asked for the server's password and got in with it.
- **Cause:** the server still allowed password authentication.
- **Fix:** set these on the server, then restart SSH:

```
PasswordAuthentication no
KbdInteractiveAuthentication no
```

- **Test:** a user without a key should get `Permission denied (publickey)`.

## 2. Configuration changes did not apply

- **Symptom:** edits to `sshd_config` had no effect.
- **Cause:** the settings were still commented out with `#`.
- **Fix:** removed the `#` and restarted SSH.

## 3. Connection refused

- **Symptom:** Kali could not connect to the server.
- **Cause:** the SSH service was not active.
- **Fix:** enabled and started it:

```bash
sudo systemctl enable --now ssh
```

## 4. SSH service failed to start

- **Symptom:** `systemctl status ssh` showed `failed`.
- **Diagnosis:**

```bash
sudo sshd -t
```

- **Cause:** `AllowUsers` and `DenyUsers` had no usernames.
- **Fix:** commented out the empty lines or added a valid username, then restarted SSH.
