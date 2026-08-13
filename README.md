# Fuelog 公開サイト（プライバシーポリシー / 利用規約）

Google Play に登録する**プライバシーポリシー URL** と、**利用規約**の公開用。
アプリ本体のソース（private リポジトリ）とは切り離して公開する。

## 構成

```
/                 index.html          … 目次（各文書へのリンク）
/privacy/         privacy/index.html  … プライバシーポリシー（Play 必須）
/terms/           terms/index.html    … 利用規約
                  style.css           … 共通スタイル（ダークモード対応）
```

公開後の URL は次のようになる（例: `fuelog.app` を取得した場合）。

| ページ | URL |
|---|---|
| トップ | `https://fuelog.app/` |
| プライバシーポリシー | `https://fuelog.app/privacy/` |
| 利用規約 | `https://fuelog.app/terms/` |

---

## 🔴 公開前に必ず置換するプレースホルダ

| プレースホルダ | 入れる値 | 出現箇所 |
|---|---|---|
| `REPLACE_WITH_CONTACT_EMAIL` | 連絡先メールアドレス | `index.html` / `privacy/index.html` / `terms/index.html` |
| `REPLACE_WITH_PROVIDER_NAME` | 提供者の名義（個人名 または 屋号） | `terms/index.html` 第1条 |
| `REPLACE_WITH_COURT` | 管轄裁判所（例: 東京地方裁判所） | `terms/index.html` 第10条 |

```bash
cd publish/site
grep -rn "REPLACE_WITH_" .          # 残りを確認
sed -i 's/REPLACE_WITH_CONTACT_EMAIL/support@example.com/g' index.html privacy/index.html terms/index.html
sed -i 's/REPLACE_WITH_PROVIDER_NAME/○○/g' terms/index.html
sed -i 's/REPLACE_WITH_COURT/○○地方裁判所/g' terms/index.html
```

> ⚠️ **利用規約の本文は雛形です。法的助言ではありません。**
> 特に第7条（免責）と第10条（管轄）は、消費者契約法との関係で有効性が争われうる論点を含みます。
> 公開前に内容をご自身で確認し、必要なら専門家に相談してください。

---

## 公開手順（Cloudflare Pages）

ドメイン・DNS・ホスティング・メール受信をすべて Cloudflare に寄せる前提。
**ドメインの取得手順は末尾の「付録」を参照。**

### 1. GitHub に public リポジトリを作る

本文の履歴を Git に残したいので、リポジトリを正とし Cloudflare Pages から参照する。
（ポリシーや規約は「いつ何を変えたか」が後から問われうる文書のため。）

```bash
cd publish/site
git init && git add . && git commit -m "Add privacy policy and terms"
git branch -M main
git remote add origin git@github.com:<ユーザー名>/fuelog-site.git
git push -u origin main
```

> このリポジトリには**ポリシーと規約しか入れない**。アプリ本体は private のままにする。

### 2. Cloudflare Pages に接続

1. Cloudflare ダッシュボード > **Workers & Pages** > **Create** > **Pages** > **Connect to Git**
2. 手順1のリポジトリを選択
3. ビルド設定:
   - フレームワーク プリセット: **None**
   - ビルドコマンド: **（空欄）**
   - ビルド出力ディレクトリ: **`/`**
   （静的 HTML なのでビルドは不要）
4. **Save and Deploy** → `<プロジェクト名>.pages.dev` で公開される

以後、`main` に push するたび自動で再デプロイされる。

### 3. 独自ドメインを割り当てる

1. Pages プロジェクト > **Custom domains** > **Set up a domain**
2. `fuelog.app`（apex）を指定 → 同じ Cloudflare アカウントのドメインなら **DNS は自動設定**される
3. 証明書が発行されるまで数分待つ

### 4. 確認

- [ ] `https://<ドメイン>/privacy/` が開き、**日本語が化けていない**
- [ ] スマホ幅で表が横スクロールし、本文がはみ出さない
- [ ] ダークモードの端末で読める
- [ ] `/terms/` と `/` からの相互リンクが切れていない
- [ ] `grep -rn "REPLACE_WITH_" .` が**空**

---

## 確定した URL とメールアドレスの反映先

ドメインとメールアドレスが決まったら、**以下すべてに反映する**。漏れると審査で止まる。

