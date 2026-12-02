# rb-sdk C++ SDK 0.12.2 (stable)

이 브랜치는 `0.12.2` 배포 산출물 보관용입니다 (apt 저장소 아님).
설치는 gh-pages APT 저장소를 쓰세요:

```bash
curl -fsSL https://rainbowrobotics.github.io/rb-sdk/rb-sdk-apt-repo.gpg.key | sudo gpg --dearmor -o /usr/share/keyrings/rb-sdk-apt.gpg
echo 'deb [signed-by=/usr/share/keyrings/rb-sdk-apt.gpg] https://rainbowrobotics.github.io/rb-sdk stable main' | sudo tee /etc/apt/sources.list.d/rb-sdk.list
sudo apt update && sudo apt install rainbow-rb-sdk-dev=0.12.2 rainbow-rb-sdk=0.12.2 rainbow-rb-zenoh-dev=0.12.2 rainbow-rb-zenoh=0.12.2
sudo apt install rainbow-rb-zenoh-dev=0.12.2 rainbow-rb-zenoh=0.12.2   # zenoh 클라이언트만 필요할 때
```

- release: https://github.com/RainbowRobotics/rb-sdk/releases/tag/0.12.2

## sha256
```
bff3921392048b7249df8ad13fa43d897b9fbab4e6fdaa1dd34c4acb25249b5b  ./rainbow-rb-sdk_0.12.2_amd64.deb
95dfb9f9b3aca4f28137635b1bf57ddd26b9d1789fedbacdcb07c95e27a640cc  ./rainbow-rb-sdk_0.12.2_arm64.deb
f1f343a65717320b189cadcad7ae607294ba4045da8b65ad4786bf4ecd46ee8c  ./rainbow-rb-sdk-dev_0.12.2_amd64.deb
37a6f24825493414a6928b7daf84d9cb9c469e77f70487f0a3bf3fa605519207  ./rainbow-rb-sdk-dev_0.12.2_arm64.deb
95471dae8355d6ca4abe3bca7a219661fb14d277ec9f1a5ec8ddcd4f50811acc  ./rainbow-rb-zenoh_0.12.2_amd64.deb
f88dbe3723cb497ab26e64d7190584eba74b1d7f7d19c6b23678ac553bf84e62  ./rainbow-rb-zenoh_0.12.2_arm64.deb
9ae82555a62b2bb2d3d85fe6cab03ffedffc1606fe0cd30439a1bc58314df03e  ./rainbow-rb-zenoh-dev_0.12.2_amd64.deb
fdd353aa4a0a1295dbbc8fb429eae9641f43c1fdefc5b8963752b7c703c51f74  ./rainbow-rb-zenoh-dev_0.12.2_arm64.deb
5142cc851cbe8df66434a9cd37887ffab153d235974e15cbaa87e6c040be5e02  ./rb-sdk-cpp-0.12.2-aarch64-unknown-linux-gnu.tar.gz
a530448c5e246e041a8527c656e98ce75cbb3011acae12745f6c759570e19e85  ./rb-sdk-cpp-0.12.2-x86_64-unknown-linux-gnu.tar.gz
2cbcdf1b8048c6221ea95131095db1edcf3f99a3efd29ebbfd0d415607f01dea  ./rb-sdk-cpp-0.12.2-x86_64-pc-windows-gnu.zip
```
