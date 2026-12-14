# my-docs

《开源软件开发》实验七：GitHub Actions 自动部署静态文档。

本项目使用 MkDocs + Material 主题，把 `docs` 目录中的 Markdown 文档构建为静态网站，
并通过 GitHub Actions 工作流自动构建、自动发布到 `gh-pages` 分支，由 GitHub Pages 对外提供访问。

## 项目结构

```
my-docs/
├── docs/
│   ├── index.md          # 首页
│   ├── about.md          # 关于
│   ├── guide.md          # 使用指南
│   └── api.md            # API 参考
├── .github/
│   └── workflows/
│       └── deploy.yml    # 自动构建与部署工作流
├── mkdocs.yml            # 站点配置
└── README.md
```

## 在线访问

网站地址：https://tcy-qwe.github.io/my-docs/

## 本地预览

```bash
python -m pip install mkdocs-material
mkdocs serve
```

## 自动部署说明

向 `main` 分支推送 `docs/**`、`mkdocs.yml` 或 `.github/workflows/deploy.yml` 的改动后，
工作流会自动检出代码、安装 MkDocs 及 Material 主题、执行 `mkdocs build` 生成 `site` 目录，
再将 `site` 内容发布到 `gh-pages` 分支，由 GitHub Pages 对外提供访问。