# 🚀 デプロイエラー修正ガイド / Quick Fix Guide

## エラーが出た場合の対処法（3ステップ）

### ステップ1: 更新されたファイルをGitHubにプッシュ ✅

```bash
# 全ての変更をステージング
git add .

# コミット
git commit -m "Fix deployment errors - update requirements"

# GitHubにプッシュ
git push origin main
```

### ステップ2: Streamlit Cloudで再起動

1. https://share.streamlit.io にアクセス
2. あなたのアプリを選択
3. 右上の "⋮" (メニュー) をクリック
4. "Reboot app" を選択
5. 3-5分待つ

### ステップ3: それでも動かない場合

#### オプションA: CatBoostを無効化（最も一般的な解決策）

`requirements.txt`を編集：

```txt
streamlit>=1.28.0
pandas>=2.0.0
numpy>=1.24.0,<2.0.0
scikit-learn>=1.3.0
xgboost>=1.7.0
lightgbm>=4.0.0
plotly>=5.14.0
openpyxl>=3.1.0
# catboost>=1.2.0  ← この行をコメントアウト
```

`app.py`を編集（CatBoost関連を削除）：

```python
# 1. インポート文から削除
# from catboost import CatBoostRegressor  ← この行を削除

# 2. modelsディクショナリから削除
models = {
    'Linear Regression': LinearRegression(),
    'Ridge': Ridge(alpha=1.0),
    # ... 他のモデル
    # 'CatBoost': CatBoostRegressor(...),  ← この行を削除
}

# 3. MODEL_PERFORMANCEディクショナリから削除
MODEL_PERFORMANCE = {
    'Gradient Boosting': {...},
    'Extra Trees': {...},
    # 'CatBoost': {...},  ← この行を削除
}
```

変更後：
```bash
git add .
git commit -m "Remove CatBoost"
git push origin main
```

#### オプションB: 軽量版を使用

```bash
# 軽量版requirements.txtを使用
cp requirements_lite.txt requirements.txt

git add requirements.txt
git commit -m "Use lightweight requirements"
git push origin main
```

## 主な変更点（すでに適用済み）

### ✅ requirements.txt
- バージョンを ">=" に変更（互換性向上）
- numpy バージョンを "<2.0.0" に制限

**変更前:**
```txt
streamlit==1.31.0
pandas==2.2.0
catboost==1.2.2
```

**変更後:**
```txt
streamlit>=1.28.0
pandas>=2.0.0
numpy>=1.24.0,<2.0.0
```

### ✅ .python-version 追加
Python 3.11を指定

### ✅ packages.txt 追加
システム依存関係を指定

## デプロイ状況の確認方法

### Streamlit Cloudのログを見る

1. Streamlit Cloudダッシュボード
2. アプリを選択
3. "Manage app" ボタン
4. "Logs" タブ
5. エラーメッセージを確認

### よくあるエラーメッセージと対処法

#### ❌ "ERROR: Could not find a version that satisfies..."

**対処法:** requirements.txtのバージョン指定を緩和
```txt
package>=1.0.0  # "==" ではなく ">=" を使用
```

#### ❌ "ERROR: No matching distribution found for catboost"

**対処法:** CatBoostをコメントアウト（オプションAを実行）

#### ❌ "MemoryError"

**対処法:** モデル数を減らす
- 重要なモデルのみ残す: Gradient Boosting, Ridge, Random Forest
- MLPとCatBoostを削除

#### ❌ "ModuleNotFoundError: No module named 'xxx'"

**対処法:** requirements.txtに追加
```txt
xxx>=1.0.0
```

## テスト済み動作環境

### ✅ 推奨構成（12モデル）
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
- Linear Regression ✓
- Ridge ✓
- Lasso ✓
- ElasticNet ✓
- Random Forest ✓
- Extra Trees ✓
- Gradient Boosting ⭐ ✓
- XGBoost ✓
- LightGBM ✓
- SVR ✓
- KNN ✓
- MLP ✓

### ✅ 軽量版（6モデル）
```txt
streamlit>=1.28.0
pandas>=2.0.0
numpy>=1.24.0,<2.0.0
scikit-learn>=1.3.0
plotly>=5.14.0
openpyxl>=3.1.0
```

**モデル:**
- Linear Regression ✓
- Ridge ✓
- Gradient Boosting ⭐ ✓
- Random Forest ✓
- SVR ✓
- KNN ✓

## ローカルでのテスト

デプロイ前にローカルで動作確認することを推奨：

```bash
# 1. 仮想環境作成
python -m venv venv

# 2. 有効化
source venv/bin/activate  # Mac/Linux
# または
venv\Scripts\activate  # Windows

# 3. インストール
pip install -r requirements.txt

# 4. 起動
streamlit run app.py

# 5. ブラウザで確認
# http://localhost:8501
```

ローカルで動けば、Streamlit Cloudでも動く可能性が高いです。

## まだ解決しない場合

### サポートオプション

1. **TROUBLESHOOTING.md** を読む（詳細なガイド）
2. **Streamlit フォーラム** に質問投稿
   - https://discuss.streamlit.io/
3. **GitHub Issues** で報告

### 必要な情報

質問時に以下を含めてください：
- エラーメッセージの全文（ログから）
- requirements.txt の内容
- Python バージョン
- 試した解決方法

## 成功の確認

✅ デプロイ成功のサイン：
- ログに "You can now view your Streamlit app in your browser"
- アプリURLでページが表示される
- サイドバーでデータ入力が可能
- 予測ボタンが動作する

## アプリの最終チェックリスト

デプロイ後、以下を確認：

- [ ] 言語切り替えが動作する
- [ ] 単一患者モードで予測できる
- [ ] Excelテンプレートがダウンロードできる
- [ ] Excelファイルがアップロードできる
- [ ] 一括処理が実行できる
- [ ] 結果がダウンロードできる
- [ ] グラフが表示される
- [ ] SEメーターが動作する

---

**このファイルの全ての修正はすでに適用済みです！**
GitHubにプッシュしてStreamlit Cloudで再起動してください。

```bash
git add .
git commit -m "Fix deployment with updated requirements"
git push origin main
```

その後、Streamlit Cloudで **Reboot app** を実行してください！ 🚀
