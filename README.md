# rb-sdk C++ SDK 0.12.11 (stable)

이 브랜치는 `0.12.11` 배포 산출물 보관용입니다 (apt 저장소 아님).
설치는 gh-pages APT 저장소를 쓰세요:

```bash
curl -fsSL https://rainbowrobotics.github.io/rb-sdk/rb-sdk-apt-repo.gpg.key | sudo gpg --dearmor -o /usr/share/keyrings/rb-sdk-apt.gpg
echo 'deb [signed-by=/usr/share/keyrings/rb-sdk-apt.gpg] https://rainbowrobotics.github.io/rb-sdk stable main' | sudo tee /etc/apt/sources.list.d/rb-sdk.list
sudo apt update && sudo apt install rainbow-rb-sdk-dev=0.12.11 rainbow-rb-sdk=0.12.11 rainbow-rb-zenoh-dev=0.12.11 rainbow-rb-zenoh=0.12.11
sudo apt install rainbow-rb-zenoh-dev=0.12.11 rainbow-rb-zenoh=0.12.11   # zenoh 클라이언트만 필요할 때
```

- release: https://github.com/RainbowRobotics/rb-sdk/releases/tag/0.12.11

## sha256
```
f4fa780298c9bbd82c8653d9f348b1800c8105042b3c6be2980abdf06be1b12c  ./rainbow-rb-sdk_0.12.11_amd64.deb
b096f1ff86a2724cc53a399b8f57f4ac078fe15e0998ceb3515275e84f4a0dfb  ./rainbow-rb-sdk_0.12.11_arm64.deb
024d3e40caf3889c1ba0f0ab92b4abfdda9053cdedffd5c7269e0be9367544ea  ./rainbow-rb-sdk-dev_0.12.11_amd64.deb
8ad28bb569d87aa7b3f508dce47ad1b4ddc56669594dea69b9928b089043e3f8  ./rainbow-rb-sdk-dev_0.12.11_arm64.deb
d47d85b90ec6f5afbc8ed2d1c221c339f35d0a78ace57db272ed5cf2cd64a963  ./rainbow-rb-zenoh_0.12.11_amd64.deb
319da38032374b8bb8cda01ad1485398c8178bbc51d207cd3496ab31489f6381  ./rainbow-rb-zenoh_0.12.11_arm64.deb
fcb6634ceecd1a19b58c41f00e93cdb045a03968f5de80c09d8110441601a5a6  ./rainbow-rb-zenoh-dev_0.12.11_amd64.deb
bee2fe067ab3d805e7c7d53e31e8cc074a8272504133dceb5519dfcca33d7766  ./rainbow-rb-zenoh-dev_0.12.11_arm64.deb
d38cb7fb1345576a40bf89c0ba98aa669a6db948eb19f0057370309b671d890c  ./rb-sdk-cpp-0.12.11-aarch64-unknown-linux-gnu.tar.gz
a4ff8d823fb78a202756e086fcfdd1cedc1f5c689d7d83135fc833908e3764c3  ./rb-sdk-cpp-0.12.11-x86_64-unknown-linux-gnu.tar.gz
88810ff11483896ed1d71f82da5c8f7d70d35c7c8e58380449426901fe9a8259  ./rb-sdk-cpp-0.12.11-x86_64-pc-windows-gnu.zip
```
