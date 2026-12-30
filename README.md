# rv32ima_veryl

Veryl による RV32IMA_Zicsr コア (M/U-mode、PMP、NOMMU) と、その割り込みコントローラ
(CLINT / PLIC) を含む SoC の実装と検証環境。riscv-tests の全件通過、Spike との
コシミュレーション一致、Verilator シミュレーション上での Linux 起動とユーザ
アプリケーションの実行までを含む。

## 実装ステータス

更新日: 2026-10-12。Tang Primer 20K実機でLinuxの`/init`とUARTシェルへの到達、
`help`への応答と、別プロセスでのdonut 24 frameの完了を確認した。LCDはベアメタルの矩形表示まで
動作している。Linux用のDDR表示回路・fbcon・簡易GUIを実装し、GUIの色変更・移動・終了と
framebufferの内容をシミュレーションで検証した。LCD統合版も実機でLinuxシェルへ到達し、
fbcon登録、GUIの描画完了・色変更・移動・終了、操作後の表示errorなしをUARTと状態レジスタで確認した。
パネルの見た目は、この検証では目視確認していない。
DDRの全128 MiB走査は、396 MHzでアドレスXOR／反転patternが一致した。
追加したmixed patternでは校正窓の不足を発見し、3 wordへ拡張した324 MHz版と396 MHz版で
全容量・両極性の一致を確認した。mixed patternは396 MHzで独立書込み3回、324 MHzで2回、
修正後の従来patternも396 MHzで1回成功した。CPU診断回路では全容量走査とDDR命令実行も
成功している。Linux用SoCへCPU・DDR・UART・LCDを接続済みである。

| 項目 | 状態 | 確認済みの範囲・残る作業 |
| --- | --- | --- |
| RV32IMAコア・CLINT/PLIC・PMP | シミュレーション検証済み | 命令試験、Spike照合、例外・割り込み・アクセス制御 |
| Linux・ユーザランド | 実機起動・UARTシェル・ユーザアプリ確認済み | NOMMU / M-mode Linux、`/init`、`help`応答、donut 24 frame。Mandelbrotとpoweroffはシミュレーションで検証 |
| Tangの基本SoC・800×480 LCD | 実機動作確認済み | オンチップRAM 32 KiB、ベアメタルの矩形表示。Linux構成は別ターゲット |
| DDR3 PHY・初期化・読出しtraining | 独立診断で実機確認済み | Veryl実装。GOWINによる配置配線とlane別の拍位置校正 |
| DDR3保持・部分書込み・アドレス | 限定範囲で実機確認済み | 約127 ms保持、16 byte位置のDM選択、23アドレスbitと容量末尾 |
| DDR全128 MiB走査 | 独立診断で実機確認済み | 3 word校正窓でmixed pattern／反転値が396/99 MHzで3回、324/81 MHzで2回一致。アドレスXOR／反転値も修正後の396/99 MHz版で一致 |
| DDR burst controller | 単体試験・独立診断で実機確認済み | 要求とrefreshの仲裁、応答保持、timeout/reset。32箇所への書込みと100 ms保持後の読戻し |
| DDR wordポート・CDC | CPU接続を含め実機確認済み | 27 MHz要求→99 MHz controllerでの読書き。範囲外拒否はCPU例外として実機確認。timeout/reset・応答保持はモデル検証 |
| CPUからDDR3への接続 | 全容量・部分アクセス・命令実行を実機確認済み | 全128 MiBのmixed/反転値とDDR命令実行。全16 byte位置、非整列、容量末尾、範囲外例外、LR/SC・全AMOの追加診断は独立書込み3回成功 |
| Linux用SoC・UARTブートROM | Linux Imageの実機転送・起動を確認済み | CRC付きImage/DTB転送、128 MiB DDR、1 MHzタイマ、UART/PLIC。115200 consoleでユーザ空間へ到達 |
| DDR→LCD読み出し | 実機統合・状態確認済み | CPU/表示仲裁、read cache、DMA、非同期FIFO、RGB565出力。全画素と欠落復帰はモデル検証。実機でLinux起動・GUI操作後のDDR error／underflowなし |
| LCD bootlog・GUI | bootlog・GUI表示の実機視認、GUIプロセス操作確認済み | 2026-10-14に利用者が電源再投入後のGUI表示・起動成功を確認。UART操作の色選択・矩形移動・終了／再起動、画像内容のシミュレーション照合も成功 |
| microSD単独起動 | SPI flashからの回路構成・FAT32実カードからのLinux／GUI起動確認済み | 2026-10-14に電源再投入後、追加のSRAMロードなしで起動を目視確認。flash読戻し検証の不一致は未解決。UART送信なしのSD CRC検証・Linux／GUI起動は別試験で確認。FAT16/exFATはモデル検証 |
| USBキーボード・マウス | PHY読書き・LinuxからのHID列挙を実機確認 | FS/LS ULPIホスト、ハブ、boot HID。初回GUI自動起動で入力endpoint 1個を列挙、実キー入力は未確認。Linux HCD/evdev・hotplugは未実装 |

