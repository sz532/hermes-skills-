# 新浪博客爬取实战指南

> 基于 2026-05-21 测试验证的完整工作流。

## 目标

抓取新浪博客热门文章排行榜内容及正文。

## 流程

### Step 1: 获取排行榜URL列表

排行页面：`https://blog.sina.com.cn/lm/rank/`

- `web_extract` 可获取页面，但标题和正文有**编码乱码**
- 乱码不影响URL提取 — 文章链接仍然是正确的
- 分类：娱乐、财经(股票)、体育、IT等

### Step 2: 逐篇抓取文章标题+正文

每篇文章用 curl + **完整浏览器 headers**（缺了必 418）：

```bash
curl -sL --max-time 15 \
  -H "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36" \
  -H "Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8" \
  -H "Accept-Language: zh-CN,zh;q=0.9,en;q=0.8" \
  -H "Accept-Encoding: gzip, deflate, br" \
  -H "Cache-Control: no-cache" \
  -H 'Sec-Ch-Ua: "Not_A Brand";v="8", "Chromium";v="120", "Google Chrome";v="120"' \
  -H "Sec-Ch-Ua-Mobile: ?0" \
  -H 'Sec-Ch-Ua-Platform: "Windows"' \
  -H "Sec-Fetch-Dest: document" \
  -H "Sec-Fetch-Mode: navigate" \
  -H "Sec-Fetch-Site: none" \
  -H "Sec-Fetch-User: ?1" \
  -H "Upgrade-Insecure-Requests: 1" \
  -H "Referer: https://blog.sina.com.cn/" \
  --compressed \
  "https://blog.sina.com.cn/s/blog_xxx.html"
```

### Step 3: 诊断文章是否有效

从 `<title>` 标签判断：

| title 内容 | 含义 | 处理 |
|-----------|------|------|
| `山_古天乐_新浪博客` | ✅ 有效 | 提取正文 |
| `新浪博客` | ❌ 失效/重定向 | 跳过 |
| `<title></title>`（空） | ❌ 不存在 | 跳过 |

实际测试中，约 50% 的排行页文章已失效（返回默认"新浪博客"标题）。

### Step 4: 提取正文

正文在 `class="articalContent"` 的 div 中，需要用嵌套 div 计数法（不能用简单正则）：

参见主 SKILL.md 第 11 节的 `extract_artical_content()` 函数。

清理后：
```python
text = re.sub(r'<br\s*/?>', '\n', content)
text = re.sub(r'<[^>]+>', '', text)
text = re.sub(r'&nbsp;', ' ', text)
```

### Step 5: 保存本地副本并交付验证

⚠️ **关键步骤**：绕过反爬抓到的原文链接，用户在浏览器里打不开（新浪返回418）。

**正确交付方式：**
1. 把抓取到的完整HTML页面保存为本地文件（如 `sina-article-1.html`）
2. 生成一个汇总HTML（包含5篇的标题/正文/原文链接）
3. 写入用户桌面 `hermes-files/` 目录
4. 交付时说明原文链接被反爬拦截，但本地文件可直接打开验证

**这个步骤不是可选的。** 如果不保存本地副本，用户会怀疑数据造假。

## 已知问题

### 关键警告：排行榜是历史总排名，不是今日内容

新浪博客排行页面（`/lm/rank/`）的"今日热文排行"标签是**误导性的**——它实际上是按全站历史总点击量排序，内容可能是几年前的文章（实测发现2019年的文章排在前面）。

**不要相信"今日"标签。** 要找真正的新文章，用日期搜索替代（见主 SKILL.md 第 8 节）。

### 其他已知问题

1. **排行页编码乱码** — web_extract 返回 garbled text，不影响URL提取。不要浪费时间修复编码，直接提取URL跳到Step 2。
2. **文章高失效比例** — 很多老文章的 URL 仍存在于排行榜但内容已删除。快速诊断 title 后跳过。
3. **418 反爬不稳定** — 同一篇文章有时返回418有时正常。换几篇即可，不是方案问题。
4. **文章中的图片** — 正文中的 `<img>` 标签会被 HTML 清理删除。如果需要图片，保留 raw HTML 或单独处理。

## 测试验证方案

在交付数据给用户之前，先验证方案是否真的有效：

### 测试步骤

```bash
# 测试1: 不带完整headers → 验证是否触发418
curl -sI --max-time 10 \
  -H "User-Agent: Mozilla/5.0 ..." \
  "https://blog.sina.com.cn/s/blog_xxx.html" | grep HTTP
# 预期输出: HTTP/2 418

# 测试2: 带完整headers → 验证绕过成功  
curl -sL --max-time 15 [完整headers] "URL" | grep '<title>'
# 预期输出: <title>具体标题_作者_新浪博客</title>

# 测试3: web_extract → 验证是否能直接抓取
# 预期: 返回空或失败
```

### 验证清单

- [ ] 不带headers → 418
- [ ] 完整headers → 200
- [ ] 拿到的标题是真实的（非"新浪博客"默认值）
- [ ] 正文有实际中文内容（非空壳）
- [ ] 检查内容年份：如果是几年前的，说明排行榜是历史总排名
