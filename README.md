# rb-sdk C++ SDK 0.12.1 (stable)

이 브랜치는 `0.12.1` 배포 산출물 보관용입니다 (apt 저장소 아님).
설치는 gh-pages APT 저장소를 쓰세요:

```bash
curl -fsSL https://rainbowrobotics.github.io/rb-sdk/rb-sdk-apt-repo.gpg.key | sudo gpg --dearmor -o /usr/share/keyrings/rb-sdk-apt.gpg
echo 'deb [signed-by=/usr/share/keyrings/rb-sdk-apt.gpg] https://rainbowrobotics.github.io/rb-sdk stable main' | sudo tee /etc/apt/sources.list.d/rb-sdk.list
sudo apt update && sudo apt install rainbow-rb-sdk-dev=0.12.1 rainbow-rb-sdk=0.12.1 rainbow-rb-zenoh-dev=0.12.1 rainbow-rb-zenoh=0.12.1
sudo apt install rainbow-rb-zenoh-dev=0.12.1 rainbow-rb-zenoh=0.12.1   # zenoh 클라이언트만 필요할 때
```

- release: https://github.com/RainbowRobotics/rb-sdk/releases/tag/0.12.1

## sha256
```
a8a56d52ea7392c341c3a5fdc4ca262790f1656f503399b3aa60940af0b76e87  ./rainbow-rb-sdk_0.12.1_amd64.deb
d7e6a87a310dad78fc7935400a9fd4b0a7a64ec4462ab0e21792aea25cbfe47e  ./rainbow-rb-sdk_0.12.1_arm64.deb
4fb85a71e79aa24d7152f09856838274739796595a7c35b82855bbcb88a8fe6f  ./rainbow-rb-sdk-dev_0.12.1_amd64.deb
0dd5401e764d70fa851c3d224f1ebc7b635a8e9d2d2088c2c8ac14e3e18be6fb  ./rainbow-rb-sdk-dev_0.12.1_arm64.deb
74e97e367116ca2d21c98a7db748a47252ebe9432c6594563694254b7e80509b  ./rainbow-rb-zenoh_0.12.1_amd64.deb
b2259ae95f40db34369c492c874a9a971835213820c67de641a3f9ab412bdbe4  ./rainbow-rb-zenoh_0.12.1_arm64.deb
dd334b8e1c379975180cd29b2d292ff4e50391ea631a9a258b2575f6fc9f3674  ./rainbow-rb-zenoh-dev_0.12.1_amd64.deb
7235ee10e8f4cf159df906ba6f72aba5de0dc5ef657217bd71baa7a36212d16c  ./rainbow-rb-zenoh-dev_0.12.1_arm64.deb
2dd9a78ee542f491a76bb806a344aa0961be176a2e5eb31cf9d91a13c5dde55b  ./rb-sdk-cpp-0.12.1-aarch64-unknown-linux-gnu.tar.gz
bc95ef8cab8252e22d28bddad43293aa3604dfb2e4ee68ec3c0023f0c0291581  ./rb-sdk-cpp-0.12.1-x86_64-unknown-linux-gnu.tar.gz
12f7371f1ccb01cfb1d8e7f05bad206ca0adf4476f8733b088bc6c690af6d68d  ./rb-sdk-cpp-0.12.1-x86_64-pc-windows-gnu.zip
```
