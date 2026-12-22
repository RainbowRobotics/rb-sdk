# rb-sdk C++ SDK 0.12.10 (stable)

이 브랜치는 `0.12.10` 배포 산출물 보관용입니다 (apt 저장소 아님).
설치는 gh-pages APT 저장소를 쓰세요:

```bash
curl -fsSL https://rainbowrobotics.github.io/rb-sdk/rb-sdk-apt-repo.gpg.key | sudo gpg --dearmor -o /usr/share/keyrings/rb-sdk-apt.gpg
echo 'deb [signed-by=/usr/share/keyrings/rb-sdk-apt.gpg] https://rainbowrobotics.github.io/rb-sdk stable main' | sudo tee /etc/apt/sources.list.d/rb-sdk.list
sudo apt update && sudo apt install rainbow-rb-sdk-dev=0.12.10 rainbow-rb-sdk=0.12.10 rainbow-rb-zenoh-dev=0.12.10 rainbow-rb-zenoh=0.12.10
sudo apt install rainbow-rb-zenoh-dev=0.12.10 rainbow-rb-zenoh=0.12.10   # zenoh 클라이언트만 필요할 때
```

- release: https://github.com/RainbowRobotics/rb-sdk/releases/tag/0.12.10

## sha256
```
3e899ee4fc5444133ce22f531ce88078f146ba57cdbe5f8c2ad92b5dc9fea3be  ./rainbow-rb-sdk_0.12.10_amd64.deb
e8e604fe14445986a75ef5994770bc388cba8f245fbfc06f55fbb818619bc490  ./rainbow-rb-sdk_0.12.10_arm64.deb
30cb3256a9907bfe85316286d5ccb8f9f56ad48e4db65cd2707ef675c0af1d85  ./rainbow-rb-sdk-dev_0.12.10_amd64.deb
0a02c9b475a75c1b26b1bb6dde098df550d56ce6e0a611b4f556e2e51a3ac2ff  ./rainbow-rb-sdk-dev_0.12.10_arm64.deb
91aff9b5a21672f1046a599717526552694c13d43ed9037be0934c77c79dbb8a  ./rainbow-rb-zenoh_0.12.10_amd64.deb
99458a53c9580366ce4140974b3c8dd24e65ae337bb5f535db3e35e1b0e9a224  ./rainbow-rb-zenoh_0.12.10_arm64.deb
7b7340c777b511821a66cbcbfd0c53ce2cdaab90c7aee915b3747c92ff2ed7ab  ./rainbow-rb-zenoh-dev_0.12.10_amd64.deb
756977053c68a90b94c02cbad133d9a7abfc44d1d31b9eb2fc787cc40487dcf5  ./rainbow-rb-zenoh-dev_0.12.10_arm64.deb
f0a66f8f12b3d475660cea503f6da443e1fbc525ec427170131f69c995f1dbf6  ./rb-sdk-cpp-0.12.10-aarch64-unknown-linux-gnu.tar.gz
bca82ec3f614e70a0f3ed53fab9f7963a3820cc4bf1b0a33a0f6d93c6d5ad3d7  ./rb-sdk-cpp-0.12.10-x86_64-unknown-linux-gnu.tar.gz
0aac08cb98dec17236c92c079c436b754618cadf1f8b303aae92db930bc22d76  ./rb-sdk-cpp-0.12.10-x86_64-pc-windows-gnu.zip
```
