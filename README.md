# rb-sdk C++ SDK 0.12.9 (stable)

이 브랜치는 `0.12.9` 배포 산출물 보관용입니다 (apt 저장소 아님).
설치는 gh-pages APT 저장소를 쓰세요:

```bash
curl -fsSL https://rainbowrobotics.github.io/rb-sdk/rb-sdk-apt-repo.gpg.key | sudo gpg --dearmor -o /usr/share/keyrings/rb-sdk-apt.gpg
echo 'deb [signed-by=/usr/share/keyrings/rb-sdk-apt.gpg] https://rainbowrobotics.github.io/rb-sdk stable main' | sudo tee /etc/apt/sources.list.d/rb-sdk.list
sudo apt update && sudo apt install rainbow-rb-sdk-dev=0.12.9 rainbow-rb-sdk=0.12.9 rainbow-rb-zenoh-dev=0.12.9 rainbow-rb-zenoh=0.12.9
sudo apt install rainbow-rb-zenoh-dev=0.12.9 rainbow-rb-zenoh=0.12.9   # zenoh 클라이언트만 필요할 때
```

- release: https://github.com/RainbowRobotics/rb-sdk/releases/tag/0.12.9

## sha256
```
87e3a6fc415a5c676fdd214612f5a89dba1e9d035276e562058f3a0f79105673  ./rainbow-rb-sdk_0.12.9_amd64.deb
18e8bea5b09270f78bb7dfea8cf80cc186d35f884ad48e552c46a96f8f2de8f4  ./rainbow-rb-sdk_0.12.9_arm64.deb
7f663eb915dd0bebcec20aa4d70958e8f3bc56cb28a5301a82c0beac997e5627  ./rainbow-rb-sdk-dev_0.12.9_amd64.deb
2d3b108bc91497d7ed08e40ea72b7383eaa86a69a6ab14778af98255c9980c71  ./rainbow-rb-sdk-dev_0.12.9_arm64.deb
004cfbe98ae5c8d4426749c2d2b58c7c71e93dbe89225f981ffd5f32b9b15615  ./rainbow-rb-zenoh_0.12.9_amd64.deb
4f83da598a6cb7f036277ad24adf03d12f38085a6fbf8006d5fa9fc391da8b82  ./rainbow-rb-zenoh_0.12.9_arm64.deb
c3b2c005ada0c341cdbf9d7447ea68ecd814db9ee4e0804605e7f9bf6a92a9b0  ./rainbow-rb-zenoh-dev_0.12.9_amd64.deb
7f9fa161baac117f491b18e1e36fd70e94589ad0f950cd9f43ae304866497617  ./rainbow-rb-zenoh-dev_0.12.9_arm64.deb
b45f140fbdad7c453d203ef3d0bde0ace1ea444f603a746060cb00582d2b2638  ./rb-sdk-cpp-0.12.9-aarch64-unknown-linux-gnu.tar.gz
67b04f33383f3d5cbb184a4c5baf554db91b0a8c2e8842edb103c6c8f1c0641c  ./rb-sdk-cpp-0.12.9-x86_64-unknown-linux-gnu.tar.gz
ffe923163cf45f6329217ff339eeac47b4d054fef54bab4d0b5253930a4368ab  ./rb-sdk-cpp-0.12.9-x86_64-pc-windows-gnu.zip
```
