# rb-sdk C++ SDK 0.12.7 (stable)

이 브랜치는 `0.12.7` 배포 산출물 보관용입니다 (apt 저장소 아님).
설치는 gh-pages APT 저장소를 쓰세요:

```bash
curl -fsSL https://rainbowrobotics.github.io/rb-sdk/rb-sdk-apt-repo.gpg.key | sudo gpg --dearmor -o /usr/share/keyrings/rb-sdk-apt.gpg
echo 'deb [signed-by=/usr/share/keyrings/rb-sdk-apt.gpg] https://rainbowrobotics.github.io/rb-sdk stable main' | sudo tee /etc/apt/sources.list.d/rb-sdk.list
sudo apt update && sudo apt install rainbow-rb-sdk-dev=0.12.7 rainbow-rb-sdk=0.12.7 rainbow-rb-zenoh-dev=0.12.7 rainbow-rb-zenoh=0.12.7
sudo apt install rainbow-rb-zenoh-dev=0.12.7 rainbow-rb-zenoh=0.12.7   # zenoh 클라이언트만 필요할 때
```

- release: https://github.com/RainbowRobotics/rb-sdk/releases/tag/0.12.7

## sha256
```
3e65ea381f2b8b6f997c5189b192c7d8ada1f0fc86983a4fca936606f097074e  ./rainbow-rb-sdk_0.12.7_amd64.deb
410f20ea47bbd8c8ac842ab96359ad7ed0732107af470347bd9a9ea1792eb1bd  ./rainbow-rb-sdk_0.12.7_arm64.deb
2bf8ddac5ba83b3e985ffc4e7c25fec0067e9b423e1521276a0c1a23a9390a19  ./rainbow-rb-sdk-dev_0.12.7_amd64.deb
457d6d3630ebd7e72b7edc13fc5eff2276579191660d3eaa9b9faf780a914b99  ./rainbow-rb-sdk-dev_0.12.7_arm64.deb
71f7e79beeae22afa408287e49c864a14407d78ac69e40c27942473393ca25f7  ./rainbow-rb-zenoh_0.12.7_amd64.deb
ffd6adde900988b50bc5b479dbc5e520dcc4900036741cd9aaf50ba7831347ec  ./rainbow-rb-zenoh_0.12.7_arm64.deb
f38d0128581adef8d7ba21ef46002d575ee4f9d14f8e484134046faecdf4647e  ./rainbow-rb-zenoh-dev_0.12.7_amd64.deb
39e3e79173ab3c639305a8ca619419a4c6f0cd2bc5f68a572426a62ab6164735  ./rainbow-rb-zenoh-dev_0.12.7_arm64.deb
8f52b561e2017bbb8b3d9445d499d8e2d30759d4bb35a5fa2c4d342e14410688  ./rb-sdk-cpp-0.12.7-aarch64-unknown-linux-gnu.tar.gz
013de02cc29fe171170320532268e9d3a60c6c7b5d943e7b0883ddc383081529  ./rb-sdk-cpp-0.12.7-x86_64-unknown-linux-gnu.tar.gz
becd98b146be319dca3fdd9bef5caad0d1b153568d8856e6bd71ee98ffd79da8  ./rb-sdk-cpp-0.12.7-x86_64-pc-windows-gnu.zip
```
