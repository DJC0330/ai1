# AI产品原型展示

## 快速部署指南

### 方案1：Vercel（推荐，最简单）

1. 访问 https://vercel.com/
2. 用 GitHub 账号登录（如果没有先注册）
3. 点击 "Add New..." → "Project"
4. 选择 "Import Git Repository" 或者直接拖拽上传整个文件夹
5. 点击 "Deploy"
6. 等待约1分钟，部署完成！
7. 获得一个永久链接，类似：https://your-project-name.vercel.app

### 方案2：Netlify

1. 访问 https://www.netlify.com/
2. 注册账号
3. 登录后，直接把整个文件夹拖拽到 "Add new site" 区域
4. 等待几秒钟，部署完成！
5. 获得分享链接

### 方案3：GitHub Pages

1. 访问 https://github.com/
2. 创建新仓库
3. 上传所有文件
4. 进入仓库 Settings → Pages
5. Source 选择 "main" 分支，点击 Save
6. 等待几分钟，获得链接：https://your-username.github.io/repo-name/

---

## 本地预览

```bash
python -m http.server 8000
```

然后访问：http://localhost:8000

---

## 文件说明

- `index.html` - 主页面导航
- `瞬绘AI_移动端_简约高端版.html` - 瞬绘AI移动端原型
- `AI玩咖_移动端_简约高端版.html` - AI玩咖移动端原型
- `瞬绘AI_PRD_最终完整版.html` - 瞬绘AI完整PRD文档
- `AI玩咖_PRD_最终完整版.html` - AI玩咖完整PRD文档
- `ai-wanka-demo/` - AI玩咖 React Demo
