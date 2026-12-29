---
title: "依存関係ゼロ・読み取り専用でVPS過剰割り当てとDocker UFWバイパスを15秒診断するCLI「servercostindex-online」"
emoji: "🛡️"
type: "tech"
topics: ["python", "docker", "vps", "linux", "gpu"]
published: true
---

Ubuntu 24.04+ / Debian 12+ の PEP 668 環境でもシステムを汚さずに `uvx` / `pipx` で即実行できる、**完全読み取り専用・依存ゼロ**の Python CLI **`servercostindex-online`** を PyPI に公開しました。

```bash
uvx servercostindex-online vps
uvx servercostindex-online firewall
uvx servercostindex-online gpu
```

## 何が分かるか
1. **`sci vps`**: CPU世代・KVM/LXC・`%steal`・4K同期IOPS・OOM履歴を A〜F で採点
2. **`sci firewall`**: `0.0.0.0` バインドで UFW をバイパスする Docker コンテナと公開 LLM ポート (`11434`, `8000`) を検出
3. **`sci gpu`**: `nvidia-smi` トポロジと CUDA Error 803 / Blackwell `sm_120` 互換性チェック
4. **`sci tco`**: 24ヶ月VPS実質コスト & 自前GPU 100万トークン単価

- PyPI: https://pypi.org/project/servercostindex-online/
- Webツール (YABSアナライザー): https://servercostindex.online/ja/tools/yabs-node-analyzer/
