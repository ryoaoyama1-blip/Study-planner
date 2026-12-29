# 別端末同期のセットアップ（Supabase・無料）

スマホとPCで同じ課題データを同期するための、初回だけの手順です。

1. https://supabase.com でアカウントを作り、新しいプロジェクトを作成（無料プランでOK）
2. プロジェクトの **SQL Editor** で下のSQLを実行
3. **Authentication → URL Configuration** の Redirect URLs に次を追加
   - `https://ryoaoyama1-blip.github.io/Study-planner/`
4. **Project Settings → API** から Project URL と anon public キーをコピー
5. サイトの設定タブ「別端末と同期」にURLとanonキーを貼り、メールアドレスでログインリンクを送る
6. 届いたメールのリンクを開くとログイン完了。以後は変更のたびに自動でクラウドへ保存され、別端末で開くと取得されます

```sql
create table public.user_data (
  user_id uuid primary key references auth.users(id) on delete cascade,
  data jsonb not null default '{}'::jsonb,
  updated_at timestamptz not null default now()
);
alter table public.user_data enable row level security;
create policy "own data select" on public.user_data for select using (auth.uid() = user_id);
create policy "own data insert" on public.user_data for insert with check (auth.uid() = user_id);
create policy "own data update" on public.user_data for update using (auth.uid() = user_id);
```

anonキーは公開されても、RLS（行レベルセキュリティ）により自分のデータしか読み書きできません。
