# jisu | macOS · Ubuntu

0.4.0: [방향키·Space 선택 설치와 삭제](https://archdsp.github.io/devenv/docs/#packages), 기존 설정 부분 변경과 14일 업데이트 안내를 지원합니다.

[설치와 관리](JISU) · [설치 영상](https://archdsp.github.io/devenv/jisu-demo.mp4) · [릴리스](https://github.com/archdsp/devenv/releases)

처음에는 `jisu setup`, 평소에는 `jisu --tui` 또는 `jisu-status`를 실행하세요.

0.3.0부터 `cha suyeon`으로 설정하면 `suyeon`, `suyeon-status`, `scat`을 추천합니다.
[개인·회사 Git 분리](https://archdsp.github.io/devenv/docs/#profiles)와 [날짜·계정별 명령 기록](https://archdsp.github.io/devenv/docs/#history)을 확인하세요.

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
### `ssh-add -L` or `ssh -T` shows `error fetching identities: agent refused operation`
1. Make ssh key via keygen.
2. Use ssh-add to add the generated key.
3. Enter the GPG Agent Pinentry
4. Remove keygrip in sshcontrol file.
5. Check ssh-add show `The agent has no identities.`
6. Add keygrip and test.