| 反映先 | 入れる値 | 備考 |
|---|---|---|
| Play Console > アプリのコンテンツ > プライバシーポリシー | `https://<ドメイン>/privacy/` | **必須** |
| Play Console > ストアの掲載情報 > 連絡先 | メールアドレス | 公開される |
| Google Cloud > OAuth 同意画面 > アプリのホームページ | `https://<ドメイン>/` | 審査で見られる |
| Google Cloud > OAuth 同意画面 > プライバシーポリシー | `https://<ドメイン>/privacy/` | 審査で見られる |
| Google Cloud > OAuth 同意画面 > 利用規約 | `https://<ドメイン>/terms/` | 任意だが入れておくと通りやすい |
| Google Cloud > OAuth 同意画面 > 承認済みドメイン | `<ドメイン>` | **所有権の確認が必要** |
| Google Cloud > OAuth 同意画面 > ユーザーサポートメール | メールアドレス | **プルダウン選択**。GCP プロジェクトのメンバーである必要あり |
| `app/frontend/PRIVACY_POLICY.md` | メールアドレス | 本文の正 |
| `app/frontend/src/lib/privacyPolicyText.ts` | メールアドレス | 🔴 **アプリ内表示。変更には AAB の作り直しが必要** |
| `app/frontend/PLAY_STORE_LISTING.md` | 両方 | 転記用原稿の該当欄 |

> **利用規約はアプリ内からリンクしていない**（現状はプライバシーポリシーのみ画面がある）。
> Play の必須要件ではないので v1.0.0 はこのままでよいが、設定画面にリンクを足すこともできる。必要なら指示してください。

## 本文を変更したときは

プライバシーポリシーの本文は**3箇所**にある。**必ず3つとも同時に直す**こと（最終更新日も揃える）。

| 場所 | 役割 |
|---|---|
| `app/frontend/PRIVACY_POLICY.md` | 本文の正（Markdown） |
| `app/frontend/src/lib/privacyPolicyText.ts` | アプリ内表示。**再ビルドが必要** |
| このリポジトリの `privacy/index.html` | 公開ページ |

利用規約は公開ページのみ（アプリ内に複製がない）ので、ここだけ直せばよい。

---

# 付録: Cloudflare でのドメイン取得手順

## 事前に

- **空きの確認**: <https://domains.cloudflare.com/> の検索窓で候補を入力
- **商標の確認**: [J-PlatPat](https://www.j-platpat.inpit.go.jp/) で `Fuelog` を検索。
  公開後に指摘されるとアプリ名ごと変更になるため、取得前に一度見ておく
- 🔴 **`.jp` は Cloudflare Registrar では取得できない**。`.app` と `.com` は取得可能。
  `.jp` にする場合のみ、お名前.com 等の別レジストラを使う（その場合もネームサーバーを
  Cloudflare に向ければ、DNS・Pages・メール転送は同じように使える）

## 取得の流れ

1. **Cloudflare アカウントを作成**（無料）— <https://dash.cloudflare.com/sign-up>
2. ダッシュボード > **Domain Registration** > **Register Domain**
3. 希望のドメイン（例 `fuelog.app`）を検索 → 空いていればカートへ
4. 登録者情報（氏名・住所・電話・メール）を入力
   - **WHOIS 代理公開（Registrar Contact Privacy）は無料で自動適用**される。
     個人情報が WHOIS に出ることを心配しなくてよい
5. 支払い方法（クレジットカード）を登録して購入
   - 期間は 1 年から。**自動更新は既定でオン**のままにしておくこと
     （🔴 失効するとポリシー URL が死に、Play の掲載情報が無効になる）
6. 購入後、そのドメインは自動的に Cloudflare の DNS 管理下に入る

> `.app` は **HTTPS が必須**の TLD（HSTS プリロード済み）。Cloudflare Pages は自動で
> 証明書を発行するので、こちらで用意するものはない。

## 取得後にやること

### A. メール受信の設定（無料）

1. ダッシュボードで対象ドメインを選択 > **Email** > **Email Routing**
2. **Get started** → 必要な DNS レコード（MX / TXT）が自動で追加される
3. **Custom addresses** で `support@<ドメイン>` を作成し、転送先に個人 Gmail を指定
4. 転送先 Gmail に確認メールが届くので、リンクを踏んで承認
5. 自分宛にテスト送信して、Gmail に届くことを確認

> Email Routing は**受信専用**。`support@` 名義で返信したい場合は、Gmail の
> 「設定 > アカウント > 他のメールアドレスを追加」で SMTP を設定する必要がある。
> 最初は個人 Gmail から返信する運用でも実用上は困らない。

### B. Pages の公開（上記「公開手順」§2〜§3）

### C. ドメイン所有権の確認（OAuth 審査で必要）

Google Search Console でドメインを追加し、Cloudflare の DNS に TXT レコードを追加して確認する。
Cloudflare 管理下なら、Search Console の「ドメイン」プロパティを選ぶと DNS 認証がそのまま使える。

## 費用まとめ

| 項目 | 費用 |
|---|---|
| ドメイン（`.app`・原価提供） | 年 **2,000〜3,000円**目安 |
| DNS | 無料 |
| Cloudflare Pages（ホスティング） | 無料 |
| Email Routing（受信転送） | 無料 |
| **合計** | **年 2,000〜3,000円程度** |

> 正確な金額は購入画面で確認すること。TLD ごとに卸値が異なり、改定もある。
