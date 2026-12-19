# ECharts 图表大师（技能文档与模板）

这是 WorkBuddy 技能 **ECharts 图表大师**（`munger-perspective-cdm`）的文档与模板部分。它能根据表格 / JSON / CSV 数据和业务上下文，自动选择图表类型并生成可交互的 HTML 图表。

> 本仓库**不包含** `echarts.min.js`（约 1 MB），请按下方说明自行下载并放到图表 HTML 的同级目录。

## 文件说明

| 文件 | 用途 |
|---|---|
| `SKILL.md` | 技能入口：工作流、图表选型表、输出规范、常见问题 |
| `references/chart-design.md` | 图表设计指南与配色模板 |
| `assets/echarts-base-template.html` | 可直接复制的 HTML 图表模板，已引用 `./echarts.min.js` |

## 下载 ECharts

模板按 **ECharts 5.5.0** 编写，建议下载相同版本以获得一致效果。

### 方式一：下载单文件到本地（推荐）

在生成图表的目录执行：

```bash
curl -L https://cdn.jsdelivr.net/npm/echarts@5.5.0/dist/echarts.min.js -o echarts.min.js
```

Windows PowerShell：

```powershell
Invoke-WebRequest -Uri "https://cdn.jsdelivr.net/npm/echarts@5.5.0/dist/echarts.min.js" -OutFile "echarts.min.js"
```

下载后，把 `echarts.min.js` 和生成的 `chart.html` 放在**同一个目录**，模板中的 `<script src="./echarts.min.js"></script>` 即可正常工作。

### 方式二：npm 安装（前端工程中使用）

```bash
npm install echarts@5.5.0
```

在代码中按需引入：

```js
import * as echarts from 'echarts';
```

### 方式三：使用 CDN（仅联网环境可用）

把模板中的：

```html
<script src="./echarts.min.js"></script>
```

替换为：

```html
<script src="https://cdn.jsdelivr.net/npm/echarts@5.5.0/dist/echarts.min.js"></script>
```

> 技能文档建议优先使用本地文件，避免 CDN 不可达导致图表空白。

## 使用流程

1. 复制 `assets/echarts-base-template.html` 为 `chart.html`
2. 将 ECharts 下载到同目录（见上）
3. 在模板的 `option` 中填入真实数据
4. 本地预览：

```bash
python3 -m http.server 8082
```

然后访问 `http://localhost:8082/chart.html`。

## 来源

- ECharts 官方仓库：<https://github.com/apache/echarts>
- ECharts 发布页：<https://github.com/apache/echarts/releases>
