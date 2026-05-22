# 共享一周计划表

这是一个可以发到微信里的共享网页。朋友们打开同一个链接后，可以新增自己的名字，查看并编辑所有人的周一到周五 7:00-22:00 计划表。

## 让它变成真正链接

1. 打开 Supabase，使用 GitHub 登录并创建项目。
2. 在 Supabase 的 SQL Editor 里运行下面的建表 SQL。
3. 把项目 URL 和 publishable key 填到 `supabase-config.js`。
4. 把 `index.html` 和 `supabase-config.js` 上传到 GitHub Pages。

## Supabase 建表 SQL

```sql
create table public.weekly_plans (
  id uuid primary key default gen_random_uuid(),
  name text not null default '',
  week text not null default '',
  goal text not null default '',
  slots jsonb not null default '{}'::jsonb,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

alter table public.weekly_plans enable row level security;

create policy "Anyone can read weekly plans"
on public.weekly_plans
for select
to anon
using (true);

create policy "Anyone can add weekly plans"
on public.weekly_plans
for insert
to anon
with check (true);

create policy "Anyone can edit weekly plans"
on public.weekly_plans
for update
to anon
using (true)
with check (true);
```

## 注意

这个版本是公开编辑链接，任何拿到链接的人都可以查看和修改数据。适合同学、朋友小范围使用，不适合填写隐私信息。
