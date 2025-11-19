# DRH的设计作品集

一个基于 GitHub Pages 的极简设计作品集网站，专注于展示视觉设计作品。

## 项目特点

- 🎨 极简设计，突出作品展示
- 📱 响应式布局，完美适配移动端和桌面端
- ⚡ 无需构建工具，直接部署到 GitHub Pages
- 🖼️ 支持缩略图和原图分离加载
- 🔍 分类筛选功能
- 💡 灯箱模式查看大图

## 技术栈

- **前端框架**: React (通过 CDN 引入)
- **样式库**: Tailwind CSS (通过 CDN 引入)
- **部署平台**: GitHub Pages

## 项目结构

```
drh233.github.io/
├── index.html          # 主页文件
├── README.md           # 项目说明
├── .gitignore          # Git 忽略文件
└── assets/             # 资源文件夹
    ├── css/            # 自定义 CSS (可选)
    ├── images/         # 图片资源
    │   ├── thumbnails/ # 缩略图 (用于列表展示)
    │   └── original/   # 高清原图 (用于点击查看)
    └── icons/          # 网站图标 (favicon)
```

## 如何使用

1. 克隆或下载此仓库
2. 在 `assets/images/thumbnails/` 中放入缩略图
3. 在 `assets/images/original/` 中放入高清原图
4. 修改 `index.html` 中的 `CONFIG` 对象，更新个人信息
5. 修改 `index.html` 中的 `portfolioItems` 数组，更新作品信息
6. 提交并推送到 GitHub
7. 在仓库设置中启用 GitHub Pages

## 图片命名规范

建议使用以下命名规范：
- 缩略图: `work1-thumb.jpg`, `work2-thumb.jpg`, ...
- 原图: `work1.jpg`, `work2.jpg`, ...

## 优化建议

- 上传前使用 TinyPNG 等工具压缩图片
- 原图建议宽度不超过 2000px
- 缩略图建议宽度为 800px

## 如何添加更多照片

### 1. 准备图片文件

首先，将您的图片文件放入正确的目录：

- 缩略图（用于列表展示）：放入 `assets/images/thumbnails/` 目录
  - 建议尺寸：宽度800px，高度按比例调整
  - 建议格式：JPG（压缩后）
  - 命名规范：`work7-thumb.jpg`, `work8-thumb.jpg`, ...

- 高清原图（用于点击查看）：放入 `assets/images/original/` 目录
  - 建议尺寸：宽度不超过2000px，高度按比例调整
  - 建议格式：JPG（压缩后）
  - 命名规范：`work7.jpg`, `work8.jpg`, ...

### 2. 在代码中添加作品信息

在 `index.html` 文件中找到 `portfolioItems` 数组，按照以下格式添加新的作品：

```javascript
{
    id: 7,  // 确保ID是唯一的
    title: "新作品标题",
    category: "分类名称",  // 可以是现有分类或新分类
    thumbnail: "./assets/images/thumbnails/work7-thumb.jpg",  // 缩略图路径
    original: "./assets/images/original/work7.jpg",  // 原图路径
    description: "作品描述文字"
}
```

### 3. 示例：添加多个新作品

```javascript
// 在现有作品后添加以下内容
{
    id: 7,
    title: "音乐节海报设计",
    category: "平面海报",
    thumbnail: "./assets/images/thumbnails/work7-thumb.jpg",
    original: "./assets/images/original/work7.jpg",
    description: "为夏季音乐节设计的系列海报，融合了波普艺术元素。"
},
{
    id: 8,
    title: "智能家居App界面",
    category: "UI/UX",
    thumbnail: "./assets/images/thumbnails/work8-thumb.jpg",
    original: "./assets/images/original/work8.jpg",
    description: "简洁直观的智能家居控制界面，支持一键场景切换。"
},
{
    id: 9,
    title: "环保品牌VI设计",
    category: "品牌设计",
    thumbnail: "./assets/images/thumbnails/work9-thumb.jpg",
    original: "./assets/images/original/work9.jpg",
    description: "以可持续发展为理念的品牌视觉识别系统设计。"
}
```

### 4. 分页设置

您可以通过修改 `PAGINATION_CONFIG` 对象来调整分页设置：

```javascript
const PAGINATION_CONFIG = {
    itemsPerPage: 9, // 每页显示的作品数量（可调整为6、12、15等）
    showPagination: true, // 是否显示分页导航
    maxVisiblePages: 5 // 分页导航中最多显示的页码数量
};
```

### 5. 注意事项

