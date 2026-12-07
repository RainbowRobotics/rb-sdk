# rb-sdk C++ SDK 0.12.5 (stable)

이 브랜치는 `0.12.5` 배포 산출물 보관용입니다 (apt 저장소 아님).
설치는 gh-pages APT 저장소를 쓰세요:

```bash
curl -fsSL https://rainbowrobotics.github.io/rb-sdk/rb-sdk-apt-repo.gpg.key | sudo gpg --dearmor -o /usr/share/keyrings/rb-sdk-apt.gpg
echo 'deb [signed-by=/usr/share/keyrings/rb-sdk-apt.gpg] https://rainbowrobotics.github.io/rb-sdk stable main' | sudo tee /etc/apt/sources.list.d/rb-sdk.list
sudo apt update && sudo apt install rainbow-rb-sdk-dev=0.12.5 rainbow-rb-sdk=0.12.5 rainbow-rb-zenoh-dev=0.12.5 rainbow-rb-zenoh=0.12.5
sudo apt install rainbow-rb-zenoh-dev=0.12.5 rainbow-rb-zenoh=0.12.5   # zenoh 클라이언트만 필요할 때
```

- release: https://github.com/RainbowRobotics/rb-sdk/releases/tag/0.12.5

## sha256
```
0fc0606fe18325ee10cd627a2619b1e3bf737843c2d5428d5d1c299d7497fa7c  ./rainbow-rb-sdk_0.12.5_amd64.deb
83c8bbd58f81ce7424cec7b105c76721a3b3bc40226b777973ea04625dee7204  ./rainbow-rb-sdk_0.12.5_arm64.deb
ae7e81f0465d0915cfcb65d1320a9b655f1f17a4a1626783a9e642d2392e22db  ./rainbow-rb-sdk-dev_0.12.5_amd64.deb
d140717cbd017a0577ef4ef3bf41bfe92745911c875e2c527c087232584345eb  ./rainbow-rb-sdk-dev_0.12.5_arm64.deb
107895e3250bfb45d333d79b4469a7f1ce13e8b84a92893e01f40a461ae25da3  ./rainbow-rb-zenoh_0.12.5_amd64.deb
14c755905614376093dcd8fe29b3770471216916ebd674e8f20122bb78be5a23  ./rainbow-rb-zenoh_0.12.5_arm64.deb
37943010a5af6f774a9873410f3c5b9a85c770db260c4c8562a1f188290b3b5b  ./rainbow-rb-zenoh-dev_0.12.5_amd64.deb
23a399c86ea683345763392a160650d5b37bff3f1294ca637f1f602ff53ad9bf  ./rainbow-rb-zenoh-dev_0.12.5_arm64.deb
53484ac614c2ebd262af59afff4e807e24ce203963db871a91ca708af405d38e  ./rb-sdk-cpp-0.12.5-aarch64-unknown-linux-gnu.tar.gz
cc1b2eeb9a6ddad0ac50549c705151b359e80ed3040bce55c382e35c07d34001  ./rb-sdk-cpp-0.12.5-x86_64-unknown-linux-gnu.tar.gz
e46f0283ff96988b7cad643306d7a09214bb3ba5851f13630fccc7ed54428e22  ./rb-sdk-cpp-0.12.5-x86_64-pc-windows-gnu.zip
```
