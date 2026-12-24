# 第12回グループワークレポート
# アプリ名: 人生シミュレーションゲーム（仮）

概要:


## メンバーと担当

|  | 担当 |
|---|---|
| A | リーダー：README.md、マージ作成 |
| B | 結果発表画面作成 |
| C | イベント分岐の作成 |
| D | 入力画面・モード選択画面作成 |

## データ設計

| データ | 項目 | 型 | 内容 |
|---|---|---|---|
| 利用者（User） | name | 文字列 | 名前 |
|  | age | 文字列 | 年齢 |
|  | occupation | 文字列 | 職業 |
|  | family | 文字列 | 家族 |
|  | character | 文字列 | 性格 |
|  | home | 文字列 | 家庭環境（ハードのみ） |
|  | body | 文字列 | 体の調子（ハードのみ） |
|  | savings | 整数 | 貯金（ハードのみ） |
|  | friends | 整数 | 友人の数（ハードのみ） |
| モード(Mode) | mode | 文字列 | 難易度選択モード |
|  | easy | 文字列 | 簡易的な診断用 |
|  | hard | 文字列 | 詳細な診断用 |
| ステータス（status） | parm | 整数 | 個人データのステータスパラメータ |
|  | chi | 整数 | 知力 |
|  | zai | 整数 | 財力 |
|  | sha | 整数 | 社交性 |
|  | ken | 整数 | 健康 |
|  | un | 整数 | 運 |
|  | men | 整数 | メンタル |
| イベント(event) | event | 文字列 | イベントの出しわけ |
|  | married | boolen | 結婚しているか |
|  | kids | boolen | 子供がいるか |
|  | debt | boolen | 借金しているか |
|  | sick | 整数（switch） | 体の調子 |
|  | finished | boolen | 人生が終わったか |

## アピールポイント


## 動作条件: require

```bash
python 3.14 or higher

# python lib
Flask==3.1.3
peewee==4.5.3
```

## 使い方: usage

1. このリポジトリをクローンする
```bash
git clone https://github.com/AIT-OOP2-2026/library-management-app-08.git
cd library-management-app-08
```
2. 必要なライブラリをインストールする
```bash
pip install Flask==3.1.3 peewee==4.5.3
```
3. アプリを起動する
```bash
python app.py
```
4. ブラウザで http://localhost:8080 を開く
5. 「ユーザー」「本」「貸出一覧」からデータを登録すると、トップページにグラフが表示されます

※ 以前のバージョンを動かしたことがある場合は、起動前に `my_database.db` を削除してください。

