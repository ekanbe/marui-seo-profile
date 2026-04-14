# マルイ物産Web事業部 LP制作メモ

## プロジェクト概要
- **目的**: マルイ物産Web事業部のSEO/CRO/LINEコンサル副業の営業用LP
- **作業ディレクトリ**: `C:\Users\marui\OneDrive\ドキュメント\神戸\その他\副収入\SEO副業\HP作成`
- **使用ツール**: AIDesigner MCP（https://www.aidesigner.ai/）

## AIDesigner MCPとは
Claude Code / Cursor / Codex / Windsurf からUIデザインを生成・改善できるMCPサーバー。
- 構造化されたUI生成（テキスト補完ではなくレイアウト・スタイル・プレビューを扱う）
- Tailwind CSS出力、プロ品質
- 既存スタック（フレームワーク、CSSトークン、ルート）を自動検出して馴染ませる
- ファインチューニング済モデルで汎用テンプレ感のない出力

## セットアップ済み内容
HP作成ディレクトリで以下を実行済み：

```bash
git init
npx -y @aidesigner/agent-skills init
```

### 生成されたファイル
- `.mcp.json`
- `.aidesigner/`
- `.agents/skills/aidesigner-frontend/`
- `.claude/agents/aidesigner-frontend.md`
- `.claude/commands/aidesigner.md`
- `.claude/skills/aidesigner-frontend/`
- `.gitignore`

## 残作業

### ① 親ディレクトリの不要ファイル削除（手動）
最初に誤って `神戸\その他\` 直下に作られたファイルを削除：
- `.aidesigner\`
- `.agents\`
- `.mcp.json`
- `.claude\agents\aidesigner-frontend.md`
- `.claude\commands\aidesigner.md`
- `.claude\skills\aidesigner-frontend\`
- `.gitignore` のAIDesigner関連の追記行

### ② Claude Codeを HP作成 ディレクトリで開き直す
作業ディレクトリを `HP作成` にして Claude Code を再起動。

### ③ MCP接続とOAuth認証
1. `/mcp` コマンド実行
2. `aidesigner` を選択
3. ブラウザで自動サインイン（OAuth）

### ④ LP生成プロンプト投入
下記プロンプトを投げる。

## LP生成プロンプト（コピペ用）

```
AIDesigner MCPを使って、マルイ物産Web事業部のLPを作って。

【サービス】
- SEOコンサル（分析・改善・記事制作）
- CROコンサル（LP改善・CV最適化）
- LINE公式アカウント運用支援

【ターゲット】
中小企業のWeb担当者・経営者

【トーン】
Swiss style（ミニマル・余白広め・タイポ重視）、ライトモード、上品で信頼感のある雰囲気

【セクション構成案】
1. ヒーロー（キャッチコピー＋CTA）
2. こんな課題ありませんか？
3. 3つのサービス
4. 実績（自社メディア3サイト運用：月間表示3,000+のノウハウ）
5. なぜ選ばれるのか（現役SEO分析官＋商社知見）
6. 料金プラン
7. お問い合わせフォーム

実績は「自社メディア3サイト運営中」と匿名化して書いてOK。
```

## 補足情報
- **運営者**: 丸井（現職: SEO分析官、2026年4月〜株式会社マルイ物産）
- **共同**: 明石君とマルイ物産Web事業部として副業立ち上げ
- **既存ポートフォリオ**: https://marui-seo-portfolio.surge.sh
- **登録済みプラットフォーム**: カイコク、SOKKIN
- **自社運営メディア**:
  - えんノビ（ennobi.com）— 発達グレーゾーン×園生活、30記事
  - ヒューマノイドプレス — ヒューマノイドロボット、32記事、月間表示2,400
  - ハラルラボ — ハラル認証、26記事

---
作成日: 2026-04-12
