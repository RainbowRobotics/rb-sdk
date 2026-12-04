# rb-sdk C++ SDK 0.12.3 (stable)

이 브랜치는 `0.12.3` 배포 산출물 보관용입니다 (apt 저장소 아님).
설치는 gh-pages APT 저장소를 쓰세요:

```bash
curl -fsSL https://rainbowrobotics.github.io/rb-sdk/rb-sdk-apt-repo.gpg.key | sudo gpg --dearmor -o /usr/share/keyrings/rb-sdk-apt.gpg
echo 'deb [signed-by=/usr/share/keyrings/rb-sdk-apt.gpg] https://rainbowrobotics.github.io/rb-sdk stable main' | sudo tee /etc/apt/sources.list.d/rb-sdk.list
sudo apt update && sudo apt install rainbow-rb-sdk-dev=0.12.3 rainbow-rb-sdk=0.12.3 rainbow-rb-zenoh-dev=0.12.3 rainbow-rb-zenoh=0.12.3
sudo apt install rainbow-rb-zenoh-dev=0.12.3 rainbow-rb-zenoh=0.12.3   # zenoh 클라이언트만 필요할 때
```

- release: https://github.com/RainbowRobotics/rb-sdk/releases/tag/0.12.3

## sha256
```
5c7f3f90ee2c628e86582affbf380607a02b4fc59cfffca8eb74a60210680942  ./rainbow-rb-sdk_0.12.3_amd64.deb
90d592849d47104f0160b703394a7db82529d42182756cba50156809959e74ef  ./rainbow-rb-sdk_0.12.3_arm64.deb
6cda36a8096ab00ebf5a3605f7d2f038054582ce304771b7df0df81b48622006  ./rainbow-rb-sdk-dev_0.12.3_amd64.deb
c17988f7bbbd68e0ba298e20f47b362b41b0cf01895d3ae053ef7dde6d4c6dcd  ./rainbow-rb-sdk-dev_0.12.3_arm64.deb
9a23fd62ac114e7751ec416defd157936cbf29379cd813d73035c6aaa896bd30  ./rainbow-rb-zenoh_0.12.3_amd64.deb
ff34975cf3f6013c81ea05de989119f43c966d64534fa635e9ea80ebe747bf3d  ./rainbow-rb-zenoh_0.12.3_arm64.deb
dbe2aad061485ef4aa2eab4d20cde739208998ed6f34aaa9387f4748269fc7a8  ./rainbow-rb-zenoh-dev_0.12.3_amd64.deb
13f7cc49e5c86a48d1a39acf237b05d4fd4e982719f1166fe40a4683918f1027  ./rainbow-rb-zenoh-dev_0.12.3_arm64.deb
ef279c3161a022fd2563243d59cd87a041f9c3ce1cb440c2a46b8e4456eb85be  ./rb-sdk-cpp-0.12.3-aarch64-unknown-linux-gnu.tar.gz
1d028fbffab52bd9033bd28ca90d40328840f5bb439916ea7a17cd3bbba8d538  ./rb-sdk-cpp-0.12.3-x86_64-unknown-linux-gnu.tar.gz
492c8ea621b0ecd4792ca3c1a6688722fbd4a509b893076c831a6cec8f68f4d2  ./rb-sdk-cpp-0.12.3-x86_64-pc-windows-gnu.zip
```
