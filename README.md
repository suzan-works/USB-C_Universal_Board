# USB-C_Universal_Board｜USB-C給電ユニバーサル基板

USB-Cケーブルから試作回路に5 Vを供給する、36 × 47 mmのユニバーサル基板です。基板端の銅箔がUSB-Cケーブルのプラグと直接接触するため、電源入力用の変換基板や、そこから電源を引く配線を省けます。

![基板の表面（左）と裏面（右）。上端中央にUSB-C接点があり、その下に電源列と試作穴が並ぶ](images/プリント基板表裏.jpg)

左が表面、右が裏面です。表面の `5.1k` 表示の下にある2組のパッドは受電用抵抗の実装位置です。電源は、両面に印刷された `5V` と `G` の列から取り出せます。

## 目次

- [仕様](#仕様)
- [用途](#用途)
- [使い方](#使い方)
- [機械的な制約と注意事項](#機械的な制約と注意事項)
- [リポジトリの構成](#リポジトリの構成)
- [設計データを開く](#設計データを開く)
- [設計の出典とライセンス](#設計の出典とライセンス)
- [関連プロジェクト](#関連プロジェクト)
- [License (MIT)](#license-mit)

## 仕様

| 項目 | 設計内容 |
| --- | --- |
| 基板本体 | 36 × 47 mm（USB-C接点の突出部を除く）。秋月電子通商のDタイプと同じ縦横寸法 |
| 板厚 | 0.8 mm |
| 試作エリア | 2.54 mmピッチ、横14列 × 縦18行を基準に配置 |
| 電源入力 | USB Type-C、5 V受電専用 |
| 電源取り出し | 基板表示 `5V`（VBUS、＋）と `G`（GND、－） |
| 受電設定 | CC1–GND間とCC2–GND間に5.1 kΩを各1個 |
| 設計環境 | KiCad 9 |

Dタイプとの比較は基板本体の縦横寸法に限ります。ケースへの取り付けを検討する際は、接点の突出部を含む外形、取付穴の位置、実際に使える試作穴の配置を確認してください。[KiCad基板データ](USB-C_Universal_Board.kicad_pcb)

## 用途

![USB-Cケーブルを基板端に差し込み、試作エリアの赤色LEDが点灯している様子](images/使用例.jpg)

写真は、赤色LEDと電流制限抵抗を実装し、USB-Cケーブルから給電した例です。

LEDの点灯回路や、5 V入力に対応したマイコンモジュールの試作に使えます。VBUSにはUSB-Cの入力電圧がそのまま出るため、3.3 V専用の部品に給電するときは、別途3.3 Vレギュレータを用意してください。

USBデータ通信や、USB PDによる9 V・12 V・20 Vなどの電圧要求には対応していません。

## 使い方

1. **受電用抵抗を確認する。** CC1–GND間とCC2–GND間に、それぞれ5.1 kΩの抵抗を実装します。CC1とCC2は短絡させないでください。この2個の抵抗で電源側に受電機器の接続を知らせます。未実装の状態では、USB-C同士をつなぐC-to-Cケーブルで通常は給電が始まりません。
2. **無負荷で電圧と極性を確認する。** 電源を外し、テスターで基板の `5V` と `G` の間に短絡がないことを確認します。基板を支えてUSB-Cケーブルをまっすぐ差し込み、黒のテスター棒を `G`、赤を `5V` に当てて、約+5 Vを示すことを確認します。
3. **電源を外して試作回路をつなぐ。** 試作回路の電源入力を `5V`、グラウンドを `G` につなぎます。配線後にもう一度、電源とグラウンドの間に短絡がないことを確認してから給電してください。

## 機械的な制約と注意事項

USB-C接点には金属シェルがなく、基板端に直接力がかかります。抜き差しの少ない実験向けです。

- 抜き差しするときは基板を支え、ケーブルのプラグを持ってまっすぐ動かしてください。
- ケーブルを上下にこじったり、接続したケーブルで基板の重さを支えたりしないでください。

市販のUSB-Cレセプタクルと同等の保持力や挿抜寿命は保証していません。流用元が公表している接点の試験電流も、本基板の定格電流を示すものではありません。

## リポジトリの構成

```text
USB-C_Universal_Board/
├── README.md
├── .gitattributes
├── .gitignore
├── USB-C_Universal_Board.kicad_pro    # KiCadプロジェクト・設計ルール
├── USB-C_Universal_Board.kicad_sch    # 回路図
├── USB-C_Universal_Board.kicad_pcb    # 基板外形・配線・穴の配置
├── sym-lib-table                     # シンボルライブラリの参照設定
├── fp-lib-table                      # フットプリントライブラリの参照設定
├── libraries/
│   ├── PCB_USBC.kicad_sym
│   └── PCB_USBC.pretty/
│       └── PCBTypeC_10P.kicad_mod
└── images/                           # READMEに掲載する基板写真
```

## 設計データを開く

1. リポジトリ全体をクローンするか、ZIPでダウンロードして展開します。
2. KiCad 9でルート直下の [USB-C_Universal_Board.kicad_pro](USB-C_Universal_Board.kicad_pro) を開きます。
3. 電源回路は回路図エディタで、接点形状・基板外形・穴の配置はPCBエディタで確認できます。

専用シンボルとフットプリントは、`sym-lib-table` と `fp-lib-table` から `${KIPRJMOD}/libraries/` 以下を相対参照しています。`libraries/` をプロジェクトと一緒に置けば、グローバルライブラリへの追加は不要です。

## 設計の出典とライセンス

| 対象 | 作者・配布元 | ライセンス |
| --- | --- | --- |
| ユニバーサル基板の独自設計・配線、本READMEなどの文書 | suzan-works | [MIT License（全文）](#license-mit) |
| USB-C基板エッジ接点のフットプリントと、基板データに取り込んだ同じ接点形状 | Anas Malas / [AnasMalas/pcb-edge-usb-c](https://github.com/AnasMalas/pcb-edge-usb-c) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/legalcode)（[出典のLICENSE](https://github.com/AnasMalas/pcb-edge-usb-c/blob/main/LICENSE)） |

いずれの部分も、基板の製造・商用販売に利用できます。suzan-worksの設計・文書の全部または相当部分を再配布する場合は、末尾の著作権表示と許諾表示を残してください。出典に由来する接点形状は、引き続きCC0 1.0の条件で利用できます。

## 関連プロジェクト

- [USB-C_PCB_Receptacle](https://github.com/suzan-works/USB-C_PCB_Receptacle) — 同じUSB-C基板エッジ接点を小型の子基板にしたプロジェクトです。

## License (MIT)

Applies to the original design files and documentation by suzan-works. The USB-C edge contact geometry from AnasMalas/pcb-edge-usb-c remains under CC0 1.0.

```text
MIT License

Copyright (c) 2026 suzan-works

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
