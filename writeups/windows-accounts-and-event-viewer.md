# Windows Accounts and Event Viewer (TryHackMe)

## What I learned
- How to check Windows accounts, read logs, spot suspicious logins, and disable an account.

## User accounts
- A user account = username + password.
- Standard user (Users group): limited access.
- Administrator (Administrators group): full control.
- Built-in accounts Administrator and Guest are usually disabled. If they suddenly become active, it is suspicious.
- Old accounts stay on the machine when people leave, so they should be checked.

## Tools
- Local Users and Groups: shows all accounts, and which groups they belong to.
- Event Viewer: the machine's diary. It records events, and each has an Event ID.

## Important Event IDs
- 4624: successful login
- 4625: failed login (many in a row = possible brute force)
- 4720: account created
- 4732: someone added to a group (for example, Administrators)

These IDs are for Windows only.

## How to spot a suspicious account or login
- A new account that nobody approved
- An unknown account with admin rights
- A login at an odd time
- A built-in account suddenly active
- Many failed logins, then a success

## How to disable an account
1. Open Local Users and Groups, then Users.
2. Right-click the account, then Properties.
3. Tick "Account is disabled" on the General tab.
4. Click Apply, then OK.

Disable instead of delete, so the history stays for the investigation.

## My own words
(Write 1 or 2 sentences here about what you found interesting.)
