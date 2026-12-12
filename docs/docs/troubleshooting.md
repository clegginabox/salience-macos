# Troubleshooting

## Salience won't open / "developer cannot be verified"

Salience is shipped unsigned during early-adopter releases, so macOS Gatekeeper will block the first launch.

The fix:

1. Right-click Salience in **Applications**, choose **Open**, confirm in the dialog.
2. If macOS still refuses, open **System Settings → Privacy & Security**. Scroll to the message about Salience being blocked and click **Open Anyway**.
3. Once you've launched it once, subsequent launches work normally.

When Salience is signed and notarised this step will go away. Track progress at [issues](https://github.com/clegginabox/salience-macos/issues).

## My PRs or tickets aren't appearing

1. For pull requests, check the project has a GitHub account chosen in **Project settings → Overview → Source**. A project without one shows **unbound — pull requests and CI won't sync**.
2. For Jira tickets, check the ticket's board is ticked under **Included boards** in **Project settings → Jira**.
3. Check the **Sync status** tile. It shows a row for each kind of data and whether its last sync failed.
4. Check **Network Inspector**. If requests return 401 or 403, the token is wrong or has expired.
5. Confirm the project's git remote points at `github.com`. From the project root: `git remote -v`.

Each [integration guide](/docs/integrations/) has its own troubleshooting section.

## "Authentication failed" when adding a token

- **GitHub:** `Token not stored: it grants more than Salience needs` means your classic token has scopes Salience doesn't need. The message lists them. Create a fine-grained token, or a classic token with only `repo`. If an account shows **Reconnect required**, GitHub rejected the token, usually because it expired or was revoked. Disconnect it, create a new token and connect again. Then choose the account again for each project. See [GitHub](/docs/integrations/github#troubleshooting).
- **Jira:** the token is paired with your email. The email must be the one on the Atlassian account that created the token. See [Jira](/docs/integrations/jira#troubleshooting).

## Salience is using a lot of CPU

The most common cause is a very large repository being scanned on first add. Wait 30-60 seconds.

If it persists, [open an issue](https://github.com/clegginabox/salience-macos/issues) with the repo size (`du -sh .git`) and the number of branches (`git branch -a | wc -l`).

## I see a host I don't recognise in Network Inspector

That's a bug — please [open an issue](https://github.com/clegginabox/salience-macos/issues) with a screenshot or copy of the request details.

## Local data can't be opened {#data-unreadable}

Salience encrypts its local data with a key it keeps in your keychain. The data is `salience.db`: projects, pages, layouts, timer history and connector credentials. This screen means the file is there, but your keychain has no key that opens it. Salience leaves the file untouched.

It usually follows a change underneath the keychain:

- **macOS:** the login keychain was reset, for example by resetting your password rather than changing it. macOS keeps the old keychain as `login_renamed_1.keychain-db`.
- **Linux:** a different Secret Service answered, for example GNOME Keyring in one desktop session and KWallet in another, or the wallet was recreated.
- The keychain entry was deleted, or the data folder was copied from another machine.

Quit Salience, then do one of the following.

### Restore the original key

Find the keychain that still has the entry for service `clegginabox.salience`, account `db-encryption-key`. Copy the key into the keychain Salience uses now. Salience accepts the key as 64 hex characters.

**macOS**, from a renamed login keychain:

```bash
security unlock-keychain ~/Library/Keychains/login_renamed_1.keychain-db
security find-generic-password -s clegginabox.salience -a db-encryption-key -g \
  ~/Library/Keychains/login_renamed_1.keychain-db 2>&1 | grep '^password:'
```

- `password: "…"` with 64 hex characters inside the quotes: those characters are the key.
- `password: 0x…`: a key written by an older version as raw bytes. The key is the 64 hex digits after `0x`.

Write it to your current login keychain:

```bash
security add-generic-password -U -s clegginabox.salience -a db-encryption-key -w '<64 hex characters>'
```

When Salience next starts, macOS asks whether it may use the item. Choose **Always Allow**.

**Linux:** log in to the desktop session where Salience last worked, so that its keyring answers, and read the key:

```bash
secret-tool lookup service clegginabox.salience username db-encryption-key
```

If that prints 64 hex characters, that is the key. If it prints unreadable bytes, the key was written by an older version as raw bytes; add `| xxd -p -c 64` to the command to get it as hex.

Then, in the session where Salience can't open its data, store it:

```bash
printf %s '<64 hex characters>' | secret-tool store --label='Salience database key' \
  service clegginabox.salience username db-encryption-key target default application rust-keyring
```

Start Salience again.

### Start fresh

If the original key is gone, the data can't be recovered. Move the files aside rather than deleting them, in case the key turns up later:

```bash
# macOS
cd "$HOME/Library/Application Support/clegginabox.salience"
# Linux
cd ~/.local/share/clegginabox.salience

dest="unreadable-$(date +%Y%m%d-%H%M%S)"
mkdir "$dest" && mv salience.db* "$dest/"
```

Each run moves the files into a new folder, so repeating it never overwrites an earlier copy.

Start Salience again. It begins with no projects, pages or connected accounts. To go back to the old data, restore its key as above and move the files from that folder back.

## Reset everything

To start clean (this deletes all credentials, projects, and preferences):

```bash
rm -rf "$HOME/Library/Application Support/clegginabox.salience"
rm "$HOME/.salience/preferences.json"
```

Then relaunch Salience. You'll need to re-add projects and re-paste tokens.

## Still stuck?

[Open an issue](https://github.com/clegginabox/salience-macos/issues) with steps to reproduce and what you've already tried.
