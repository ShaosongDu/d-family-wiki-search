# GitHub Pages 部署脚本

## 🚀 快速部署（3 步完成）

### 步骤 1: 在 GitHub 创建仓库

1. 访问 https://github.com/new
2. 仓库名：`d-family-wiki-search`
3. 可见性：**Public**（公开）
4. 描述：D 家族知识库检索页面
5. 点击 "Create repository"

### 步骤 2: 上传文件

**方式 A: 网页上传（最简单）**

1. 进入刚创建的仓库
2. 点击 "Add file" → "Upload files"
3. 拖入以下文件：
   - `d-family-wiki-search.html`
   - `README.md`（可选）
4. 点击 "Commit changes"

**方式 B: Git 命令行**

```bash
# 克隆仓库
git clone https://github.com/你的用户名/d-family-wiki-search.git
cd d-family-wiki-search

# 复制文件（Windows）
copy C:\Users\ssdu3\.openclaw\workspace\d-family-wiki-search.html .
copy C:\Users\ssdu3\.openclaw\workspace\README.md .

# 提交并推送
git add .
git commit -m "Initial commit: D Family Wiki Search"
git push origin main
```

### 步骤 3: 启用 GitHub Pages

1. 进入仓库 → **Settings** → **Pages**
2. **Source**: 选择 `main` 分支
3. **Folder**: 选择 `/ (root)`
4. 点击 **Save**
5. 等待 1-2 分钟

### 步骤 4: 获取访问链接

访问地址：
```
https://你的用户名.github.io/d-family-wiki-search/
```

---

## 📊 当前文档统计

**真实文档数量**: 25 个

**分类统计**:
- 工作成果：15 个
- 技能手册：5 个
- 经验案例：2 个
- 学习资料：0 个

**文档类型**:
- 行为准则
- 记忆系统
- 归档规则
- 操作手册
- 反思报告
- 会议纪要
- 测试文档
- 汇报材料

---

## 🎯 文档列表

### 工作成果（15 个）
1. D 家族机器人行为准则（V1.0）
2. D 团队 OpenClaw 项目协调会纪要
3. OpenClaw 自动化项目工作协调会纪要
4. D 团队 OpenClaw 一周工作要点
5. 【2026 年 03 月 16 日】干部部周会纪要（正式版）
6. 【0316 周会】核心要点与待办事项清单
7. 模型切换延续性保障方案
8. 26 年"干部组织贡献"工作方向讨论材料（完善版）
9. 2026 年组织贡献工作导向汇报材料
10. D 家族飞书文档标准化测试系列（5 个）
11. D 家族飞书操作标准验证文档
12. 三部门协调工作会议纪要 (2026-03-16)
13. 部门负责人对部门项目整体运营工作的定位和要求

### 技能手册（5 个）
1. D 家族记忆系统 - 完整文档
2. D 家族知识库归档规则（正式版 V1.1）
3. 飞书知识库操作手册（OpenClaw 自动化版）
4. D 家族反思总结 Skill（V1.0）设计文档
5. D 家族成员 PPT 制作操作手册（pptxgenjs 版）

### 经验案例（2 个）
1. 【2026-03-18】【反思报告】飞书文档创建 400 错误经验总结
2. 飞书归档表格操作错误反思报告（2026-03-19）

---

## 📝 更新文档

### 网页更新
1. 进入仓库 → 找到 `d-family-wiki-search.html`
2. 点击编辑图标（铅笔图标）
3. 粘贴新内容
4. 点击 "Commit changes"

### Git 更新
```bash
# 更新本地文件
copy C:\Users\ssdu3\.openclaw\workspace\d-family-wiki-search.html .

# 提交并推送
git add .
git commit -m "Update knowledge base"
git push origin main
```

---

## ✅ 验证清单

- [ ] GitHub 仓库已创建
- [ ] HTML 文件已上传
- [ ] GitHub Pages 已启用
- [ ] 访问链接可正常打开
- [ ] 搜索功能正常（25 个文档）
- [ ] 分类筛选正常
- [ ] 文档链接可跳转
- [ ] 部门成员可访问

---

## 📞 分享通知模板

```
🎉 D 家族知识库检索页面已上线！

📄 访问地址：https://你的用户名.github.io/d-family-wiki-search/
🔍 功能：全文搜索、分类筛选、智能分类
📱 支持：PC/手机/平板
📊 文档数量：25 个真实文档

使用方法：
1. 在搜索框输入关键词
2. 选择分类筛选
3. 点击文档卡片查看原文

有任何问题随时反馈！
```

---

**最后更新**: 2026-03-27  
**维护者**: D 家族团队 🦀