1. **ID唯一性**：确保每个作品的ID是唯一的，否则可能导致显示问题
2. **路径正确性**：检查图片路径是否正确，大小写敏感
3. **图片优化**：上传前使用TinyPNG等工具压缩图片，提高加载速度
4. **分类管理**：新增的分类会自动出现在分类导航中
5. **分页效果**：当作品数量超过每页显示数量时，会自动显示分页导航

### 6. 批量添加技巧

如果您有大量作品需要添加，可以考虑：

1. 使用Excel或Google Sheets创建作品信息表格
2. 导出为JSON格式
3. 使用脚本或查找替换功能批量生成作品对象
4. 复制粘贴到代码中

这样可以大大提高添加大量作品的效率。

## 不规则布局（瀑布流）使用指南

### 1. 布局概述

本项目支持不规则瀑布流布局，允许每个作品卡片有不同的尺寸和形状，非常适合展示不同尺寸的设计作品。

### 2. 布局配置

您可以通过修改 `MASONRY_CONFIG` 对象来调整瀑布流布局：

```javascript
const MASONRY_CONFIG = {
    desktopColumns: 3, // 桌面端列数
    tabletColumns: 2,  // 平板端列数
    mobileColumns: 1,  // 移动端列数
    gap: 16,           // 项目间距（像素）
    enableResponsive: true // 是否启用响应式布局
};
```

### 3. 作品布局设置

每个作品可以设置以下布局参数：

```javascript
{
    id: 1,
    title: "作品标题",
    category: "分类名称",
    thumbnail: "./assets/images/thumbnails/work1-thumb.jpg",
    original: "./assets/images/original/work1.jpg",
    description: "作品描述",
    layout: {
        aspectRatio: "4/3", // 宽高比
        span: 1 // 在网格中占的列数（1或2）
    }
}
```

### 4. 宽高比选项

`aspectRatio` 参数支持以下常用比例：

- `"1/1"` - 正方形
- `"4/3"` - 标准照片比例
- `"3/2"` - 35mm胶片比例
- `"16/9"` - 宽屏比例
- `"3/4"` - 竖版标准比例
- `"2/3"` - 竖版35mm胶片比例
- `"9/16"` - 竖版宽屏比例

### 5. 跨列设置

`span` 参数控制作品在网格中占据的列数：

- `span: 1` - 占据1列（默认）
- `span: 2` - 占据2列（创建更大的卡片）

注意：在移动端（单列布局）中，所有作品都会占据单列。

### 6. 示例：不同尺寸的作品

```javascript
// 横版宽屏作品，占据两列
{
    id: 1,
    title: "横版海报设计",
    category: "平面海报",
    thumbnail: "./assets/images/thumbnails/work1-thumb.jpg",
    original: "./assets/images/original/work1.jpg",
    description: "横版海报设计作品",
    layout: {
        aspectRatio: "16/9",
        span: 2
    }
},

// 竖版作品，占据一列
{
    id: 2,
    title: "竖版插画",
    category: "插画",
    thumbnail: "./assets/images/thumbnails/work2-thumb.jpg",
    original: "./assets/images/original/work2.jpg",
    description: "竖版插画作品",
    layout: {
        aspectRatio: "2/3",
        span: 1
    }
},

// 正方形作品，占据一列
{
    id: 3,
    title: "图标设计",
    category: "UI设计",
    thumbnail: "./assets/images/thumbnails/work3-thumb.jpg",
    original: "./assets/images/original/work3.jpg",
    description: "正方形图标设计",
    layout: {
        aspectRatio: "1/1",
        span: 1
    }
}
```

### 7. 响应式行为

瀑布流布局会根据屏幕尺寸自动调整：

- **桌面端**（≥1024px）：使用 `desktopColumns` 设置的列数
- **平板端**（640px-1023px）：使用 `tabletColumns` 设置的列数
- **移动端**（<640px）：使用 `mobileColumns` 设置的列数

### 8. 最佳实践

1. **多样化尺寸**：混合使用不同的宽高比，创造更有趣的视觉效果
2. **重点突出**：对重要作品使用 `span: 2` 使其更加突出
3. **平衡布局**：避免连续多个大尺寸作品，保持视觉平衡
4. **测试效果**：在不同设备上测试布局效果，确保响应式正常工作

### 9. 故障排除

如果布局显示不正常：

1. 检查 `aspectRatio` 格式是否正确（如 "4/3"）
2. 确认图片路径是否正确
3. 检查浏览器控制台是否有JavaScript错误
4. 尝试调整 `gap` 值，避免间距过大或过小

## 许可证

MIT License

