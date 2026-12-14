# 最省事的上线方式

推荐：GitHub 公开仓库 + GitHub Pages。它免费、可版本管理，也最符合 `llms.txt` 的公开读取方式。

## 第 1 步：建仓库

1. 登录 GitHub。
2. 新建仓库，名称建议 `open-brain`，选择 Public。
3. 不要勾选自动生成 README，避免覆盖本目录内容。

## 第 2 步：上传公开文件

把 `open-brain/` 里的以下内容上传到仓库根目录：

- `README.md`
- `01_静态宪章.md`
- `02_每日主线与待办日志.md`
- `03_动态语料库_2026-12.md`
- `04_作品与行动素材池.md`
- `llms.txt`
- `NODE_INTRO.md`
- `PUBLISH_GUIDE.md`
- `.gitignore`

不要上传 `private/` 文件夹。`.gitignore` 已经设置为忽略它。

如果使用命令行，在 `open-brain` 目录执行：

```bash
git init
git add .
git commit -m "init: open brain node"
git branch -M main
git remote add origin https://github.com/<你的用户名>/open-brain.git
git push -u origin main
```

## 第 3 步：开启 GitHub Pages

1. 进入仓库 Settings。
2. 打开 Pages。
3. Source 选择 Deploy from a branch。
4. Branch 选择 `main`，目录选择 `/root`，保存。
5. 等 1–2 分钟，得到网址：

```text
https://<你的用户名>.github.io/open-brain/
```

验证 `llms.txt` 是否可以访问：

```text
https://<你的用户名>.github.io/open-brain/llms.txt
```

## 第 4 步：提交节点资料

报到时提供：

- 仓库地址：`https://github.com/<你的用户名>/open-brain`
- AI 入口：`https://<你的用户名>.github.io/open-brain/llms.txt`
- 50 字简介：见 `NODE_INTRO.md`

## 飞书备选方案

如果不方便用 GitHub，可以新建飞书知识库，把公开的 Markdown 文档导入，再开启公开链接。不过飞书更适合人阅读，`llms.txt` 的直接读取不如 GitHub Pages 稳定。

## 发布前检查

- 搜索并确认没有真实姓名、具体住址。
- 确认没有上传 `private/`。
- 确认没有家庭、亲密关系、健康细节和未脱敏聊天记录。
- 确认 `README.md` 和 `llms.txt` 里的链接可以打开。
