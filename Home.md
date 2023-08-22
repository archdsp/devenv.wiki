# GPG Setting
## export ssh format key
```sh
gpg --export-ssh-key --armor <key-id>
```
### specific public key export
```sh
gpg --export-ssh-key --armor <key-id>!
```
## gpg-agent kill
```sh
gpgconf --kill gpg-agent
```
## Troubleshooting
### `ssh-add -L` shows `The agent has no identities.`
1. Check newline character is ^M(\r\n) especially when using window.
2. Check ssh support option is enabled and key is properly listed
```sh
gpg-connect-agent "keyinfo --ssh-list" /bye
```