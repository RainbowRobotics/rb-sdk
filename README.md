# rb-sdk C++ SDK 0.12.4 (stable)

이 브랜치는 `0.12.4` 배포 산출물 보관용입니다 (apt 저장소 아님).
설치는 gh-pages APT 저장소를 쓰세요:

```bash
curl -fsSL https://rainbowrobotics.github.io/rb-sdk/rb-sdk-apt-repo.gpg.key | sudo gpg --dearmor -o /usr/share/keyrings/rb-sdk-apt.gpg
echo 'deb [signed-by=/usr/share/keyrings/rb-sdk-apt.gpg] https://rainbowrobotics.github.io/rb-sdk stable main' | sudo tee /etc/apt/sources.list.d/rb-sdk.list
sudo apt update && sudo apt install rainbow-rb-sdk-dev=0.12.4 rainbow-rb-sdk=0.12.4 rainbow-rb-zenoh-dev=0.12.4 rainbow-rb-zenoh=0.12.4
sudo apt install rainbow-rb-zenoh-dev=0.12.4 rainbow-rb-zenoh=0.12.4   # zenoh 클라이언트만 필요할 때
```

- release: https://github.com/RainbowRobotics/rb-sdk/releases/tag/0.12.4

## sha256
```
6f474c72ee81da128bc98a72edd0769483a15be6febb47f8d4da1570202b7482  ./rainbow-rb-sdk_0.12.4_amd64.deb
f0a6887eae2a327ce74f8da772299bd50e1862394fd718a3f1d909ab824b0087  ./rainbow-rb-sdk_0.12.4_arm64.deb
90061a407d5a1662dddb35ac4ad6441bdefaad43e0e37e80307735b6c39700ba  ./rainbow-rb-sdk-dev_0.12.4_amd64.deb
40dcd85cc7c5455f2b1816d171f126de55bd320b9d6e937090ad8079ea5ce6c0  ./rainbow-rb-sdk-dev_0.12.4_arm64.deb
264f8557fa13be649bd463060377d39fa2ca473b42b3f4b73f0d9a4a59b8a929  ./rainbow-rb-zenoh_0.12.4_amd64.deb
8d3363fcc8fcb31d85d1d8464767a29d4c3a5d44f3763a6706718855f01f7108  ./rainbow-rb-zenoh_0.12.4_arm64.deb
fba01344e554ac189ee5be13010f69c8b2509dfcd43e14829fd0413b933c6e78  ./rainbow-rb-zenoh-dev_0.12.4_amd64.deb
e92bf932526f9bc9c228704cf31949187234ece4700682e3adcb6021cf6f066e  ./rainbow-rb-zenoh-dev_0.12.4_arm64.deb
371d20217d7ba4d2b1317cf34429ec3e8cc7dce2eba397ac3610b17528a7af5a  ./rb-sdk-cpp-0.12.4-aarch64-unknown-linux-gnu.tar.gz
c19342488af90b6505443608b231a0e778d2e8a869bcfe5a1f237b08bfd46de0  ./rb-sdk-cpp-0.12.4-x86_64-unknown-linux-gnu.tar.gz
2b3b39dc39dd6776f5f5cdf45aabdc4d0f949d9bda1004433bcdd160ca871de3  ./rb-sdk-cpp-0.12.4-x86_64-pc-windows-gnu.zip
```
