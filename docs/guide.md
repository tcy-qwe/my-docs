# 使用指南

## 实验流程

1. 使用 Markdown 在 `docs` 目录中编写文档内容
2. 将代码推送到 GitHub 的 `main` 分支
3. GitHub Actions 自动安装 MkDocs 及 Material 主题，并构建静态文件
4. 构建结果自动部署到 `gh-pages` 分支
5. 通过 GitHub Pages 访问部署后的网站

## 本地预览

```bash
python -m pip install mkdocs-material
mkdocs serve
```

然后在浏览器打开 `http://127.0.0.1:8000/` 查看效果，按 `Ctrl+C` 结束预览。

## 个人信息

- 班级：2024级计算机科学与技术 7 班
- 姓名：唐琛瑶
- 学号：202403050740