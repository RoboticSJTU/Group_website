# 如何把项目网站发布到 ropl.ai 下

[RoboEden](https://www.ropl.ai/RoboEden/) 的网页维护在 `RoboticSJTU/RoboEden-website`，但负责发布的是主站仓库 `RoboticSJTU/Group_website`。主站用 Hugo 构建自己的页面，再把项目网页复制到 `public/RoboEden/`，最后一起部署。**新项目沿用这个流程即可，不需要改 DNS、设置 Custom domain，或为项目单独开启 GitHub Pages。**

## 1. 准备项目网页

假设新项目叫 `MyProject`，目标地址为 `https://www.ropl.ai/MyProject/`。先选一个主站尚未使用的路径，注意大小写。下面的示例假设网页在公开仓库 `RoboticSJTU/MyProject-website` 的 `main` 分支，仓库根目录有可以直接发布的 `index.html` 和配套资源。

- 样式、图片和视频使用相对路径，例如 `assets/demo.mp4`；`/assets/demo.mp4` 会指向**主站根目录**，而不是 `/MyProject/assets/`。
- 如果网页需要构建，先生成静态产物，并将其发布到专用分支或目录。下面只复制可公开的网页产物，不要把含有 `.env`、密钥等文件的开发目录作为复制源。

## 2. 在主站部署流程中加入项目

编辑 **`RoboticSJTU/Group_website`** 的 [`.github/workflows/publish.yaml`](.github/workflows/publish.yaml)。保留已有的 RoboEden 步骤，将下面两步插在 **`Upload artifact` 之前**，与其他 `- name:` 对齐：

```yaml
      - name: Checkout MyProject website
        uses: actions/checkout@v4
        with:
          repository: RoboticSJTU/MyProject-website
          ref: main
          path: myproject-site
          persist-credentials: false
      - name: Publish MyProject under /MyProject/
        run: |
          test -s myproject-site/index.html
          mkdir -p public/MyProject
          rsync -a --exclude='.git' myproject-site/ public/MyProject/
```

替换 `repository` 和 `ref` 为实际网页仓库和分支。`myproject-site` 是工作流检出代码的临时目录，须与其他项目不同；**决定线上路径的是 `public/MyProject/`**。如果构建产物在 `dist/`，检查的文件应为 `myproject-site/dist/index.html`，`rsync` 的来源应为 `myproject-site/dist/`（保留末尾的 `/`）。无需手动提交 `public/`。

## 3. 发布、验证与更新

1. 将工作流改动合并到主站 `main`。进入主站仓库的 **Actions → Deploy website to GitHub Pages**，确认本次运行的 `build` 和 `deploy` 均成功。
2. 打开 `https://ropl.ai/MyProject/`，确认跳转后显示项目首页，并实际打开一张图片或播放一个视频。如果整页 404，核对 URL 大小写与 `public/` 下的目录名；如果只有资源 404，检查失败请求是否漏了 `/MyProject/` 前缀。
3. **以后只改网页内容时**，先推送到项目网页仓库，再到**主站仓库**的 **Actions → Deploy website to GitHub Pages → Run workflow**，选择 `main` 并运行。单独推送项目仓库不会触发主站部署；不必再次修改主站工作流。
