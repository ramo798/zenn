---
title: "9年前のKindle Paperwhiteを脱獄して、DuckDB（quack）× ESP32で「1充電5週間」の壁掛けダッシュボードを作った"
emoji: "📟"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["kindle", "duckdb", "esp32", "homelab", "docker"]
published: false
---

<!--
  【プロット下書き】2026-12-31 作成
  - 対象リポジトリ: ramo798/home-lab-eke-dashboard
  - 連動 YouTube 企画: 「9年前のKindleを脱獄して、1充電5週間の壁掛けダッシュボードにした」
  - 連動 Zenn 記事: articles/esp32-ble-hygrometer-dashboard.md
  - 公開前チェック: 画面スクショは必ずダミーデータ／名前・実IP・Tailscaleドメインをマスクする
-->

## この記事の狙い（メタメモ）

- **読者像**: 余っている古い Kindle をホームラボの壁掛けディスプレイに再利用したい人、DuckDB のサーバーモード（`quack`）や Proxmox LXC + Docker Compose の軽量運用に興味があるエンジニア。
- **一番の見どころ**:
  1. タブレット常時点灯と違い、**9 年前の Kindle（e-ink）なら夜も眩しくなく、電池消費は実測 2.8%/日＝1 充電で約 5 週間持つ**実用性。
  2. バックエンドが **DuckDB サーバーモード（`quack` / `duckdb -serve`）** で、外部 API（ピヨログ）＋ ESP32-S3 温湿度センサーの複数プロセス書き込み＆集計 SQL を 1 台に集約しているモダンさ。
  3. Mac で `linux/amd64` ビルドして `docker save | gzip | ssh` で Proxmox LXC へ流し込む現実的なデプロイ運用。

---

## 記事構成プロット

### 1. はじめに：完成写真と「なぜタブレットではなく 9 年前の Kindle か」
- 完成した壁掛けダッシュボードの写真（※表示内容はダミーデータで撮影）。
- 育児・生活ログや部屋の温湿度を「スマホを開かずにパッと見たい」課題。
- 古い iPad / Android タブレットだと **常時給電ケーブルが邪魔・夜に眩しい・画面焼き付き** がある → **余っていた 9 年前の Kindle Paperwhite（e-ink）** なら無発光で目に優しく、1 充電で約 5 週間持つ！

### 2. システム全体構成（`home-lab-eke-dashboard`）
- アーキテクチャ図（Mermaid）：
  - `ピヨログ API` → `collectors/piyolog`
  - `BLE 温湿度計` → `ESP32-S3` → `collectors/sensor-ingest`
  - 複数コレクター → `DuckDB Server (quack / duckdb -serve)`（永続化 `./data`）
  - `web`（DuckDB を SQL 集計 → e-ink 向け白黒 HTML レンダリング → グレースケール PNG 生成・HTTP 配信）
  - `脱獄済み Kindle Paperwhite`（定期的に PNG を取得して画面描画）

### 3. データ基盤：DuckDB をサーバーモード（`quack`）で運用する理由
- 通常 DuckDB は単一プロセス書き込み制約があるが、`quack` 拡張（`duckdb -serve`）を使うことで、`piyolog` コレクター・`sensor-ingest`・`web` 集計の複数コンテナから `ATTACH 'quack:...'` で同時アクセスできる。
- Postgres や InfluxDB を別々に立てず、単一ファイルベースの手軽さと分析 SQL の書きやすさを両立した設計（スキーマ例・集計 SQL の抜粋）。

### 4. データ収集パイプライン（API ＋ ESP32-S3）
- `collectors/piyolog`: 育児ログ（授乳・ミルク・睡眠など）を定期取得して DuckDB へ upsert。
- `collectors/sensor-ingest`: ESP32-S3 が BLE 温湿度計から拾った環境データを LAN HTTP で受信して保存（ESP32 側の詳細は連動記事へリンク）。

### 5. Kindle e-ink 向け描画・脱獄・省電力運用のコツ
- **サーバ側（`web`）**: Kindle の解像度・グレースケールに合わせた白黒高コントラスト HTML テンプレート → ヘッドレス描画で PNG 出力（文字サイズ・太字・コントラスト設計のコツ）。
- **Kindle 側**: 脱獄（WinterBreak2 / KOReader・scriptlet 運用）＋ 定期 wake → Wi-Fi 接続 → PNG 取得・描画 → スリープのサイクルで **電池消費 2.8%/日（約 5 週間稼働）** を実現した実測データ。
- 運用上の罠：DHCP 固定割り当て、端末フリーズ時の電源ボタン 40 秒長押し、ログ確認（`/mnt/us/eke-dashboard/dashboard.log`）。

### 6. Proxmox LXC + Docker Compose のビルドレス・デプロイ
- Proxmox LXC（`nesting=1` / `keyctl=1`）上で Docker Compose 稼働。
- LXC 側でビルドせず、手元 Mac で `linux/amd64` イメージをビルドして `docker save | gzip | ssh 'gunzip | docker load'` パイプで転送する `./deploy.sh` の仕組みとメリット。

### 7. まとめ＆今後の拡張
- 9 年前のガジェットが「最も実用的な家庭内インフラ」として蘇った。
- 今後の展望：3D プリンタで壁掛け用スマートマウント自作、他のセンサー追加、YouTube 動画（制作＆実測ログ編）へのリンク。

---

## 執筆前に揃える素材（TODO）
- [ ] 壁掛け Kindle ダッシュボードの実写写真（ダミーデータ表示版）
- [ ] バッテリー消費推移の実測ログ（2.8%/日・約 5 週間の裏付けグラフ）
- [ ] `db/init.sql`・集計 SQL・`docker-compose.yml`・`deploy.sh` の抜粋（実 IP / Tailscale ホスト名 / シークレットはすべてプレースホルダ化）
- [ ] e-ink 向け PNG 生成のビフォー・アフター比較（普通の Web UI vs 白黒最適化 UI）
- [ ] （動画公開後）YouTube 動画の埋め込み URL
