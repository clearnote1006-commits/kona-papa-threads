# kona-papa-threads

Threadsアカウント（こなパパ。）の運営情報を管理するリポジトリです。
投稿内容、反応、フォロワー数、運営方針、改善履歴を記録します。

## 運営概要

| 項目 | 内容 |
|---|---|
| アカウント名 | こなパパ。｜初めての育児の本音（@konapapa1006） |
| ジャンル | パパ目線の育児・夜勤ありの介護職の日常（プロフィールのトピック: 育児／猫のいる暮らし／介護士の日常） |
| 運営開始 | 2026-08-30（初投稿の日） |
| フォロワー数 | 4人（2026-11-25時点） |
| 投稿数 | 5件以上（正確な件数は未確認） |
| プロフィールのリンク | kona-fun-life.com |
| 連携先 | 楽天ROOM「育児グッズ選び｜こなパパ。」、ブログ「こなパパ。」（WordPress）、Instagram |
| 目標 | 未確認 |
| Threads URL | https://www.threads.com/@konapapa1006 |

## フォルダ構成

```
.
├── README.md              … このファイル。運営概要と使い方
├── CLAUDE.md              … AIセッション向けの引き継ぎガイド
├── .claude/skills/
│   ├── threads-post-ideas/ … 投稿案づくりの手順（/threads-post-ideas）
│   └── threads-post-image/ … 投稿画像づくりの手順（/threads-post-image）
├── policy/
│   └── operation-policy.md … 運営方針
├── posts/
│   ├── README.md          … 投稿一覧の列の説明
│   ├── drafts/            … 投稿案（スキルで作ったもの）
│   ├── image-style.md     … 投稿画像の見た目のルール
│   └── posts.csv          … 投稿の管理表
└── progress/
    ├── README.md          … 進捗記録の書き方
    ├── status.md          … 最新の状況（毎回ここを更新）
    ├── metrics.csv        … フォロワー数などの推移
    ├── log.md             … 実績・改善履歴（日付順）
    └── todo.md            … 今後やること
```

## 更新の流れ

1. 投稿したら `posts/posts.csv` に1行追加する
2. フォロワー数などを確認したら `progress/metrics.csv` に1行追加する
3. やったこと・気づいたことは `progress/log.md` に追記する
4. 最後に `progress/status.md` の最新状況を書き換える

投稿案は、Claude Code で `/threads-post-ideas` と入力し、ネタ（実際にあった出来事）を伝えると作れます。
投稿に付ける画像は `/threads-post-image` で、キャンバスに案を作れます。

## 記録のルール

- 分からない情報は推測で埋めず「未確認」と書く
- 個人情報（本名、住所、家族の個人を特定できる情報など）は保存しない
- 認証情報（パスワード、APIキー、ログイン情報など）は保存しない
- 楽天ROOMの記録は `kona-papa-room` リポジトリで管理する
