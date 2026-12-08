# EnglishLearning — Agent 工作说明

本仓库是一个纯静态的英语学习页面：`speaking-notebook.html`（单文件，无构建、无依赖，直接双击在浏览器打开）。

**核心规则（最重要）：新增的单词或词组必须排在最前面。**

页面按数组的原始顺序渲染，不做任何排序（`visibleWords()` 只用 `filter`，`render()` 直接 `slice`）。因此“排在最前面”= **把新条目插入到数组的最开头**，而不是追加到末尾，也不是按字母顺序插入。

---

## 1. 文件结构

| 位置 | 内容 |
| --- | --- |
| `speaking-notebook.html` 中的 `const words = [ ... ]` | 口语单词本数据源（单词 + 词组），**唯一的展示顺序来源** |
| `const learningNotes = { ... }` | 按 `word` 为键的高频搭配／相近表达，卡片上显示为 "搭配 / 用法" |
| `const wordForms = { ... }` | 按 `word` 为键的词形变化（仅部分单词需要） |
| `const podcastSeedEntries = [ ... ]` | 播客精听词条（第二个页面），按节目分组展示 |

## 2. 新增一条单词／词组

1. 打开 `speaking-notebook.html`，找到 `const words = [`（约第 39 行）。
2. **在该行下面（数组第一个元素的位置）插入新条目**，保持原有缩进与字段顺序：

```js
{type:"word",word:"...",ipa:"/.../",part:"名词 noun",meaning:"中文释义（必要时补充用法提示）",scene:"使用场景",example:"English example sentence.",translation:"例句中文翻译。"},
```

字段说明：

- `type`：`"word"`（单词）或 `"phrase"`（固定搭配／词组），决定它出现在「单词」还是「固定搭配 / 词组」标签页。
- `word`：展示用词条原文。词组可带 `sth / sb / doing` 等占位符（如 `commit to doing sth`）。
- `ipa`：音标，词组也要给；多音词用 ` · ` 分隔（如 `"/ˈprezənt/ · /prɪˈzent/"`）。
- `part`：词性，中英文并列（如 `"动词 / 名词 verb / noun"`、`"短语 phrasal verb"`）。
- `meaning`：中文释义；易混、易错点写在括号里。
- `scene`：一句话的典型使用场景，不重复 meaning。
- `example` / `translation`：英文例句 + 中文翻译，**逐句对应**。
- 字符串内统一使用中文全角标点；英文句型示例中的直角引号等按现有文件风格书写，不要破坏 JS 语法（不要出现未转义的裸 `"`）。

3. 如有搭配或词形变化，**同时**在 `learningNotes` / `wordForms` 的**对象开头**加上同名键（键必须与 `word` 完全一致）：

```js
"新词条":["常用搭配一（中文）","常用搭配二（中文）","常用搭配三（中文）"],
```

## 3. 排序约束（务必遵守）

- ✅ 新增条目放在 `words` 数组最前面（紧接 `const words = [` 之后）。
- ✅ 一次提交新增多条时，最新的在最前；同一次新增的多条之间保持你希望展示的顺序（一般把最想先看到的放最上）。
- ✅ `learningNotes` / `wordForms` 里的新键也放在对象开头，与上面的顺序对应，便于核对。
- ❌ 不要 `push` / 追加到数组末尾。
- ❌ 不要对数组或展示逻辑加 `sort()` 按字母排序；不要改动渲染顺序。
- ❌ 不要打乱、重排已有条目的相对顺序。
- ❌ 不要新增排序字段（如 `date`、`addedAt`）——顺序本身就是"时间倒序"，由插入位置表达。

## 4. 重复检查

新增前先在 `words` 里搜索该词条（`word:` 字段）：

- 已存在 → 不新增重复项；如确需补充，**就地修改**原条目（就地修改不改变其位置）。
- 不存在 → 按上面的规则插入到最前面。

## 5. 播客精听页（`podcastSeedEntries`）

同一节目的新词条同样是「新的在前」：新条目插入到该节目对应条目的最前面（即 `podcastSeedEntries` 数组开头），字段为：

```js
{id:"节目短名-词条",show:podcastShow,episode:podcastEpisode,type:"word",term:"...",ipa:"/.../",meaning:"...",context:"例句 + （中文）"},
```

`id` 需唯一；缺 `part` 时会被 `podcastParts` 补成 `"词性待补"`，建议直接在条目里写好 `part`。

## 6. 自检清单

- [ ] 新条目位于 `words` 数组第一项之后，刷新页面后出现在第 1 页最前（每页 `pageSize = 3`）。
- [ ] 条目出现在正确的分类标签页（`word` / `phrase` 计数会自动更新）。
- [ ] 字段完整：`type / word / ipa / part / meaning / scene / example / translation` 齐备。
- [ ] 例句与中文翻译逐句对应，标点风格一致。
- [ ] `learningNotes`（及需要的 `wordForms`）中已添加同名键，且位置在开头。
- [ ] 未改动既有条目的顺序，未引入重复词条。
- [ ] 页面能正常打开（JS 无语法错误）：`open speaking-notebook.html`，或在浏览器控制台确认无报错。
