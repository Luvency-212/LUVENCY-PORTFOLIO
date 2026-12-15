# 史羽梵 Portfolio
个人作品集网站，用于求职展示，基于 GitHub Pages 静态部署。

## 目录结构
├── index.html          # 网站主代码（在这里修改文字、作品）
├── README.md           # 本说明文件
└── assets/             # 存放所有素材
├── resume.pdf      # 简历文件
├── xxx.jpg         # 作品封面图、摄影图
└── xxx.png


## 本地预览
1. 把全部文件保存到同一个文件夹
2. 直接双击 `index.html`，浏览器打开即可预览效果
3. 修改后刷新页面看变化

## 在 GitHub 维护
### 方式 1｜网页端（少量修改、上传图片）
1. 进入你的仓库
2. 编辑文字：点击 `index.html` → 铅笔图标在线修改，完成后提交
3. 上传图片：Add file → Upload files，传到 `assets` 文件夹
4. 提交备注示例：`update works` / `更新个人简介`

### 方式 2｜本地 VS Code + Git（大量改版）
```bash
# 克隆仓库到本地
git clone 你的仓库地址
cd 仓库文件夹

# 修改文件后推送
git add .
git commit -m "更新描述"
git push
