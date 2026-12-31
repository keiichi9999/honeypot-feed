# Honeypot Threat Feed — 2026-12-31

TLP:CLEAR — 自由に利用・再配布できます（TLP:CLEARの場合）。

- 生成日: 2026-12-31T10:36:40.000Z
- 提供元: hpadmin honeypot
- 収集元: インターネットに公開したハニーポット（受動観測）
- 収録: 攻撃元IP 100 件 / 検体ハッシュ 430 件（うちAkira関連 IP 0・hash 0）

## ファイル
- `blocklist-ips.txt` … 攻撃元IP一覧（ファイアウォール投入用）
- `ips.csv` … IP＋信頼度・国・観測数・タグ
- `malware-hashes.txt` / `hashes.csv` … 捕獲検体のSHA-256
- `feed.stix.json` … STIX 2.1 バンドル
- `misp-event.json` … MISPイベント（インポート用）

## 注意
- 信頼度(confidence)は観測挙動に基づく目安です。遮断の前に各環境でご確認ください（誤検知の可能性）。
- スキャンのみの低挙動IPは既定で除外しています（--min-score）。
- 収録は攻撃者側の指標のみ。被害者情報・内部情報は含みません。
