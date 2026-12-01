# Kunrenbusan（生産計画管理）

ライン（機種）ごとの作動時間（h）とソーティー（s）の年間・月間・週間計画を管理する、1つの HTML ファイルで動くアプリです。外部への通信はなく、データはブラウザの localStorage（`seisanKeikaku.v1`）に保存します。中のデータはすべて架空（ダミー）です。

## 使い方

`kunrenbusan_v0.1.4.html` をブラウザ（Chrome / Edge）で開くだけで使えます。

GitHub Pages では https://adeliae8888.github.io/Kunrenbusan/ で最新版が開きます（`index.html` は最新版と同じ中身です）。

## フォルダ

| 場所 | 内容 |
|---|---|
| `kunrenbusan_v0.1.4.html` | 最新版 |
| `word/` |  Word 版（HTML の全文を1行1段落で収録。テキストに戻して .html で保存すると使えます） |
| `excel/` | Excel 出力のマスター見本（週間・月間・年間） |
| `old/`, `word/old/` | 前の版 |
| `integration/` | ScheduleBoard の管理者あての改修依頼書と参考実装 |

## 版の履歴

- 0.1.4（2026-12-01）月間を s 入力・h 自動計算に、月間上段に3カード、年間に月別実績の手入力
- 0.1.3 Excel 出力（差し込み記号のマスター方式）
- 0.1.2 連携設定、ScheduleBoard 用の翌日計画、MRK 実績・勤務割の取込
