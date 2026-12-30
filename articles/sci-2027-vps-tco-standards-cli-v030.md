---
title: "VPS・GPU比較標準 SCI-2027.1 と servercostindex-online v0.3.0（24ヶ月TCO・FinOps・Port 25検証）"
emoji: "📏"
type: "tech"
topics: ["vps", "linux", "python", "cli", "cloud"]
published: true
---

## ServerCostIndex 2027 比較標準（SCI-2027.1）と `servercostindex-online v0.3.0`

VPS・専用サーバー・クラウドGPUの料金比較では、**初年度プロモ価格と2年目以降の更新価格（Renewal Cliff）**、**IPv4/バックアップ追加費用**、**SMTP Port 25 可否**、および**未公開スペックの扱い**を統一基準で比較することが不可欠です。

ServerCostIndexでは、国際標準・研究機関の手法を参照した **8グループ規範レジストリ（`SCI-STD-2027.1`）** と **`SCI-2027.1` 比較標準**、およびゼロ依存CLI **`servercostindex-online v0.3.0`**（PyPI）を公開しました。

## 動画チュートリアル（YouTube）

- **インストールから 24ヶ月 TCO 実測比較までの手順（YouTube）**: https://youtu.be/3INfcYu5y3s

## 採用・参照している 8 グループの標準・指標（`SCI-STD-2027.1`）

| グループ | 参照規格・機関 | ServerCostIndex での具体的実装 |
| :--- | :--- | :--- |
| クラウド分類 | NIST SP 800-145 / ISO/IEC | IaaS・ベアメタル定義、共有vCPUと専有CPUの区別 |
| コスト・TCO | FinOps Unit Economics | `TCO24` 計算式、`/vCPU`・`/GB RAM`・GPU `730時間/月` 換算 |
| ネットワーク・SMTP | IETF RFC 5321 / 6409 / 8314 | Port 25（リレー）と Port 587（サブミッション）の分離記載 |
| ベンチマーク | SPEC RG-2019 / MLCommons | 単発ではなく `--repeat N` 中央値（min/max付記）、VRAM/精度明記 |
| ネットワーク実測 | RIPE NCC (RIPE Atlas) | 観測RTTと契約SLAの分離表記 |

※外部機関・規格の参照は再現可能な定義・計算手順の導入を意味し、第三者機関による認証や推奨を意味するものではありません。

## CLI クイックスタート（外部依存ゼロ・Python 3.8+）

```bash
# インストール不要で 3回反復（中央値）VPS診断を実行（ネットワーク通信0）
uvx servercostindex-online vps --repeat 3

# Docker による UFW バイパス・公開バインド（0.0.0.0）を検査
uvx servercostindex-online firewall

# 検証済み 4GB VPS の 24ヶ月実質TCO・更新料・Port 25 状態を比較
uvx servercostindex-online find "4gb vps" --compare

# JSON（--json）で SCI-2027.1 メタデータ・根拠URL付き出力
uvx servercostindex-online tco vps --promo 5 --renew 10 --vcpu 4 --ram 8 --cpu-alloc shared --json
```

### ルール上の主要ポイント
1. **欠損値を捏造しない**: 未公開項目は `0` や `不可` と書かず明示的に **`"Not disclosed"`** を出力します。
2. **24ヶ月実質コスト基準**: `TCO24 = 初期費用 + (プロモ月数 × プロモ月額) + (更新月数 × 更新月額) + (24 × 必須オプション) - 保証クレジット` で算出します。

## 公式ドキュメント・オープンソースリポジトリ

- **比較標準仕様（SCI-2027.1）**: https://servercostindex.online/en/research/comparison-standard-2027/
- **8グループ規範レジストリ（SCI-STD-2027.1）**: https://servercostindex.online/en/standards-and-methodology/
- **検証方法・訂正履歴**: https://servercostindex.online/en/methodology/
- **GitHub（標準仕様 & JSON Schema）**: https://github.com/salalsall123-crypto/servercostindex-tco-tools
- **GitHub（CLI ソースコード `v0.3.0`）**: https://github.com/salalsall123-crypto/servercost-tco
- **PyPI パッケージ**: https://pypi.org/project/servercostindex-online/
- **Zenodo アーカイブ DOI**: https://doi.org/10.5281/zenodo.25799183
