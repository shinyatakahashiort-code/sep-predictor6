# 🔧 トラブルシューティングガイド / Troubleshooting Guide

## デプロイエラー / Deployment Errors

### エラー: "Requirements installation failed"

このエラーが発生した場合、以下の解決方法を試してください。

#### 解決方法 1: requirements.txtを更新 ✅ (推奨)

既存の`requirements.txt`は互換性の高いバージョンに更新済みです。
GitHubに再プッシュしてください：

```bash
git add requirements.txt
git commit -m "Fix requirements versions"
git push origin main
```

Streamlit Cloudで「Reboot」をクリック。

#### 解決方法 2: 軽量版を使用

`requirements_lite.txt`を使用：

```bash
# requirements_lite.txtをrequirements.txtにコピー
cp requirements_lite.txt requirements.txt

git add requirements.txt
git commit -m "Use lightweight requirements"
git push origin main
```

#### 解決方法 3: Python バージョンを指定

プロジェクトルートに`.python-version`ファイルを作成：

```bash
echo "3.11" > .python-version
git add .python-version
git commit -m "Specify Python version"
git push origin main
```

#### 解決方法 4: モデルを段階的に追加

CatBoostが問題の原因になることが多いです。

**ステップ1**: CatBoostをコメントアウト

`requirements.txt`:
```txt
streamlit>=1.28.0
pandas>=2.0.0
numpy>=1.24.0,<2.0.0
scikit-learn>=1.3.0
xgboost>=1.7.0
lightgbm>=4.0.0
plotly>=5.14.0
openpyxl>=3.1.0
# catboost>=1.2.0  ← コメントアウト
```

**ステップ2**: app.pyからCatBoostを削除

```python
# この行を削除
from catboost import CatBoostRegressor

# models辞書からCatBoostを削除
models = {
    # ... 他のモデル
    # 'CatBoost': CatBoostRegressor(...),  ← この行を削除またはコメントアウト
}

# MODEL_PERFORMANCE辞書からもCatBoostを削除
```

### エラー: "Out of memory"

#### 解決方法:

1. **モデル数を減らす**
   - 使用するモデルを5-7個に制限
   - 重いモデル（MLP, CatBoost）を削除

2. **データ処理を最適化**
   ```python
   @st.cache_resource
   def load_models():
       # モデル読み込みをキャッシュ
       pass
   ```

3. **Streamlit Community Cloudの制限**
   - メモリ: 1GB
   - CPU: 1 core
   - 大量データ処理は避ける

### エラー: "Module not found"

#### 解決方法:

`requirements.txt`に必要なパッケージが全て含まれているか確認：

```txt
streamlit>=1.28.0
pandas>=2.0.0
numpy>=1.24.0,<2.0.0
scikit-learn>=1.3.0
xgboost>=1.7.0
lightgbm>=4.0.0
plotly>=5.14.0
openpyxl>=3.1.0
```

### エラー: "Port already in use"

ローカル開発時のエラー。

#### 解決方法:

```bash
# ポートを変更
streamlit run app.py --server.port 8502

# または既存プロセスを終了
pkill -f streamlit
```

## よくある問題 / Common Issues

### 1. アプリが起動しない

**チェックリスト:**
- [ ] `app.py`ファイル名が正しいか
- [ ] `requirements.txt`が存在するか
- [ ] GitHubリポジトリが公開されているか
- [ ] ブランチが正しいか（main/master）

### 2. モデルの予測ができない

**原因:**
- モデルファイルが存在しない
- モデルが訓練されていない

**解決方法:**
```python
# app.pyではモデルを自動初期化
@st.cache_resource
def load_models():
    models = {
        'Gradient Boosting': GradientBoostingRegressor(...),
        # 訓練済みモデルがなくても動作
    }
    return models
```

### 3. Excelアップロードができない

**原因:**
- ファイルサイズが大きすぎる（>200MB）
- 形式が正しくない

**解決方法:**
- ファイルサイズを確認
- テンプレートを使用
- `.xlsx`または`.xls`形式を使用

### 4. グラフが表示されない

**原因:**
- Plotlyバージョンの問題

**解決方法:**
```txt
# requirements.txt
plotly>=5.14.0  # バージョンを確認
```

## Streamlit Cloud 固有の問題

### デプロイが遅い

**対処法:**
1. キャッシュをクリア
2. アプリを再起動（Reboot）
3. リソース使用量を確認

### アプリがスリープする

**仕様:**
- 無料プランでは一定時間アクセスがないとスリープ
- 再アクセス時に自動起動（数秒かかる）

### ログを確認する方法

1. Streamlit Cloudダッシュボード
2. アプリを選択
3. "Manage app" → "Logs"
4. エラーメッセージを確認

## デバッグ手順

### ステップ1: ローカルでテスト

```bash
# 仮想環境を作成
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# 依存パッケージをインストール
pip install -r requirements.txt

# アプリを起動
streamlit run app.py
```

ローカルで動作すれば、デプロイも成功する可能性が高いです。

### ステップ2: ログを確認

Streamlit Cloudのログから具体的なエラーメッセージを確認：

```
ERROR: Could not find a version that satisfies...
→ requirements.txtのバージョンを修正

ModuleNotFoundError: No module named 'xxx'
→ requirements.txtに追加

MemoryError
→ モデル数を減らす
```

### ステップ3: 最小構成でテスト

**最小限のrequirements.txt:**
```txt
streamlit>=1.28.0
pandas>=2.0.0
numpy>=1.24.0,<2.0.0
scikit-learn>=1.3.0
plotly>=5.14.0
openpyxl>=3.1.0
```

これで動作すれば、他のパッケージを1つずつ追加。

## 推奨構成

### 安定版 (推奨)

```txt
streamlit>=1.28.0
pandas>=2.0.0
numpy>=1.24.0,<2.0.0
scikit-learn>=1.3.0
xgboost>=1.7.0
lightgbm>=4.0.0
plotly>=5.14.0
openpyxl>=3.1.0
```

**モデル:**
- Linear Regression
- Ridge
- Lasso
- ElasticNet
- Random Forest
- Extra Trees
- Gradient Boosting ⭐
- XGBoost
- LightGBM
- SVR
- KNN
- MLP

### 軽量版 (高速デプロイ)

```txt
streamlit>=1.28.0
pandas>=2.0.0
numpy>=1.24.0,<2.0.0
scikit-learn>=1.3.0
plotly>=5.14.0
openpyxl>=3.1.0
```

**モデル:**
- Linear Regression
- Ridge
- Gradient Boosting ⭐
- Random Forest

## サポートが必要な場合

### 1. Streamlit フォーラム
https://discuss.streamlit.io/

### 2. GitHub Issues
リポジトリのIssuesで報告

### 3. エラーメッセージを共有
以下の情報を含めてください：
- エラーメッセージの全文
- requirements.txt の内容
- Python バージョン
- 試した解決方法

## クイックフィックス チートシート

| エラー | 解決方法 |
|--------|----------|
| Requirements installation failed | requirements.txtのバージョンを ">=" に変更 |
| CatBoost installation error | CatBoostをコメントアウト |
| Out of memory | モデル数を減らす |
| Module not found | requirements.txtに追加 |
| Port in use | `--server.port 8502` |
| App won't start | ファイル名とリポジトリ設定を確認 |
| Slow deployment | 軽量版を使用 |
| Can't upload Excel | ファイルサイズ確認（<200MB） |

---

**最終更新**: 2025-10-23
**バージョン**: 2.0.0

このガイドで解決しない場合は、Streamlit Cloudのログを確認し、具体的なエラーメッセージを特定してください。
