# ルート設計

## 凡例（アクセス権限）
- public : 未ログインでもアクセス可
- general : general user 以上（要ログイン）
- admin : admin user のみ

---

## パブリック画面

| パス | 画面名 | 権限 | 主な機能 |
|---|---|---|---|
| `/` | ホーム | public | 記事一覧・使用技術・ポートフォリオ一覧の確認 |
| `/articles/:id` | 記事詳細 | public | 公開記事の閲覧 |
| `/admin/login` | ログイン | public | admin / general ログイン |

---

## Admin 画面

| パス | 画面名 | 権限 | 主な機能 |
|---|---|---|---|
| `/admin` | Admin ダッシュボード | general | 管理画面トップ |
| `/admin/articles` | 記事一覧 | general | 記事の検索・絞り込み・一覧表示(generalのみ：未公開記事のタイトルを未公開記事と表示) |
| `/admin/articles/new` | 記事作成 | admin | ブロック形式で記事を作成 |
| `/admin/articles/:id` | 記事詳細 | general | 記事の閲覧(adminのみ：未公開記事のプレビュー) |
| `/admin/articles/:id/edit` | 記事編集 | admin | 記事の編集・公開状態の変更・削除 |
| `/admin/images` | 画像管理 | general | 画像一覧・検索・並び替え(adminのみ：画像の追加・削除) |
| `/admin/technologies` | 使用技術管理 | general | 使用技術一覧(adminのみ：使用技術の登録・削除) |
| `/admin/apps` | アプリ管理 | admin | アプリ一覧(adminのみ：アプリの登録・編集・削除) |
