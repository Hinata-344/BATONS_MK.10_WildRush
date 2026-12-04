# BATONS MK.10 — WildRush

両腕を振り、胸のライトが光るロボット。

<img src="images/main.jpg" width="420" alt="MK.10">

- 資料の日付: 2022-12-18
- 作者: 三好陽向 (Hinata Miyoshi)

## 概要

- サーボで動く両腕
- 胸のライト点灯・点滅
- 合体前の形態: ライトが点灯し、体を上へ持ち上げる
- [TankGun(MK.9)](https://github.com/Hinata-344/BATONS_MK.9_TankGun) と合体 → [Diablo(MK.11)](https://github.com/Hinata-344/BATONS_MK.11_Diablo)

## ハードウェア

| 項目 | 内容 |
|---|---|
| 赤外線受信 | D5 |
| 腕サーボ | 右 D2 / 左 D3 |
| モーター制御 | D6〜D9 |
| ライト | D4 |

## 回路図・配線

![circuit.png](docs/circuit.png)

## プログラム

- [`firmware/WildRush/WildRush.ino`](firmware/WildRush/WildRush.ino) — 走行・腕・ライトの制御

使用ライブラリ: IRremote, Servo

> IRremote は `decode(&results)` を使う旧API(2.x系の書き方)。新しい版ではそのままコンパイルできない。

Pagesで保管していたコードを `.ino` に書き出したもの。再ビルドは未確認。

## 3Dモデル

- [`models/LeftArm.stl`](models/LeftArm.stl)
- [`models/RightArm.stl`](models/RightArm.stl)
- [`models/head.stl`](models/head.stl)
- [`models/head_cow.stl`](models/head_cow.stl)
- [`models/heart.stl`](models/heart.stl)

## ギャラリー

<img src="images/01.jpg" width="420">
<img src="images/02.jpg" width="420">
<img src="images/03.jpg" width="420">
<img src="images/04.jpg" width="420">
<img src="images/05.jpg" width="420">

## 補足

- 手元の `cannonDate/` (pip_cannon_*.stl) は外部配布モデルの可能性があるため未収録

## BATONSシリーズ

[MK.1](https://github.com/Hinata-344/BATONS_MK.1_FOS) / [MK.2](https://github.com/Hinata-344/BATONS_MK.2) / [MK.3](https://github.com/Hinata-344/BATONS_MK.3_MAICR) / [MK.4](https://github.com/Hinata-344/BATONS_MK.4_QWPR) / [MK.5](https://github.com/Hinata-344/BATONS_MK.5_Tricycle) / [MK.6](https://github.com/Hinata-344/BATONS_MK.6_QuickBlast) / [MK.7](https://github.com/Hinata-344/BATONS_MK.7_RhinoBike) / [MK.8](https://github.com/Hinata-344/BATONS_MK.8_BigLion) / [MK.9](https://github.com/Hinata-344/BATONS_MK.9_TankGun) / **MK.10** / [MK.11](https://github.com/Hinata-344/BATONS_MK.11_Diablo) / [MK.12](https://github.com/Hinata-344/BATONS_MK.12_Advance) / [MK.13](https://github.com/Hinata-344/BATONS_MK.13_TinyCompanion) / [MK.14](https://github.com/Hinata-344/BATONS_MK.14_Tony2) / [MK.15](https://github.com/Hinata-344/BATONS_MK.15_RollingShell) / [MK.16](https://github.com/Hinata-344/BATONS_MK.16_SparkleChaser) / [MK.17](https://github.com/Hinata-344/BATONS_MK.17_Beak) / [MK.18](https://github.com/Hinata-344/BATONS_MK.18_Gobbler) / [MK.19](https://github.com/Hinata-344/BATONS_MK.19)
