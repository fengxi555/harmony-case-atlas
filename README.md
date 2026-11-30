# 鸿蒙案例图谱 · harmony-case-atlas

把华为云「鸿蒙开发实践中心」里散落在列表页的 **73 个官方实践案例**，整理成一个可按技术栈、业务场景、难度、时长交叉筛选的单文件静态索引页。

打开 `index.html` 即可使用，无需后端、无需构建、无外部依赖。

## 为什么做这个

鸿蒙开发实践中心的案例列表只有「上一页/下一页」和首页推荐位，想找到「用 Canvas 做过游戏、难度入门、30 分钟能跑完」的案例，只能一条条翻。73 条案例里，技术标签有 30 多个、业务场景 14 类，靠肉眼看不过来。

这个索引页把官方公开接口里的元数据拉下来，做成可以组合过滤的检索界面：

- 想学某个技术栈 → 点技术栈 chip，直接筛出用到它的案例
- 想看某个行业怎么落地 → 点业务场景 chip（教育学习、医疗健康、政务服务……）
- 想快速练手 → 难度选「入门」+ 时长选「30 分钟」
- 想直接读代码 → 每张卡片都有「打开代码仓」直达 GitCode

## 功能

| 功能 | 说明 |
| --- | --- |
| 关键词搜索 | 多关键词空格分隔、AND 语义，同时匹配标题、简介、技术标签、场景、难度 |
| 四组 facet 筛选 | 业务场景 / 难度 / 时长 / 技术栈，每个 chip 上标出该值下的案例数量 |
| 四种排序 | 默认顺序、标题（中文拼音序）、难度（进阶优先）、时长（长优先） |
| 组合过滤 | 四组 facet 与关键词同时生效，可叠加 |
| 卡片信息 | 难度徽标、时长徽标、业务场景、标题、简介摘要、技术标签、详情/代码仓双入口 |
| 清空筛选 | 有任一条件时出现「清空筛选」，一键回到全量 |

筛选状态全部在前端内存里，切换即时生效，无网络请求。

## 数据来源

```
GET https://harmonybp.developer.huaweicloud.com/api/cases?page=1&page_size=50
GET https://harmonybp.developer.huaweicloud.com/api/cases?page=2&page_size=50
```

两页共 73 条（接口 `page_size` 上限 50）。原始字段中只保留用于检索与展示的部分：

```json
{
  "id": "案例 id，详情页 https://harmonybp.developer.huaweicloud.com/cases/<id>",
  "title": "案例标题",
  "desc": "案例简介",
  "duration": "30min | >=60min | >=120min",
  "level": "入门 | 进阶",
  "scene": "业务场景",
  "tags": ["技术标签"],
  "repo": "https://gitcode.com/harmony-practice-center/xxx.git"
}
```

73 条案例全部带公开代码仓，都指向 [harmony-practice-center](https://gitcode.com/harmony-practice-center) 组织。

数据集概况：

- 案例总数 **73**
- 技术标签去重后 **30+**
- 业务场景 **14 类**：餐饮美食、出行交通、房产装修、工具应用、健康运动、教育学习、金融理财、商城购物、商务会务、社交与内容、生活服务、医疗健康、游戏娱乐、政务服务
- 难度只有两档：入门 / 进阶
- 时长三档：30min / >=60min / >=120min

## 结构

```
harmony-case-atlas/
├── index.html    # 全部内容：样式 + 数据 + 交互逻辑，单文件 38 KB
├── cases.json    # 73 条案例的裁剪数据集，与 index.html 内联的那份一致
└── README.md
```

`index.html` 底部有：

```html
<script id="data" type="application/json">…73 条案例…</script>
```

数据是内联的，所以你把这一个文件发给别人、或者直接双击打开，都能完整使用。`cases.json` 单独留一份，方便复用或做二次处理。

## 使用

直接用浏览器打开 `index.html`。

想重新拉一遍数据（比如官方新增了案例）：

```powershell
$all = @()
foreach ($p in 1, 2) {
  $r = Invoke-RestMethod "https://harmonybp.developer.huaweicloud.com/api/cases?page=$p&page_size=50"
  $all += $r.cases
}
$all.Count   # 73
```

然后按上面的字段结构裁剪，替换 `index.html` 里 `<script id="data">` 的内容即可。

## 实现说明

- 原生 JavaScript，无框架、无构建步骤，DOM 用字符串模板 + `innerHTML` 一次渲染（73 条数据量级下足够快）
- 搜索输入做了 120ms 防抖，避免每次按键都重排
- 所有案例文本在插入 DOM 前经过 HTML 转义，官方标题里出现 `<` `&` 之类也不会破坏结构
- 技术栈 chip 按案例数量降序排列，常用的（ArkTS、ArkUI、Canvas…）自动排在前面，被人扫到的概率更高
- 深色主题，用 CSS `radial-gradient` 做背景光晕，卡片 hover 有上浮与顶部渐变线

## License

案例文本与代码仓归属华为云与各案例作者，本仓库只做索引整理，供学习检索使用。
