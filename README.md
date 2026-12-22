# rb-sdk C++ SDK 0.12.8 (stable)

이 브랜치는 `0.12.8` 배포 산출물 보관용입니다 (apt 저장소 아님).
설치는 gh-pages APT 저장소를 쓰세요:

```bash
curl -fsSL https://rainbowrobotics.github.io/rb-sdk/rb-sdk-apt-repo.gpg.key | sudo gpg --dearmor -o /usr/share/keyrings/rb-sdk-apt.gpg
echo 'deb [signed-by=/usr/share/keyrings/rb-sdk-apt.gpg] https://rainbowrobotics.github.io/rb-sdk stable main' | sudo tee /etc/apt/sources.list.d/rb-sdk.list
sudo apt update && sudo apt install rainbow-rb-sdk-dev=0.12.8 rainbow-rb-sdk=0.12.8 rainbow-rb-zenoh-dev=0.12.8 rainbow-rb-zenoh=0.12.8
sudo apt install rainbow-rb-zenoh-dev=0.12.8 rainbow-rb-zenoh=0.12.8   # zenoh 클라이언트만 필요할 때
```

- release: https://github.com/RainbowRobotics/rb-sdk/releases/tag/0.12.8

## sha256
```
3a22ba6c53b9c9cdcbfcf5734c227b3428b413ab0c42594f07ea72c5b54d3398  ./rainbow-rb-sdk_0.12.8_amd64.deb
64372f2f11aa96a812e4a90c438123ce68ae80d892f281e49a218fc7564fe3d1  ./rainbow-rb-sdk_0.12.8_arm64.deb
3df4d88c0263fdfc45b94d06910e6e6172ed037e75face5aa87a7d4dfd6eabae  ./rainbow-rb-sdk-dev_0.12.8_amd64.deb
b89f832f6f14551593234c9f36e170675b64c7958373d0286050284edb0db2f3  ./rainbow-rb-sdk-dev_0.12.8_arm64.deb
915b282674feb2093975e057319fee99391d3bbc09247c5ebc4320c6c74fca4a  ./rainbow-rb-zenoh_0.12.8_amd64.deb
37ed5def0f8cea219a7bf467fe3a931f074e8d9e96c99aaa62868c631a2440b9  ./rainbow-rb-zenoh_0.12.8_arm64.deb
913690eab300ba68ac7c09eb5c2fc0e9d39faec496052917d68563e9e907c67c  ./rainbow-rb-zenoh-dev_0.12.8_amd64.deb
f116160d5701a67e8f0d1cf6368c1c31f904aefd89f548eefba0f36df67c58f2  ./rainbow-rb-zenoh-dev_0.12.8_arm64.deb
a37c93eedab468390a5bb6970ff6ade4f787095c9cedf0d5e1d694a028667ba4  ./rb-sdk-cpp-0.12.8-aarch64-unknown-linux-gnu.tar.gz
aae6f62721ff0ef473496d23c43acea11c8218a519a9c376442d82c319766da9  ./rb-sdk-cpp-0.12.8-x86_64-unknown-linux-gnu.tar.gz
84285d0e7ed68aca446dead29740dff212bf2719d58276d8b47dcd79e6df7e35  ./rb-sdk-cpp-0.12.8-x86_64-pc-windows-gnu.zip
```
