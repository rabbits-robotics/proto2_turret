# proto2_turret

proto2_turret 基板（Nucleo F303K8）のファームウェア。
上位 PC からの UART 指令を受けて CAN に中継し、ピッチ、装填、射出ローラーを制御する。

## システム構成

```
[ 上位 PC ]
  │ UART
  ▼
[ proto2_turret ]  ピッチ、装填、射出ローラー   ← このリポジトリ
  │ CAN
  ▼
[ proto2_yaw ]     Yaw 軸。各輪の速度を計算して前後へ分配
  ├── CAN → [ proto2_main ]     前右輪、前左輪
  └── CAN → [ proto2_chassis ]  後右輪、後左輪
```

## I/O

| 対象 | ペリフェラル | 内容 |
|---|---|---|
| 上位 PC | USART2（PA2 / PA15）、115200 bps、DMA 受信 | 8 バイトのフレーム（rabcl の旧形式） |
| CAN | PA11 / PA12 | ほかの基板への指令 |
| 射出 ESC 右 / 左 | TIM1 CH1（PA8）/ CH2（PA9）、50 Hz | 待機と射出の 2 段のパルス幅 |
| ピッチ | TIM2 CH4（PA10）、400 Hz | LD-20MG サーボ、位置制御 |
| 装填モータ | TIM3 CH2（PA4）、1 kHz。回転方向は PB5 | 正転 / 逆転 / 停止 |
| LED | PB3 | UART の受信に成功するたびに反転 |

### CAN ID 一覧

| 定数名 | TX ID | RX ID | 内容 |
|---|---|---|---|
| `CAN_CHASSIS_X_Y` | `0x711` | | 車体の並進速度（x、y） |
| `CAN_CHASSIS_Z_YAW` | `0x712` | | 車体の旋回速度、Yaw の目標角 |
| `CAN_PITCH_MODES` | `0x713` | | Pitch の目標角、装填 / 射出 / 速度 / 車体の各モード |

## 共通仕様

| 項目 | 値 |
|---|---|
| システムクロック | 8 MHz（HSI） |
| CAN ビットレート | 400 kbps |
| 制御周期 | 100 Hz。CAN の送信は 40 Hz |

## 依存ライブラリ

| ライブラリ | バージョン | 参照方法 |
|---|---|---|
| [rabcl](https://github.com/rabbits-robotics/rabcl) | - | git submodule |

```bash
git submodule update --init
```

## 開発環境

PlatformIO + stm32pio。STM32CubeMX でペリフェラルの設定（`proto2_turret.ioc`）からコードを生成し、stm32pio で PlatformIO のプロジェクトに変換する。

`stm32pio.ini` の `cubemx_cmd` は、自分の環境の STM32CubeMX のパスに書き換える。

## ビルド・書き込み

Nucleo の USB を PC につなぐ。

```bash
pio run                    # ビルド
pio run --target upload    # 書き込み
```

## 運用上の注意

- 起動時に、ESC のキャリブレーション（高いパルス → 低いパルス、各 3 秒）を出す。ESC に電源が入ったままマイコンだけをリセットすると、高いパルスでローラーが回るおそれがある

## 設計方針

- 上位 PC とつながるのはこの基板だけにする。受けた指令を CAN でほかの基板に配る
- 首の先にあるもの（ピッチ、装填、射出）は、この基板が直接制御する

## ライセンス

MIT。[LICENSE](./LICENSE) を参照。
