# 圣诞留言墙 🎄

一个"留言先封存、圣诞节当天统一点亮"的留言墙。纯静态页面，托管在 GitHub Pages，留言存在 Supabase。

- 线上地址：`https://piaony.github.io/xmas-wall/`
- 解锁时间：**2026-12-25 00:00（北京时间）**
- 上锁位置在**服务器端**（Supabase 行级安全策略），改手机时间看不到内容

## 上线三步

**1. 建表（只需一次）**

打开 <https://supabase.com/dashboard/project/kwkewmhmxyjmzdjyutwa/sql/new>，把 `supabase/xmas_messages.sql` 整段贴进去，点 Run。
跑完会得到一张 `public.xmas_messages` 表：任何人能写，但只有到 12 月 25 日 00:00 才能读。

**2. 开 Pages**

仓库 → Settings → Pages → Source 选 `Deploy from a branch` → 分支 `main`、目录 `/ (root)` → Save。
等 1～2 分钟，访问 `https://piaony.github.io/xmas-wall/`。

**3. 自测**

- 手机上打开页面，随便留一条；
- 打开 `https://piaony.github.io/xmas-wall/?demo=1` 可以看到"解锁后"的样子（示例数据，不会写库）。

## 常用调整

| 想改的东西 | 改哪里 |
|---|---|
| 解锁时间 | `index.html` 里的 `UNLOCK_MS` |
| 字数上限 | `MAX_LEN`（同时要改 SQL 里的 `120`，两处要一致） |
| 标题 / 文案 | `index.html` 顶部的 `<h1>`、`.hero-sub` |
| 底部署名 | `<footer>` |

## 数据

- 写：`POST /rest/v1/xmas_messages`（anon key，只能插入）
- 读：`GET /rest/v1/xmas_messages`（未到时间会被 RLS 拦成空数组）
- 计数：`POST /rpc/xmas_count`（只返回条数）

圣诞节后想留个档，可以在 SQL Editor 里跑：

```sql
select nickname, body, created_at
from public.xmas_messages
order by created_at;
```

## 说明

- 页面里的 `sb_publishable_...` 是 Supabase 的**公开密钥**，本来就设计成可放在前端；真正的权限由 RLS 决定。
- 目前没有删除/审核功能。如果被刷屏，可以在 SQL Editor 里 `delete from public.xmas_messages where id = ...`。
