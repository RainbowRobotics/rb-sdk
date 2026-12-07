# rb-sdk C++ SDK 0.12.6 (stable)

이 브랜치는 `0.12.6` 배포 산출물 보관용입니다 (apt 저장소 아님).
설치는 gh-pages APT 저장소를 쓰세요:

```bash
curl -fsSL https://rainbowrobotics.github.io/rb-sdk/rb-sdk-apt-repo.gpg.key | sudo gpg --dearmor -o /usr/share/keyrings/rb-sdk-apt.gpg
echo 'deb [signed-by=/usr/share/keyrings/rb-sdk-apt.gpg] https://rainbowrobotics.github.io/rb-sdk stable main' | sudo tee /etc/apt/sources.list.d/rb-sdk.list
sudo apt update && sudo apt install rainbow-rb-sdk-dev=0.12.6 rainbow-rb-sdk=0.12.6 rainbow-rb-zenoh-dev=0.12.6 rainbow-rb-zenoh=0.12.6
sudo apt install rainbow-rb-zenoh-dev=0.12.6 rainbow-rb-zenoh=0.12.6   # zenoh 클라이언트만 필요할 때
```

- release: https://github.com/RainbowRobotics/rb-sdk/releases/tag/0.12.6

## sha256
```
c407ce048f577187d92ec98d95641c4fa87e8ee48c2bfae6ea4d607256a456aa  ./rainbow-rb-sdk_0.12.6_amd64.deb
3ef55199e9a82e5bd2f09fb3a74396c67e8727c4d97d68e41a63bb0f40c3d5ff  ./rainbow-rb-sdk_0.12.6_arm64.deb
177d43a81b84e488701883b2a8c8f69ad12ae4d01d696dd70bcea8141c24eb61  ./rainbow-rb-sdk-dev_0.12.6_amd64.deb
c6a4af212800ae5cbed755b220500e9340524b95a9b23e26ba168c2486ac687c  ./rainbow-rb-sdk-dev_0.12.6_arm64.deb
f5dab70db8deaafd26a177a999ecf721b7f9a6503a933beb0755c23e7762e2dc  ./rainbow-rb-zenoh_0.12.6_amd64.deb
c3247e7b8a4e7c411d9d06dae0cd920c2a67fa07ff0813c98aca9c52555347a6  ./rainbow-rb-zenoh_0.12.6_arm64.deb
33f5579c81b8297deac542527958e9b934fe3484e34f013979bc8e2ca5d5882f  ./rainbow-rb-zenoh-dev_0.12.6_amd64.deb
690d0d5cb9642ed796e907bd7ecb4f1bc9ab44f1323300330e177ffc5ac44ca2  ./rainbow-rb-zenoh-dev_0.12.6_arm64.deb
c06b22381f343cb7897fb10833766a735e4ca9c50312f7a8c75c893f96c14e00  ./rb-sdk-cpp-0.12.6-aarch64-unknown-linux-gnu.tar.gz
781bd49fb2544e26b1d8534636637e6f56191c6dba4dca363b0bd427f780c3d2  ./rb-sdk-cpp-0.12.6-x86_64-unknown-linux-gnu.tar.gz
1d82d48dde1083f23057158d3e225cc692fb752ea136e6ad5099d0ee2fe26215  ./rb-sdk-cpp-0.12.6-x86_64-pc-windows-gnu.zip
```
