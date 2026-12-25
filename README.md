# User-Account-Tools

Create and manage a hidden (built-in) Administrator account in Windows.

---

## ⚠️ Read this first

This repository **does not distribute a script any more**. The original
`useraccounttools.bat` was uploaded in May 2021 and deleted the same day; on
2026-12-25 the git history was rewritten, so the script and its hardcoded
password are no longer reachable through this repository. It should still not
be run:

- It hardcoded a **default password** for the built-in Administrator account.
  A published default password is not a password; anyone who finds this repo
  knows it.
- It wrote that password into a README as an example, which is how the number
  spread.

If you need this functionality, use the two commands below and set your own
password interactively. They do exactly what the old script did, without
committing a secret to a public repository.

---

## What the built-in Administrator actually is

During Windows setup, two accounts are created and hidden by default: a limited
Guest account and the built-in Administrator. The difference between a normal
administrator account and the built-in one is that the built-in account is
elevated and **does not prompt for UAC** — every program it runs has full admin
rights by default.

That is why it exists: it is a recovery account for when UAC itself is the thing
blocking you. It is hidden by default for a reason, and it is intended for
troubleshooting sessions, not for daily use.

---

## Enable it

Open an elevated command prompt (`Win+X` → *Terminal (Admin)*), then:

```bat
net user Administrator *
```

The `*` makes `net user` prompt for the password twice, so the password never
lands in a file, in shell history, or in a public repository.

To make the account usable it also has to be un-hidden from the logon screen —
either through `lusrmgr.msc` → Users → Administrator → untick *Account is
disabled*, or:

```bat
wmic useraccount where name="Administrator" set Disabled=false
```

## Disable it again when you are done

```bat
net user Administrator /active:no
```

Leaving it enabled is the part that gets people. An always-on, UAC-free
administrator account is the first thing malware looks for.

---

## Changing a password for an ordinary account

```bat
net user <username> *
```

---

## Notes

- These commands need elevation. Without it you get `System error 5`.
- On Home editions of Windows there is no `lusrmgr.msc`; use the commands.
- If the machine is domain-joined, the local built-in Administrator is managed by
  Group Policy (`Accounts: Rename administrator account`,
  `Accounts: Administrator account status`). Check with your domain admin before
  changing anything.

---

## License

MIT — see [LICENSE](LICENSE).
