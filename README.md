# 地图图库

Vue 3 + Vite 的纯前端地图分类图库，可部署到腾讯云 EdgeOne Pages。

## 本地运行

PowerShell 请使用：

```powershell
npm.cmd install
npm.cmd run dev
```

构建生产文件：

```powershell
npm.cmd run build
```

输出目录是 `dist`。

## 维护地图内容

本项目没有后端、数据库或后台管理系统。分类、地图名称和图片路径都写在 `src/data/maps.ts`；页面会自动按分类生成按钮、地图数量和卡片列表。

目前已接入 7 个分类、15 张地图。所有图片位于 `public/maps/`，不要直接编辑 `dist/`，因为它是每次构建自动生成的目录。

### 数据结构

`src/data/maps.ts` 有两组数据：

```ts
export const categories = [
  { id: 'dot-red', name: '点红' },
]

export const maps = [
  map('dot-red', '点红', 1),
]
```

- `categories`：控制分类按钮的名称和排列顺序；`id` 必须使用唯一的英文小写短横线名称。
- `maps`：控制每张地图属于哪个分类、显示名称和图片目录。

### 新增一张地图到已有分类

以“点红 4”为例：

1. 创建图片目录：

   ```text
   public/maps/dot-red-4/
   ├─ cover.png
   ├─ B1.png
   ├─ B2.png
   └─ B3.png
   ```

2. 在 `maps` 数组末尾添加：

   ```ts
   map('dot-red', '点红', 4),
   ```

### 新增一个分类

以“入口直角”为例：

1. 在 `categories` 中添加：

   ```ts
   { id: 'right-angle', name: '入口直角' },
   ```

2. 按地图编号放入图片：

   ```text
   public/maps/right-angle-1/
   ├─ cover.png
   ├─ B1.png
   ├─ B2.png
   └─ B3.png
   ```

3. 在 `maps` 中添加：

   ```ts
   map('right-angle', '入口直角', 1),
   ```

### 只有一张地图的分类

如果该分类只有一张图，不需要编号，目录可以直接使用分类 ID：

```text
public/maps/right-angle/
├─ cover.png
├─ B1.png
├─ B2.png
└─ B3.png
```

数据使用：

```ts
singleMap('right-angle', '入口直角'),
```

### 图片规则与特殊情况

- 标准命名为 `cover.png`、`B1.png`、`B2.png`、`B3.png`。
- 图层图片也可为 JPG；例如当前“弧红 3”使用：`map('arc-red', '弧红', 3, 'jpg')`。
- 当前快捷写法默认每张地图都有 B1、B2、B3。若某张地图缺楼层，请不要随意补空图片；改数据前请先确认或联系开发者调整为自定义图层配置。
- 地图卡片打开后会预加载该地图的三个楼层图，保证切换楼层即时响应。

### 更新网站

修改图片或 `src/data/maps.ts` 后，先在本地检查：

```powershell
npm.cmd run build
```

确认无误后提交并推送：

```powershell
git add .
git commit -m "更新地图图库"
git push
```

Netlify 会根据 `main` 分支自动构建和部署。

## 部署

当前仓库已连接 Netlify：

- 构建命令：`npm run build`
- 发布目录：`dist`
- Node.js：20

仓库远程地址：`https://github.com/chen-le-802/my-idv-jysj.git`。
