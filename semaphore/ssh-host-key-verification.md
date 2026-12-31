# SSH Host Key Not Checked by the Built-in Git Client of Semaphore UI

## Summary

Semaphore UI runs Ansible, Terraform and shell tasks from a web interface. It gets the scripts for these tasks from Git repositories. With the built-in Git client (`go_git`), Semaphore accepts any SSH host key, even if the administrator requires strict checking. Someone on the network path can pose as the Git server and deliver their own scripts, which Semaphore then runs.

---

## Metadata

| Field              | Value |
|--------------------|-------|
| CVE ID             | Not assigned yet |
| Supplier           | Semaphore UI |
| Product            | Semaphore UI ([semaphoreui/semaphore](https://github.com/semaphoreui/semaphore)) |
| Vulnerability Type | CWE-322: Key Exchange without Entity Authentication |
| Affected Component | `GoGitClient.getAuthMethod()` in `db_lib/GoGitClient.go` |
| Affected Versions  | Tested in `2.18.5`, `2.18.31`, `2.19.21` and `2.20.26` (the newest release on 31 December 2026). Older versions were not tested |
| Patched Version    | None as of 31 December 2026 |
| Credits            | Katriel Moses (finder) |

---

## Vulnerability Details

### Root Cause

`getAuthMethod()` prepares the SSH login for every remote operation of the built-in client: clone, pull, fetch and the list of branches. It sets the host key callback to `ssh2.InsecureIgnoreHostKey()`, a function that accepts every key.

Semaphore 2.20 has settings for this check: `ssh.strict_host_key_checking` and `ssh.known_hosts_file`. Only the external client (`cmd_git`) uses them. `GoGitClient` does not read them and does not write a warning, so an administrator who sets `yes` gets no protection.

### Affected Component

`db_lib/GoGitClient.go`, line 73 (v2.20.26). The external client gets its options from `gitHostKeyCheckingOpts()` in `pkg/ssh/agent.go`.

### Vulnerable Code

```go
publicKey, sshErr := ssh.NewPublicKeys(r.Repository.SSHKey.SshKey.Login, []byte(sshKeyBuff), r.Repository.SSHKey.SshKey.Passphrase)

if sshErr != nil {
    return nil, sshErr
}
publicKey.HostKeyCallback = ssh2.InsecureIgnoreHostKey()
```

---

## Proof of Concept

I used the official Linux binary of 2.20.26 in a container, with two OpenSSH servers that each have a Git repository with the file `deploy.sh`. One is the real server of the company, the other belongs to the attacker. A Bash task in Semaphore clones the repository with an SSH key and runs `deploy.sh`. Semaphore has the strictest settings:

```json
"git_client": "go_git",
"ssh": {
  "strict_host_key_checking": "yes",
  "known_hosts_file": "/data/known_hosts"
}
```

`known_hosts` contains the key of the real server. After the first run, I pointed the name `git.corp.example` at the attacker inside the test network and deleted the local checkout. On a real network, this step would need something like DNS or ARP spoofing, or control of a router. For the test, the attacker's server knew the public key of the deploy key. A real attacker would use an SSH server that accepts every key. In my container Semaphore runs as root, so the script does too.

![Figure 1: Semaphore UI 2.20.26 with go_git. The host key is different and not in known_hosts, but the task clones the attacker's repository and runs the script](./assets/hostkey-go_git.png)

The external client with the same settings refuses the wrong key:

![Figure 2: The same steps with cmd_git. The task stops with a host key error. The repeated attempts are cut](./assets/hostkey-cmd_git.png)

The test with `go_git` gives the same result in 2.18.5, 2.18.31 and 2.19.21.

---

## Impact

The attacker decides what the task runs. The script has the rights of the Semaphore process and gets the secrets that the task uses, such as passwords, cloud keys and the SSH keys for the managed servers. The private key of the repository itself is not sent in an SSH login.

Limits:

- `git_client` must be set to `go_git`. The default is `cmd_git`.
- The repository must use SSH with a key.
- The attacker must be able to intercept or redirect the connection between Semaphore and the Git server.

The external client has a related weakness: `ssh.strict_host_key_checking` is `no` by default, so it does not check the host key either until an administrator changes this. With `yes` and a `known_hosts` file, it refuses a wrong key.

---

## Fix

There is no fixed version as of 31 December 2026. `GoGitClient` should use the same settings as the external client. The library already has the function for it:

```go
import "golang.org/x/crypto/ssh/knownhosts"

callback, err := knownhosts.New(util.Config.Ssh.KnownHostsFile)
if err != nil {
    return nil, err
}
publicKey.HostKeyCallback = callback
```

Until then, use the external client with a strict check:

```json
"git_client": "cmd_git",
"ssh": {
  "strict_host_key_checking": "yes",
  "known_hosts_file": "/etc/semaphore/known_hosts"
}
```

---

## Timeline

| Date | Event |
|------|-------|
| 29 June 2026 | VulnCheck reported the finding to the Semaphore UI maintainers, with a disclosure deadline of 120 days |
| 8 July, 31 July, 18 September 2026 | VulnCheck asked again, no reply |
| 27 October 2026 | Disclosure deadline passed without a fix |
| 29 October 2026 | The reserved IDs of the report (CVE-2026-58118 to CVE-2026-58120) were rejected because no public reference existed |
| 31 December 2026 | Tested again: the problem is still in the newest version. Published here |

---

## References

- [GoGitClient.go in v2.20.26](https://github.com/semaphoreui/semaphore/blob/v2.20.26/db_lib/GoGitClient.go#L42-L88)
- [agent.go in v2.20.26](https://github.com/semaphoreui/semaphore/blob/v2.20.26/pkg/ssh/agent.go#L219-L238)
- [GoGitClient.go in v2.18.5](https://github.com/semaphoreui/semaphore/blob/v2.18.5/db_lib/GoGitClient.go)
- [semaphoreui/semaphore](https://github.com/semaphoreui/semaphore)
