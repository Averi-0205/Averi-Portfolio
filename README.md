# Averi · 合规与创造

安子玥-Averi 的可漫游个人作品集，基于 Island Portfolio Skill 的三维模板制作。

## 本地运行

```powershell
pnpm install
pnpm test
pnpm build
pnpm preview --port 5173
```

打开 http://127.0.0.1:5173/ 。

公开站点：https://averi-0205.github.io/Averi-Portfolio/

GitHub Pages 使用 `main` 分支的 `docs/` 目录。

当前环境没有可执行的 npm，因此依赖使用 pnpm 安装。若本机已安装 npm，也可以使用 `npm ci`、`npm test` 和 `npm run build`。

## 修改内容

- 个人与模块内容：`src/portfolio.json`
- 页面样式：`src/style.css`、`src/exhibits.css`
- Three.js 场景与交互：`src/island.js`、`src/models.js`、`src/navigation.js`
- Vibe Coding 截图：放入 `public/assets/`，再在 `src/portfolio.json` 对应条目中增加 `"image": "/assets/文件名.png"`。
- 作品链接：在对应条目中增加真实的 `"url": "https://..."`，不要使用占位链接。
- 当前工作的结束时间：修改 `work` 模块中的 `"currentEndLabel": "至今"`。可改成 `"2026/12/31"` 等具体日期，时间线和当前项目会同步更新。
- 双端平台完成后：编辑 `src/portfolio.json` 中 `"劳动者与用人单位双端平台"` 条目，删除 `placeholder` 和 `statusNote`，再补充 `features` 与真实访问链接。

## 当前待补

- 劳动者与用人单位双端系统完成后的截图、功能说明、个人贡献、制作时间与链接

## 结构

- 工作项目经历：时间线默认收起；7 个项目按“左侧名称 + 右侧挑战/行动/成果”纵向排列
- Vibe Coding 作品：01 法务管理系统、02 劳动者与用人单位双端平台占位、03 雅思冲刺系统
- 专业技能与工具：AI 构建、法律实务、数据可视化、跨团队协同 4 组能力图谱
- 执业资质与教育背景：时间线默认收起，4 项资质荣誉采用与工作项目一致的左侧标题、右侧明细
- 主题导览：森林推荐教育资质，沙洲推荐工作项目，浅海推荐 Vibe Coding；内容不筛选