「実機確認済み」は記載した基板・条件・試験範囲での結果を表す。
DDRの測定条件、bitstream SHA256、再現手順は
[DDRアレイ診断の検証記録](docs/ddr-multi-pattern.md)と
[CPU/controllerの検証記録](docs/tang-linux-lcd.md#cpu診断プラットフォーム)にまとめる。
USB統合構成のGUIは、色変更約30秒・矩形移動約10秒と応答が遅く、高速化が残る。
単独起動とUSB入力の検証範囲・制約は[専用文書](docs/tang-usb-host.md)を参照する。

## ロードマップ

校正窓の不足を修正し、独立診断で2種類のpatternによる全容量一致と繰返し起動を確認した。
CPUアクセス例外とfetch待ち中の要求保持を追加し、Coreとwordポートの結合試験も通過した。
PHYを含む回路のタイミングを満たし、CPUによる全容量走査とDDR上の命令実行も実機で成功した。
CPU経由の部分書込み・境界アクセス・LR/SC・AMOも実機で確認した。
Linux用SoCとCRC付きUARTブートROMを追加し、実機でLinuxの`/init`とUARTシェルが動作した。
DDRからLCDへの読み出し回路、fbcon、簡易GUIを接続し、結合シミュレーションを通過した。
実機でもLinuxシェルとGUI操作、LCD上のブートログ文字の視認を確認した。
描画性能と画面所有の改善、GUI画面の目視確認が残る。
構成と再現手順は[UARTブート](docs/tang-uart-boot.md)と
[DDR表示経路](docs/tang-ddr-display.md)を参照する。
以下は実装順序と完了条件であり、日程の確約ではない。

| 順序 | 次の成果 | 完了条件 |
| --- | --- | --- |
| 1（単独検証済み） | DDR controller | 任意の読書き要求とrefreshを仲裁し、応答待ち中のrefresh期限、timeout、resetを検証する |
| 2（診断回路で検証済み） | CPUとDDR3の接続 | CDC、可変レイテンシ、byte strobe、境界アクセスを接続し、実機で全容量走査と継続アクセスを通す |
| 3（実機確認済み） | Linux実機起動 | UARTによるImage/DTB転送とCRC検査、ブートROM、実機DTSを整備し、`/init`とUARTシェルへ到達する |
| 4（実機のfbcon・状態確認済み） | LCDブートログ | DDR framebufferとDMA・FIFOを接続。起動とGUI操作後までunderflowなし。パネルの表示内容は目視確認が残る |
| 5（実機操作確認済み） | Linux GUI | Linuxユーザプロセスから`/dev/fb0`へ描画し、UART入力による色変更・移動・終了を確認 |
| 6（部分更新はモデル検証済み） | 描画性能・画面所有 | 部分更新による移動・消去・色変更を検証。実機の応答時間とfbconとの画面所有を確認する |
| 7（開発中） | PCなしの起動と入力 | microSD・GUI自動起動とSPI flashからの電源投入起動を実機確認済み。USB実キー入力、flash全量照合と起動再現性、GUI応答高速化は継続課題 |

単独起動とUSB入力の構成、制約、検証範囲は
[Tang単独起動・USB入力](docs/tang-usb-host.md)を参照する。

DDR controllerとCPU接続はPR #6でマージ済み。継続中の変更はLinux用SoC、UARTブート、DDR表示経路を扱う。
詳細な設計条件と段階別の検証方針は
[Tang Primer 20KのLinux/LCD計画](docs/tang-linux-lcd.md)を参照する。
各段階の検証完了時に、このステータス表と関連する検証記録を更新する。

## 構成

- コア: マルチサイクル (fetch / execute / mem_access / mem_access2 / amo_write /
  divide)、単一 32bit メモリポート (valid/ready、wstrb=0 で read)
- RV32I 全命令、M (MUL/DIV 系)、A (LR/SC, AMO 9 種)、Zicsr
- M 拡張の乗算は単一サイクルの組合せ回路である (FPGA では DSP に載るため fabric を
  消費しない)。除算は逐次で、復元法 1 ステップ/サイクルの 33 サイクルを要する。
  符号付きオペランドは絶対値に還元するため、DIV/DIVU/REM/REMU は 33bit の減算器を
  1 個だけ共用する。ゼロ除算と INT_MIN / -1 の符号付きオーバーフローは反復せず
  1 サイクルで確定する
- 特権: M-mode と U-mode。mstatus.MPP、mcounteren によるカウンタ許可、CSR の特権
  チェック、U-mode からの特権命令の不正命令例外
- PMP: 16 エントリ (`Core` の `PMP_ENTRIES` で変更可、既定 16)。OFF/TOR/NA4/NAPOT、
  R/W/X、L bit (ロック時は M-mode にも適用し、当該 cfg と address の書き込みを凍結)。
  非マッチ時は M-mode 許可 / U-mode 拒否。未実装エントリは 0 読み出し・書き込み無視
- 割り込み: machine timer / software / external (PLIC 経由)。mie/mip、mstatus.MIE、
  mtvec の direct / vectored 両モード、M-mode 未満では MIE に依らず受理
- CLINT: msip と mtime / mtimecmp (64bit)。mtime は SoC の `i_mtime_tick` で歩進する
  ため、コアクロックではなくプラットフォームの実時間基準で数える
- PLIC: 1 コンテキスト (hart 0 の M-mode)、レベルトリガのソース 1..SRC_COUNT。
  priority / pending / enable / threshold / claim / complete を実装。claim から
  completion までゲートウェイがソースを保留するため、線を上げ続けるデバイスでも
  ハンドラ 1 回につき 1 度だけ割り込む
- 例外: 不正命令、ecall (M/U で cause 11/8)、ebreak、フェッチミスアライン、
  命令/ロード/ストアのアクセスフォルト (cause 1/5/7)
- データアクセスのミスアラインはハードウェアで処理 (2 サイクルに分割)。分割された
  両ワードの PMP を発行前に検査するため、フォルト時に部分完了しない

```
src/rv_pkg.veryl   共通定義 (リセットベクタ、misa、特権レベル、AluOp)
src/alu.veryl      ALU
src/core.veryl     コア本体 (FSM、CSR、特権、PMP、例外/割り込み、LR/SC)
src/clint.veryl    CLINT (msip、mtime / mtimecmp)
src/plic.veryl     PLIC (1 コンテキスト、レベルトリガ SRC_COUNT ソース)
src/soc.veryl      最上位。コアの単一メモリポートを分岐し、CLINT / PLIC 窓への
                   アクセスを SoC 内で完結させ、残りを外部ポートへ通す
src/tests.veryl    veryl test 用組込テスト (test_alu, test_core_smoke,
                   test_clint, test_clint_wide, test_plic, test_soc_decode)
tb/tb_plic_multi.sv 複数ソース構成の PLIC テストベンチ (make plic-multi-test)
tb/tb_core.cpp     Verilator テストベンチ。ブート ROM / RAM / 16550A UART /
                   SYSCON、HTIF tohost 判定、トレース、VCD、カバレッジ
tests/*.S          directed テスト (カバレッジ補完、割り込み、U-mode、PMP、
                   CLINT / PLIC レジスタ)
linux/             Linux ブート一式 (DTS、ビルドスクリプト)
linux/user/        freestanding ユーザランド (シェル、donut、mandelbrot)
scripts/           テスト実行・コシミュレーション・Linux 起動スクリプト
third_party/riscv-tests  (git 管理外) リビジョン固定で取得
```

## メモリマップ

CLINT と PLIC は RTL (`src/soc.veryl` が内部で応答) にあり、コアのメモリポートには
現れない。残りはテストベンチが提供する。

| アドレス | 内容 | 実装 |
|---|---|---|
| `0x0000_1000` | ブート ROM。a0=hartid, a1=DTB を設定し RAM へジャンプ | tb |
| `0x0000_2000` | DTB | tb |
| `0x0c00_0000` | PLIC (4MiB 窓。1 ソース = UART、1 コンテキスト) | RTL |
| `0x1000_0000` | 16550A UART (reg-shift=2, reg-io-width=4) | tb |
| `0x1100_0000` | CLINT (64KiB 窓。msip / mtimecmp / mtime) | RTL |
| `0x1110_0000` | SYSCON (0x5555 = poweroff, 0x7777 = reboot) | tb |
| `0x8000_0000` | RAM (`+ramsize_mb`、既定 4MiB) | tb |

PLIC のレジスタ配置は PLIC 仕様どおり (`0x000000 + 4*id` priority、`0x001000`
pending、`0x002000` enable、`0x200000` threshold、`0x200004` claim/complete)。
priority と threshold は 3bit の WARL (`PRIO_BITS`)、enable は実装済みソースの
ビットのみ書ける。CLINT は `0x0000` msip、`0x4000/0x4004` mtimecmp、
`0xbff8/0xbffc` mtime (read only)。

## ツールチェーン

コンテナ環境 (Ubuntu 24.04) で検証済みの固定バージョン。公式配布元から取得し
SHA256 を検証している。

| ツール | バージョン | 取得元 / SHA256 |
|---|---|---|
| Veryl | v0.20.3 | veryl-lang/veryl `veryl-x86_64-linux.zip` sha256:8e4f36919dcb676afa037867dd80e98172e2d19487825423f1fdedd1e87e9ab7 |
| Verilator | 5.051 (oss-cad-suite 2026-08-10) | YosysHQ/oss-cad-suite-build `oss-cad-suite-linux-x64-20260810.tgz` sha256:4d1137c56eaa7f2fadce7dd7f79b614cc5f7862684bcbe79765bb9a1f9037db0 |
| riscv-none-elf-gcc | 15.2.0-1 (xPack) | xpack-dev-tools/riscv-none-elf-gcc-xpack `...linux-x64.tar.gz` sha256:aaaa8060c914851a3e5ee1ba82cc3d6f80972f90638a05c6e823a37557a33758 |
| flex | 2.6.4 (カーネルビルド用) | westes/flex sha256:e87aae032bf07c26f85ac0ed3250998c37621d95f8bd748b31f15b33c45ee995 |
| dtc | ディストリの device-tree-compiler (無ければ dgibson/dtc 5ec18c3 = v1.7.2) | Spike のビルドと実行が要求する |
| Spike | 16c0b60 (riscv-isa-sim) | riscv-software-src/riscv-isa-sim |
| riscv-tests | 447a5fcb8253627ddb5f6a226f64e43463afcdd5 (env: 6de71edb) | riscv-software-src/riscv-tests |
| Linux | v6.12 (tag adc218676) | torvalds/linux |
| GOWIN EDA (DDR3 検証用の専用コンテナ) | V1.9.11.03 Education Linux | Gowin 公式 CDN sha256:6fd392f7473b24d847b6f8ebdc7a185c591826ba35d8d0e517961030d446f9f7。[構築手順とランタイム固定値](docs/tang-linux-lcd.md#gowin-eda-による配置配線の検証) |
| oss-cad-suite (Windows) | 2026-08-10 | YosysHQ/oss-cad-suite-build `oss-cad-suite-windows-x64-20260810.tgz` sha256:818a5bc96c0e0719e2e21da0d2cf6fbbeed959689657202b5b942cf26af4e502 — 基板への書き込み (openFPGALoader) にのみ用いる |

`flake.nix` に nix devShell の定義を置くが、本セッションの検証環境には nix が
無いため未評価である。検証済み環境は上記の固定バイナリ構成とする。

## 開発環境

ビルドと検証はすべて `container/Containerfile` のコンテナ内で行う。ベースイメージは
CI と同じディストリビューションを digest で固定し、ツールの導入は
`scripts/setup_toolchain.sh` をそのまま実行することで上表と一致させている。
ツールチェーンと Linux ソースはイメージに含めてあるので、実行時に永続ボリュームは
要らない。riscv-tests だけは作業ツリーの `third_party/` に属するため実行時に取得する。

```bash
podman build -t variscite-dev -f container/Containerfile .
podman run --rm -v "$PWD:/work" variscite-dev env WITH_TESTS=1 scripts/setup_toolchain.sh
podman run --rm --network none -v "$PWD:/work" variscite-dev make all
```

Windows からは `scripts/dev.ps1` が同じことを中継する。

```powershell
.\scripts\dev.ps1 -Setup      # 初回のみ: riscv-tests を取得する
.\scripts\dev.ps1 make all
.\scripts\dev.ps1             # 対話シェル
```

Windows ネイティブのバイナリ (veryl.exe、verilator、nextpnr) は Smart App Control が
未署名として実行を止めるため、ホストで直接動かす前提には立たない。例外は
openFPGALoader だけで、これはコンテナから USB デバイスに届かないという別の理由で
ホスト側に置く ([FPGA ポーティング例](#fpga-ポーティング例))。

`.gitattributes` で作業ツリーを LF に固定してある。`core.autocrlf=true` の環境では
チェックアウトが CRLF になり、コンテナ内で shebang が `bash\r` と解釈されて
`scripts/setup_toolchain.sh` が起動しない。make のレシピ、yosys のスクリプト、
`veryl fmt --check` も同様に CR を受け付けない。

## ビルドと検証

```bash
make all         # 下記のうち Linux 以外を全て実行する (CI と同じ内容)
make lint        # veryl fmt --check && veryl check
make veryl-test  # veryl 組込テスト (7 本)
make plic-multi-test # 複数ソース PLIC テストベンチ (単独ビルド)
make tb          # veryl build + Verilator ビルド (--coverage --trace)
make tb-fast     # 計装なしの高速モデル (Linux ブート用)
make isa-build   # riscv-tests (rv32ui/um/ua/mi の -p 76 本) をビルド
make run-isa     # 全 ISA テスト実行 -> logs/isa/summary.txt
make cov-test    # directed テスト (tests/*.S)
make coverage    # カバレッジ集計 -> logs/cov/summary.txt, logs/cov/annotated/
make cov-check   # カバレッジが規定の予算内かを判定 (超過で失敗)
make cosim       # Spike とのトレース照合 -> logs/cosim/summary.txt
make linux-build # Linux カーネル / ユーザランド / DTB のビルド
make linux-boot  # Linux 起動 (バッチ入力で mandel/donut/poweroff)
```

ツールチェーンと外部ソース (riscv-tests、Linux) は次で導入する。`/opt` と
`/usr/local/bin` に書き込み Spike をソースビルドするため、コンテナ内で実行すること。

```bash
WITH_SOURCES=1 scripts/setup_toolchain.sh
```

riscv-tests のみ手動で取得する場合 (リビジョンは上表に固定):

```bash
git clone --recurse-submodules https://github.com/riscv-software-src/riscv-tests \
    third_party/riscv-tests
git -C third_party/riscv-tests checkout 447a5fcb8253627ddb5f6a226f64e43463afcdd5
```

単体実行とログ:

```bash
scripts/run_isa.sh rv32ui-p-add               # logs/isa/ に .out / .trace.log
scripts/run_isa.sh rv32mi-p-csr +trace=w.vcd  # VCD 波形出力
scripts/run_linux.sh                          # 端末から対話的に Linux を起動
scripts/cosim.py <elf> <dut-trace> --spike-log <path>   # 単体のトレース照合
```

## CI

`.github/workflows/ci.yml` は `workflow_dispatch` による手動実行でのみ回る。push と
pull request では走らないため、push の前に手元で `make all` を実行する。
`verify` ジョブの内容は `make all` と同じ (lint / veryl-test / plic-multi-test / tb / isa-build /
run-isa / cov-test / cov-check / cosim) で、`logs/` を artifact として残す。

ツールチェーンは `$HOME/toolchain` に入れて cache する。
`scripts/setup_toolchain.sh` は導入済みのものを飛ばすため、cache がヒットすれば
再取得もビルドも起きない。cache キーはスクリプト自身のハッシュなので、固定
バージョンを変えれば自動で作り直される。

Linux ブートはカーネルビルドと 8e8 サイクル級の実行で桁違いに長いため、`verify`
とは分けた `linux-boot` ジョブにしてある。

### カバレッジの予算

`scripts/cov_check.sh` は未到達点の数を metric ごとの予算と比較し、超過したら
失敗する。予算は README のこの下の「カバレッジ基準と除外理由」で構造的到達不能と
説明している点の数と一致させてある。新しく未到達を作った場合は、テストで到達させる
か、到達不能である根拠を README に追記した上で同じコミットで予算を上げること。

## veryl test と Verilator の多重トップ

`veryl test` は設計一式をテストベンチと一緒に Verilator へ渡すため、どこからも
インスタンス化されていない設計モジュールが追加のトップになる。トップが複数ある
状態では `rv32ima_Plic` の特殊化が 1 回しか行われず、`SRC_COUNT` を上書きした
テストベンチが黙ってプラットフォームの値 (1) で動いてしまう。

このため複数ソース構成のテストだけは `src/tests.veryl` に置かず、
`tb/tb_plic_multi.sv` として `--top-module` を明示し必要なファイルだけを渡して
単独でビルドする (`make plic-multi-test`)。上書きが効いていることは、
4 ソース構成でしか成立しない enable マスク `0x1e` の検査で担保している。

`make veryl-test` の入力は `src/*.veryl` に限定する。基板トップを含めると、
組込テストに不要な Gowin PLL までトップとして展開され、デバイスライブラリが必要になる。
FPGA と LCD は専用ターゲットでトップを明示して検証する。

## Spike コシミュレーション

本コアのリタイアトレースと Spike の実行ログは同一の行形式であり、
`scripts/cosim.py` が両者を正規化して命令列を照合する。Spike はトラップした命令も
ログに出力するため、例外行の `epc` が直前命令の PC と一致する場合のみその命令を
除去する (命令アクセスフォルトは分岐先に対して報告されるため、分岐自体はリタイア
済みとして残す)。テストベンチは tohost 書き込みで即座に停止するのに対し Spike は
ハーネスの待機ループを回り続けるため、DUT 側が短いことは許容し、長い場合のみ
不一致とする。

Spike には `--isa=rv32ima_zicsr_zicntr_zifencei_zicclsm --priv=mu` を与える。
Zicclsm はミスアラインアクセスをハードウェアで完了させる指定で、これが無いと
Spike 側だけがトラップして全ミスアラインテストで差分が出る。

除外しているものと理由:

- `rv32mi-p-breakpoint` — Spike は任意拡張である Sdtrig のトリガを実装するが本コアは
  実装しない (tselect が非ゼロを返す)。両者とも仕様上正しく、経路が分岐する
- `coverage_boost` — 実装定義の WARL マスクを検査し、かつ wfi を実行する
  (割り込み源の無い Spike は wfi で停止しない)
- `irq_test`、`clint_plic_test` — 本プラットフォーム固有の CLINT / PLIC を直接操作
  する。Spike は別のプラットフォームをモデル化しており、これらのアドレスに同じ
  デバイスは無い

## Linux ブートとユーザアプリケーション

NOMMU / M-mode カーネル (RV32, binfmt_elf_fdpic) を `linux/build_linux.sh` で
ソースからビルドする。ユーザランドは libc を用いない freestanding 実装で、
`/init` が簡易シェル、`/bin/donut` と `/bin/mandelbrot` を別プロセスとして
`clone(CLONE_VM|CLONE_VFORK)` + `execve` で起動する。
親プロセスは`waitid(P_PID, ..., WEXITED)`で子の終了を待つ。このRV32設定にはtime32版の
`wait4`がなく、従来の呼出しは`ENOSYS`となって終了待ちを行えていなかった。

```bash
LINUX_SRC=$HOME/src/linux make linux-build
make linux-boot          # バッチ入力で mandel / donut / poweroff を実行
scripts/run_linux.sh     # 端末から対話的に操作
```

シェルのコマンド: `donut` `mandel` `help` `poweroff` `reboot`

カーネルはDTBの`chosen.bootargs`を優先する。シミュレータは1 Mbps、Tang実機は115200 baudを
指定し、Imageは共通で使用する。ビルド済み設定は`sim/linux/kernel.config`へ保存する。

FPU が無いため donut / mandelbrot はいずれも Q16.16 固定小数点で実装している
(`linux/user/fixed.h`)。sin は象限還元と 5 次テイラー展開、32x32→64 の乗算は
mul/mulh の明示記述、除算は 32bit に収める形で、libgcc も libm も使用しない。

シミュレーション上での実測 (Verilator、計装なし、1 コア):

| 項目 | 値 |
|---|---|
| ブート〜ユーザ空間到達 | 約 6.5e7 サイクル |
| mandelbrot + donut + poweroff まで | 1.0e9 サイクル / 3.6e8 命令 |
| 実行速度 | 約 6 Mcycles/s (約 2.3 MIPS) |

上表は固定時間で入力していた旧バッチ試験の値であり、入力待ちのアイドル時間を含む。
現在の`make linux-boot`は`/init`の起動とシェルプロンプトを待ち、Mandelbrot、donutの24 frame、
SYSCON poweroffを順に検査する。コマンドの出力や完了を確認できない場合は失敗とする。
ホストの負荷によって起動前にコマンドが送られることを防ぐため、固定sleepは使用しない。

除算を逐次化する前の同じ測定は 8.2e8 サイクル / 3.2e8 命令であった。donut と
mandelbrot は Q16.16 の除算を含むため、除算 1 命令あたり 33 サイクルという代償が
ここに現れる。命令数の増加は、実行が長くかかることでアイドルループの回転数が
増えたためである。

### mtimediv について

`+mtimediv` は mtime 1 カウントあたりのコアサイクル数を指定する。DTS の
`timebase-frequency = 1000000` と HZ=100 のため、タイマ tick 周期は 10000 mtime
カウントである。`mtimediv=1` ではこれが 10000 サイクルとなり tick ハンドラの
実行コストを下回るため、カーネルがタイマ割り込み処理で livelock し、起動が
進まなくなる。`mtimediv=64` (tick あたり 64 万サイクル) を既定とする。

### ユーザランドが PIE である必要性

`binfmt_elf_fdpic` はエントリ再配置を `e_entry != 0` の場合のみ行う
(`fs/binfmt_elf_fdpic.c`)。このため各バイナリは VMA 0 ではなく `0x1000` を基点に
リンクし、ELF ヘッダの `e_type` を ET_DYN へ書き換えている (bare-metal ld に
`-pie` が無いため)。さらに C コードは `-fPIE -mno-relax -msmall-data-limit=0` で
コンパイルし、全参照を pc 相対 (auipc 基準) に保つ。絶対アドレス指定や gp 相対
指定が混入すると、ロード先が異なるため動作しない。

## 検証結果

- riscv-tests: rv32ui 42 / rv32um 8 / rv32ua 10 / rv32mi 16 の全 76 本 PASS
- directed テスト 5 本 PASS (coverage_boost / irq_test / umode_test / pmp_test /
  clint_plic_test)
- veryl test: 6 本 PASS (組込 SV テストベンチ)。加えて複数ソース PLIC の
  テストベンチ 1 本 (`make plic-multi-test`)
- Spike コシミュレーション: 77 件で命令列完全一致、4 件 SKIP (breakpoint と
  プラットフォーム依存の directed テスト 3 本)
- Linux v6.12 (rv32 NOMMU): ユーザ空間到達、シェル、別プロセスでの
  mandelbrot / donut 実行、syscon 経由の poweroff まで確認。タイマ tick と UART の
  外部割り込みはいずれも RTL の CLINT / PLIC 経由である
- カバレッジ (riscv-tests 76 本 + directed 5 本の合算):
  line 98.6% (280/284)、branch 98.6% (142/144)、expr 94.7% (230/243)、
  toggle 73.4% (5685/7750)

### カバレッジ基準と除外理由

line の未到達 4 箇所 (branch は 2 箇所) は構造的到達不能であり、これを除くと到達可能
行は全て実行済みである。

1. `alu_op` の case default: funct3 は 3bit 全 8 値を列挙済み。網羅性要件のための
   防御的 default。
2. `md_res` の case default: 同上。
3. `amo_result` の default 節: q_amo_op が AMO RMW 以外の値になるのは LR/SC/load/
   store の発行時のみで、その場合 `amo_result` は消費されない (q_is_amo=1 は正規
   RMW funct5 を含意する)。
4. `always_ff` の state case default: 到達可能な状態は 5 値のみ。3bit エンコードの
   残余に対する防御的回復。

expr の未到達には上記に加え、PLIC の claim 選択 `eligible[i+1] && prio[i] > claim_best`
で「eligible だが優先度が現最良を超えない」組合せが 1 点残る。`SRC_COUNT = 1` では
ループが 1 回しか回らず `claim_best` は常に 0、eligible は `prio > threshold >= 0` を
含意するため、この組合せは構造的に生じない。複数ソース構成では到達する。

toggle の残余 (約 2100/7750 点) は次の構造的要因によるもので、機能の未検証を
示さない。

- WARL で 0 固定のビット: mie (0x888 以外)、mcounteren (下位 3bit 以外)、
  pmpcfg の予約ビット、mstatus の予約ビット、csr_uimm 上位 27bit、cause の上位ビット、
  PLIC の priority / threshold の上位 29bit (`PRIO_BITS = 3`)、pending / enable /
  claimed のうち実装済みソース以外のビット、CLINT の mtime / mtimecmp 上位ワード
- メモリマップ由来の定数: テストベンチの RAM 配置により pc / メモリアドレス系の
  bit30:22 が常時 0
- 命令フォーマット由来の定数: imm_u 下位 12bit 等

## FPGA ポーティング例

`fpga/` に 2 枚のボードへの移植例を置く。合成・配置配線・ビットストリーム生成は
すべてオープンツールで行い、ベンダ IDE は使わない。

| ボード | FPGA | SoC クロック | ボーレート | フロー |
|---|---|---|---|---|
| Sipeed Tang Primer 20K | Gowin GW2A-LV18PG256C8/I7 | 27 MHz (水晶直結) | 112500 (host 115200) | yosys + nextpnr-himbaechel + gowin_pack |
| Digilent Arty A7-35 | Xilinx XC7A35T | 25 MHz (100 MHz ÷4) | 57870 (host 57600) | yosys + nextpnr-xilinx (openXC7) |

### 構成

シミュレーション用テストベンチ (`tb/tb_core.cpp`) が C++ で提供していた ROM / RAM /
UART を RTL 化し、`FpgaSoc` にまとめてある。ボード側に残るのはピンとクロックだけで
ある。

```
src/uart.veryl        16550 互換 UART (8N1、16 byte 受信 FIFO、divisor latch)
src/ram.veryl         byte enable 付き単一ポート RAM ($readmemh で初期化)
src/power_on_reset.veryl  コンフィグ後 256 クロックのリセット
src/fpga_soc.veryl    Soc + ブートスタブ + RAM + UART + mtime tick 生成
fpga/firmware/        ベアメタルのデモ (UART / CLINT タイマ / PLIC 外部割り込み)
fpga/tang_primer_20k/ トップと CST
fpga/arty_a7/         トップと XDC
```

どちらのトップも Veryl である。メモリマップはシミュレーション側と同一で、
CLINT (`0x1100_0000`) と PLIC (`0x0c00_0000`) は `Soc` が内部で応答し、`FpgaSoc` は
ブートスタブ (`0x0000_1000`)、UART (`0x1000_0000`)、RAM (`0x8000_0000`) を足す。

| 項目 | Tang Primer 20K | Arty A7-35 |
|---|---|---|
| SoC クロック | 27 MHz (水晶直結) | 25 MHz (基板の 100 MHz を ÷4) |
| ボーレート | 112500 (host 115200、-2.3%) 8N1 | 57870 (host 57600、+0.5%) 8N1 |
| RAM | 32 KiB (オンチップ) | 64 KiB (オンチップ) |
| PMP エントリ | 4 | 16 |

ボーレートは 16550 の divisor latch をそのまま使い、UART の基準クロックを SoC の
クロックとしている。8N1 が要求するのはストップビット時点でのサンプル点のずれが
半ビット未満であることで、-2.3% でもずれは 22% に留まる。

### 使い方

合成までは他の検証と同じくコンテナ内で実行する。

```bash
make fpga-sim         # ボード非依存の検証 (下記)
make fpga-tang        # -> sim/fpga/tang/soc.fs
make fpga-arty        # -> sim/fpga/arty/soc.bit
```

Tang のフローは `scripts/setup_toolchain.sh` が入れる oss-cad-suite だけで完結する。
Arty は配置配線に nextpnr-xilinx が要るが oss-cad-suite に含まれないため、
[openXC7](https://github.com/openXC7) を導入し `NEXTPNR_XILINX_CHIPDB` と
`PRJXRAY_DB` を指定する (未指定なら合成まで実行し、案内を出して止まる)。

生成 SV は yosys 標準フロントエンドでは読めない (Veryl が関数引数に
`input var logic` を出す) ため、合成は `yosys -m slang` + `read_slang` で行う。

書き込みだけはコンテナから USB デバイスに届かないためホスト側で行う。

```powershell
.\scripts\setup-toolchain.ps1   # 初回のみ: Windows 版 oss-cad-suite を tools\ へ
.\scripts\flash.ps1 -Detect     # JTAG の IDCODE スキャン (書き込みはしない)
.\scripts\flash.ps1             # SRAM へロード (電源断で消える)
.\scripts\flash.ps1 -Flash      # 基板の flash へ書く
.\scripts\uart-term.ps1         # 115200 8N1 のシリアルコンソール
```

実機の自動検証は `scripts/test-board.ps1` を使う。`-Suite` に既存の Windows 版
oss-cad-suite、`-Port` に対象基板の COM ポートを指定する。JTAG 上の対象が
GW2A-18C 1 個であることを確認し、SRAM にロードして UART を有限時間採取する。

```powershell
# 先にコンテナ内で scripts/build_probe.sh または make fpga-tang を実行する。
.\scripts\test-board.ps1 -Suite C:\path\to\oss-cad-suite -Port COM4 -Mode UartProbe
.\scripts\test-board.ps1 -Suite C:\path\to\oss-cad-suite -Port COM4 -Mode Soc
```

`UartProbe` は 100 byte 以上がすべて `0x55` であること、`Soc` は起動バナー、
2 回以上のタイマ出力、送信した `Z` に対する `[rx] Z (0x0000005a)`、trap 出力が
ないことを検査する。`Loopback` は `scripts/build_probe.sh loopback` の生成物で
送受信の完全一致を検査する。結果 JSON、ビットストリームの SHA256、JTAG ログ、
SRAM ロードログ、UART の生データは `logs/board/` に保存する。失敗時は非ゼロで終了する。
PowerShell の実行ポリシーでスクリプトが無効な環境では、実行許可を得たうえで
`powershell.exe -NoProfile -ExecutionPolicy Bypass -File scripts/test-board.ps1 ...`
を使用する。この指定は起動したプロセスだけに適用される。

openFPGALoader が JTAG に届くには、FTDI インタフェース 0 に WinUSB ドライバを
[Zadig](https://zadig.akeo.ie/) で割り当てておく必要がある。20K Dock のデバッガは
BL702 だが FT2232 として振る舞うため、`-b tangprimer20k` (ケーブル `ft2232`、
`0403:6010`) がそのまま使える。

### 面積を詰めた経緯

GW2A-18C は LUT4 が 20736 しかなく、コアをそのまま載せると入らない。2 段階で詰めた。

**1. 除算器の逐次化。** M 拡張の除算が単一サイクルの組合せ回路だったため、これが
クリティカルパスであった。逐次化 (`State::divide`) により 27 MHz が閉じるように
なった。面積の効果は限定的で、同一フローでの実測は LUT4 21232 → 20467 である。

**2. PMP エントリ数の削減。** 面積の支配要因はこちらであった。`pmp_entry` は
フェッチ / データ下位ワード / データ上位ワードの 3 インスタンスあり、それぞれが
全エントリぶんの TOR 比較 (30bit×2) と NAPOT マスク生成 (30bit インクリメンタ) を
持つ。16 エントリでは 48 個のインクリメンタが並ぶ。`Core` の `PMP_ENTRIES`
パラメタ (既定 16) を `Soc` と `FpgaSoc` を通してボードトップまで出し、Tang だけ
4 にしてある。

yosys `synth_gowin` 後のセル数 (Tang トップ、逐次除算器):

| PMP エントリ | LUT | MUX2_LUT5-8 | ALU | FF |
|---|---|---|---|---|
| 4 | 13562 | 6134 | 1470 | 2275 |
| 8 | 14937 | 5939 | 1950 | 2427 |
| 16 (既定) | 17011 | 5569 | 2910 | 2731 |

特権仕様は PMP エントリ数を実装依存とし、未実装エントリは 0 読み出しを要求する。
`PMP_ENTRIES` は配列の大きさそのものを変え、CSR の読み書きは比較による選択にして
あるため、存在しないエントリはどのループにも一致せず、読み出しは 0、書き込みは
捨てられる。設定レジスタはエントリ数を4で割った切上げ数だけ実装し、末尾の未実装
byteは0を保持する。既定のシミュレーションは16エントリで動き、`tests/pmp_test.S`
で保護動作を検証する。単独起動構成の2エントリは `make pmp-two-test` で未実装CSR・
設定byteとアクセス保護を検証する。この試験も `make all` に含む。

上限を超えるエントリを「配列に残したまま書き込みだけ禁止する」実装も試したが、
定数畳み込みされた 12 エントリが abc9 のマッピングを崩し、LUT が 13724 から 19690 に
増えた。配列自体を縮めるほうが結果が安定する。

### クロックの与え方

Tang は 27 MHz の水晶に直結している。リセット初期値修正後 (2026-09-07) の
nextpnr の実測は **29.55 MHz** で、27 MHz の制約に合格している。

これは以前は成立しなかった。組合せ除算器があった時代のコアは同じ石で 19.0 MHz
までしか閉じず、かといってクロックを落とすと事態が悪化した。SoC のクロックを
トップレベル入力ポート以外 (PLL 出力や FF 分周) から与えると yosys の abc9
マッピングが崩れ、LUT が大きく増えて配置できなくなるためである。除算器の逐次化で
クリティカルパスが消えたので、クロックはトップレベルポートのままでよくなり、
PLL も分周も要らなくなった。27 MHz は mtime の 1 MHz タイムベースを割り切る。

Arty は基板が 100 MHz なので ÷4 の 25 MHz で動かす。Artix-7 での実測値は本リポジトリ
の検証環境では取れていない (配置配線に openXC7 が必要) ため、これは保守的な初期値
である。スラックに余裕があれば `CLK_DIV_LOG2` を 1 に下げて 50 MHz にできる。

### 使用率

Tang Primer 20K、`PMP_ENTRIES = 4`、RAM 32 KiB での nextpnr 実測:

| 資源 | 使用 | 全体 | |
|---|---|---|---|
| LUT4 | 12501 | 20736 | 60% |
| DFF | 2275 | 15552 | 14% |
| BSRAM | 16 | 46 | 34% |
| MULT36X36 | 3 | 12 | 25% |

Arty A7-35 (リセット初期値修正前の yosys 合成後の見積り): LUT 15644 / 20800、RAMB36 16 / 50、
DSP48E1 10 / 90。

### 検証状況

2026-09-07 の実機検証で、初期値未指定の `PowerOnReset.done` が `DFFS` に合成され、
セル既定の `INIT=1` によって起動時リセットが発生しない不具合を確認した。
`count` と `done` に `init=0` 属性を指定して修正した。Veryl の
[`sv` 属性](https://doc.veryl-lang.org/book/05_language_reference/06_declaration/08_attribute.html)
で Yosys に初期値を渡す。直接の RTL シミュレーションはこの属性を初期代入として扱わないため、
`por-test` は Yosys が初期値を展開した RTL と合成後セルモデルを検査する。

- `make fpga-sim` — **実施**。`FpgaSoc` を Verilator で回し、UART の送信線から
  コンソールを復号する。設計内部を覗かずボードと同じ 2 本の線だけを見るので、
  ボーレート生成が壊れれば文字化けとして現れる。ファームウェアのバナー、CLINT の
  タイマ割り込み、PLIC 経由の UART 受信割り込み (打鍵のエコー) までを確認する
- Tang Primer 20K — 合成・配置配線・ビットストリーム生成まで**実施**。タイミングも
  閉じている (上記)
- 2026-09-07 の Tang Primer 20K 実機検証: JTAG IDCODE `0x81b`、USB
  `0403:6010`、シリアル番号 `FACTORYAIOT_PRO`、COM4 を確認。
  `UartProbe` を SRAM にロードし、115200 baud・5 秒で 57,536 byte を受信、
  全 byte が `0x55` であることを確認した。
  SoC も SRAM ロード後に起動バナー、`[tick] 1s` から `4s`、
  `[rx] Z (0x0000005a)` を確認 (5 秒、301 byte)。使用ビットストリームの SHA256 は
  `85092438ebff5ad53495c0b055b73a3ef0261a4c00b4747b03208edb25e0ba5f`。
- `make por-test` — リセット回路を Yosys で展開した RTL と Gowin セルへの合成後の
  両方で、初期リセット、256 クロック後の解除、その後 512 クロックの非再アサートを検証する。
  `make all` に含まれる。ログは `sim/por/` に保存する。
- 2026-09-07 の修正後 `make all` は合格。Veryl 組込テスト 7 件、ISA 76 件、
  Spike 照合 77 件、カバレッジ予算、FPGA シミュレーション、`por-test` を確認した。
- Arty A7-35 — yosys 合成まで**実施**。配置配線以降は openXC7 が必要で、本リポジトリ
  の検証環境には導入できていない
- ピン配置は Tang が Sipeed の TangPrimer-20K-example と LiteX のプラットフォーム
  定義、Arty が Digilent の Arty-A7-35-Master.xdc による

### LCD 単体の実機検証

Dock の DISPLAY コネクタに接続する 800×480 RGB LCD 用に、SoC とは独立した
カラーバー回路を用意した。ピン配置、水平・垂直タイミング、PLL の分周比は
[Sipeed の 5 インチ用例](https://github.com/sipeed/TangPrimer-20K-example/tree/e469df4c0c9c41824f405a8515decf24ef1e8e6f/RGB_lcd/800x480_5inch_lcd)
の仕様値を参照した。接続パネルの型番は未確定で、このプロファイルとの適合性は表示で確認する。
実装は `fpga/tang_primer_20k/lcd_timing.veryl`、Gowin PLL の接続とリセット同期は
`lcd_clock.veryl`、単体表示トップは `lcd_probe.veryl` にある。

```bash
make lcd-test   # 12フレームの同期幅、有効領域、クリッピング、リセットを確認
make fpga-lcd   # sim/fpga/lcd/lcd.fs
```

```powershell
.\scripts\flash.ps1 -Suite C:\path\to\oss-cad-suite -Bitstream sim/fpga/lcd/lcd.fs
```

33 MHz、1056×505 の総画素数で約 61.88 Hz。左から白・黄・シアン・緑・マゼンタ・赤・青・黒の
各 100 画素幅の縦帯を表示する。ロードすると SRAM 上の SoC を置き換える。
SoC に戻す場合は `scripts/flash.ps1` に `sim/fpga/tang/soc.fs` を指定する。
`lcd-test` は `make all` に含まれる。ビルドログは `sim/fpga/lcd/` に保存する。

2026-09-07: `lcd-test`、33 MHz の配置配線、JTAG SRAM ロードに成功。利用者による目視でも
8 色のカラーバーの正常表示を確認した。
ビットストリーム SHA256: `49b01aaf6496f25b4e6894b80cc469518ac1f9b7011471c6316e745835d06593`。

### SoC からの LCD 制御

`make fpga-lcd-soc` は CPU、UART、LCD を統合した `sim/fpga/lcd_soc/soc.fs` を生成する。
CPU は 27 MHz、LCD は PLL の 33 MHz で動作する。ビルドログは `sim/fpga/lcd_soc/` に保存する。

```powershell
.\scripts\test-board.ps1 -Suite C:\path\to\oss-cad-suite -Port COM4 -Mode LcdSoc
```

`LcdSoc` は通常の SoC 起動検証に加えて LCD の検出、2 回以上の描画反映応答、
タイムアウトがないことを確認する。起動時は濃青の背景に黄色の 120×120 画素の矩形を表示し、
毎秒 x 座標を 40、140、240、340、440、540 と移動する。y 座標は 180。
UART の `r` / `g` / `b` は矩形を赤 / 緑 / 青に変更し、`c` はカラーバー、`m` は矩形に切り替える。
検証スクリプトが送信する `Z` は矩形をマゼンタに変更する。

LCD レジスタは FPGA 専用の外部バスポート経由で `0x1200_0000` に配置する。
共有 `Soc` と Linux シミュレータの構成は変更せず、Linux DTS にこのデバイスは追加しない。
通常の Tang / Arty トップでは外部バスの読み出しを 0 に接続する。

| オフセット | 読み書き | 内容 |
|---|---|---|
| `0x00` | RW | bit 0: 1 = カラーバー、0 = 矩形 |
| `0x04` | RW | 背景色 RGB565 |
| `0x08` | RW | 矩形色 RGB565 |
| `0x0c` / `0x10` | RW | 左上 x (10 bit) / y (9 bit) |
| `0x14` / `0x18` | RW | 右下 x (10 bit) / y (9 bit)、この座標は矩形に含まない |
| `0x1c` | RW | read bit 0: busy、write bit 0: 描画設定の commit |
| `0x20` | RO | ID `0x4c434431` (`LCD1`) |

設定レジスタは byte enable に従って更新し、未使用 bit は 0 とする。
窓は 256 byte で、予約領域と窓外は 0 を返す。busy 中の commit は無視する。
commit 時に設定一式を保持し、要求と応答の toggle をそれぞれ 2 段同期する。
画素側は次のフレーム先頭のブランキング期間に設定を一括反映して応答するため、
描画途中で色や座標が切り替わらない。busy 中に次の設定を書いても、保持済みの設定は変わらない。
PLL のロック喪失時は両クロック領域の制御をリセットする。

合成対象はすべて Veryl で記述する。MMIO は `lcd_mmio.veryl`、CPU と表示回路の接続は
`lcd_system.veryl`、実機トップは `lcd_soc.veryl` にある。[Veryl の外部モジュール参照](https://doc.veryl-lang.org/book/05_language_reference/10_systemverilog_interoperation.html)
を使った `$sv::rPLL` は Gowin の
ハードウェアプリミティブへの参照であり、手書き SV のラッパーは使用しない。
合成入力の SV はすべて `veryl build` による `target/` 以下の生成物である。
`make lint` は `src/` と `fpga/` への `.sv` / `.v` の追加も検出する。

テストベンチは既存の SV / C++ による独立した参照モデルを拡充した。

| ターゲット | 検証内容 |
|---|---|
| `lcd-test` | 12 フレーム全画素、同期・DE・フレーム開始、画面端の 1 画素、全面描画、クリッピング、空・逆転座標、描画中のリセット |
| `lcd-mmio-test` | クロック半周期 5/7、11/3、3/13 の 3 条件。それぞれ 112 件の byte enable 検証、16 回の設定一括反映、全予約ワード、busy 中の書き込み、未完了要求のリセットと再 commit |
| `lcd-reset-test` | 非同期リセット、各クロック 2 エッジ後の解除、画素クロック停止・再開、繰り返しのロック喪失 |
| `lcd-soc-test` | 実ファームウェアで 800 万 CPU サイクル。黄色と Z/r/g/b の色変更、c/m の表示モード変更、矩形の形状、タイマによる移動、フレーム途中の設定混在がないこと |

すべて `make all` と CI に含まれる。`make veryl-test` は `src/*.veryl` を入力として
既存の 7 件を検証する。デバイスライブラリを必要とする基板トップはその多重トップに含めず、
上記の専用テストと実機用合成で検証する。

2026-09-07 (Veryl 統一前の実機記録): 統合後の `make all` と CI に合格。配置配線後の最大周波数は CPU 側
38.57 MHz、画素側 158.23 MHz で、27 MHz / 33 MHz の制約に合格した。
実機 SRAM ロード後、COM4 の 5 秒間の検証で LCD 検出、描画反映応答、タイマ、
`Z` 受信を確認した。利用者による目視でも、濃青の背景上でマゼンタの矩形が毎秒移動する
統合版の表示が期待どおりであることを確認した。
ビットストリーム SHA256: `9f398259e1270307651bea230cb9c916f446b82c31bb39d6fa2b06d6a22e155e`。

2026-09-07: 合成対象の Veryl 統一後も `make all` に合格。上記の拡充したテストを含み、
CPU 描画では 18 フレームを検証した。単体カラーバー版のビットストリーム生成も確認した。
Veryl 統一コミット `4a1bd89` の CI に合格し、統合版も配置配線と実機の `LcdSoc` 検証に合格。
配置配線後の最大周波数は CPU 側 39.52 MHz、画素側 187.02 MHz で、制約は 27 MHz / 33 MHz。
タイミングと使用資源のレポートは `sim/fpga/lcd_soc/timing.json` に保存する。
実機 UART では再起動後の LCD 検出、描画反映応答、タイマ、`Z` 受信を確認した。
ビットストリーム SHA256: `40bac365ce8f971d240ac5aa6a2e4c69c1fff5579c6dbbb2afe4f97662b9eb0a`。
同日の再検証では、この Veryl 版を SRAM にロードして 12 秒間観測し、矩形の x 座標が
40 から 540 まで移動した後に 40 へ戻る更新応答、11 回のタイマ出力、`Z` 受信を確認した。
利用者による目視でも、濃青の背景とマゼンタの矩形の周期的な移動が正常であることを確認した。

### FPGA 例の制限

Linux 実機起動、LCD ブートログ、GUI への拡張は [実装範囲・検証結果と今後の計画](docs/tang-linux-lcd.md)
に記録する。固定 nextpnr では DDR3 の DQS 配置が未対応のため、DDR診断には固定した
GOWIN専用コンテナを使う。Veryl製PHY・初期化・受信trainingと独立診断を実装済みであり、
[refresh保持、byte mask、アドレスbitと容量末尾](docs/ddr-multi-pattern.md)の試験は
それぞれ実機3回で成功している。CPUからDDR3への接続とLinuxのUART起動も実機確認済みである。

- 基本LCD SoCの描画はカラーバーと単一矩形。Linux LCD版はDDR framebuffer・fbcon・簡易GUIを別途実装している（検証状況は冒頭参照）。
- 基本SoCとLCD SoCは外部 DRAM に接続していないため、RAM はオンチップのみ (Tang 32KiB / Arty 64KiB)。
  Linux は載らず、ベアメタル専用である
- Tang の PMP は 4 エントリである (上記)。ベアメタルのファームウェアは M-mode のみで
  動き PMP を既定の全許可のままにするため、機能上の差は出ない
- Tang の基本 SoC は core board のピンだけを使う。LCD 版は DISPLAY コネクタ付き Dock と
  上記のタイミングに適合する RGB LCD を必要とする。リセットは電源投入時のカウンタで生成する

## 既知の制限

- S-mode と MMU は実装しない (NOMMU 構成のみ)
- Sdtrig (デバッグトリガ) は実装しない。tselect は非ゼロを返し「トリガ無し」を示す
- PLIC は 1 コンテキスト固定。`Plic` のソース数は `SRC_COUNT` パラメータで変えられる
  が、レジスタは 32bit 1 ワード分なので最大 31 ソース。本プラットフォームが繋ぐ本数は
  `RvPkg::PLIC_SRC_COUNT` (= 1、UART) で、SoC の `i_irq_src` 幅と PLIC への引き渡しは
  そこから決まる。DTS の `riscv,ndev` と揃えること
- CLINT は 1 hart 固定。mtime の歩進はプラットフォームが `i_mtime_tick` で与える
- UART と SYSCON はテストベンチ (C++) 側のままである

## ライセンス

third_party/riscv-tests は上流の LICENSE (BSD) に従う。Linux カーネルは上流の
ライセンス (GPL-2.0) に従い、本リポジトリにはソースを含まない。
