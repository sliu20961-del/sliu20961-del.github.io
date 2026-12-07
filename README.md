# Shuxian Liu 个人网站

一个纯静态网站：没有框架、没有构建步骤，GitHub Pages 直接托管。

## 文件

| 文件 | 作用 |
|---|---|
| `index.html` | 整个网站。所有内容都在这里，每一节前面有 `<!-- ===== -->` 注释标出 |
| `cv.pdf` | 网站上 “CV” 链接打开的文件。换新版时上传同名文件覆盖即可 |
| `profile.jpg` | About 栏里的头像 |
| `favicon.svg` | 浏览器标签页上的小图标 |
| `photos/` | 你的摄影作品放在这里 |
| `.nojekyll` | 告诉 GitHub 不要用 Jekyll 处理，原样发布（可有可无） |

## 第一次上线（约 10 分钟）

1. 登录 GitHub（没有账号就先注册）。你的用户名会出现在网址里：`https://用户名.github.io`。
2. 右上角 **+** → **New repository**。仓库名必须**一字不差**地写成 `用户名.github.io`，选 **Public**，点 **Create repository**。
3. 网页上传一次最多 100 个文件，所以分两次传：
   - **第一次**：解压 `Shuxian-Liu-website-part1.zip`，打开解压出来的文件夹，全选（Mac 上 Cmd+A），拖进新仓库页面（点 **uploading an existing file**），等进度条走完，点 **Commit changes**。
   - **第二次**：在仓库里点进 `photos` 文件夹，右上角 **Add file → Upload files**，把 `Shuxian-Liu-website-part2-thumbs.zip` 解压出来的 `thumbs` 文件夹整个拖进去，点 **Commit changes**。传完后仓库里应该有 `photos/thumbs/`。
   - Mac 的访达默认隐藏 `.nojekyll`，传不上去也没关系。
   - 以后加照片时，一次传几张就行，不会碰到这个上限。
4. 仓库里进入 **Settings → Pages**。在 **Build and deployment** 下面，Source 选 **Deploy from a branch**，Branch 选 `main`、文件夹选 `/ (root)`，点 **Save**。
5. 等一两分钟，打开 `https://用户名.github.io`。

## 绑定自己的域名（推荐）

域名会一直跟着你，不会因为你从 UT 换到 postdoc 机构、再换到教职而失效。

1. 在任何一家域名注册商买一个域名，例如 `shuxianliu.com`。
2. GitHub 仓库 **Settings → Pages → Custom domain**，填上这个域名并保存。
3. 去域名注册商的 DNS 设置里添加：
   - 4 条 **A** 记录，主机名填 `@`，值分别是 `185.199.108.153`、`185.199.109.153`、`185.199.110.153`、`185.199.111.153`
   - 1 条 **CNAME** 记录，主机名填 `www`，值填 `用户名.github.io`
4. DNS 生效后（通常几分钟到几小时），回到 Pages 设置，勾选 **Enforce HTTPS**。

## 日常更新

在 GitHub 网页上打开 `index.html`，点铅笔图标就能直接改，改完点 **Commit changes**，一两分钟后网站就会更新。

- **加一篇论文**：在 `PUBLICATIONS` 那一节，复制一整段 `<li> … </li>`，粘贴到最上面，再改内容。
- **在审稿件发表了**：把它从 “Under review” 列表移到 “Journal articles”，加上 DOI 链接。
- **摄影作品**：照片在 `photos` 文件夹，`photos/thumbs` 里是同名的小图（网格里先加载小图，点开看大图）。摄影栏的封面是 `photos/cover.jpg`，换封面就上传同名文件覆盖。分组和说明都写在 `index.html` 最后的 `SERIES` 和 `PHOTOS` 两个列表里：
  - 改分组名：改 `SERIES` 里的 `name`，比如把 `"Nature"` 改成你想要的名字。
  - 给照片加说明：在 `PHOTOS` 里找到那一行，把 `caption: ""` 填上，例如 `caption: "Namtso, 2025"`。
  - 换分组：改那一行的 `series`。
  - 小分组：一个分组可以再分小类，比如 Events 下面的 Weddings。在 `SERIES` 里那一组的 `subs` 里加一行（例如 `{ id: "concerts", name: "Concerts" }`），再在照片那一行写上 `sub: "concerts"`。选中这个分组时，小类会作为第二排按钮出现。
  - 加新照片：照片导出成 JPG（长边约 2000 像素，每张最好不超过 600 KB），上传到 `photos` 文件夹（上传时在路径里先输入 `photos/`，或者直接拖整个文件夹），再在 `PHOTOS` 里照着已有的格式加一行。`ratio` 是宽/高，比如竖图 `"2/3"`、横图 `"3/2"`。小图可以不做，没有小图时网页会直接用大图。
  - 顺序就是网页上的显示顺序。点开照片后可以用左右方向键翻看。
- **换头像**：上传新照片并命名为 `profile.jpg`，覆盖旧文件即可（竖构图 4:5 最合适）。
- **加 Google Scholar**：打开 Google Scholar，点左上角菜单里的 **My profile**，复制浏览器地址栏里那个包含 `citations?user=` 的网址。在 `index.html` 开头 `links` 那里，把它粘贴到 `YOUR_ID` 所在的位置，再删掉那一行前后的注释符号。ORCID、Bluesky 同理。
- **换 CV**：上传新的 `cv.pdf`，覆盖旧文件。
- 每次更新后，记得改页面最底下的 “Last updated” 日期。

## 让 Google 更快收录（可选）

在 Google Search Console 添加你的网址并提交，之后在 Google Scholar、ORCID 和 UT 的个人页上都链回这个网址。
