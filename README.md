# cozyschool

使用 MkDocs Material 搭建的个人网站，并通过 GitHub Actions 自动发布到 GitHub Pages。

- 线上地址：<https://cozyschoolzzzzzz.github.io/my-website/>
- 首页预览：

  ![首页](preview-home.png)

## 本地预览

```powershell
python -m mkdocs serve
```

然后打开 <http://127.0.0.1:8000/>。

## 发布方式

每次推送到 `main` 分支，GitHub Actions 会安装 `mkdocs-material`、运行 `mkdocs build`，并把 `site/` 的内容发布到 `gh-pages` 分支。
