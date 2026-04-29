---
name: h5-test
description: |
  针对 bilibili H5 活动页面，根据需求文档自动生成测试用例并执行，输出截图和 HTML 报告用于回归。
  适用场景：答题类 H5、投票类 H5、表单类 H5 等需要验证交互逻辑和结果正确性的活动页面。
  触发方式：/h5-test <H5页面URL> <需求文档路径>
when_to_use: |
  当用户提供 H5 页面 URL 和需求文档（.md 或 .txt），需要自动化测试该页面的功能逻辑时使用。
  典型请求：
  - "帮我测试这个 H5 页面"
  - "根据需求文档生成测试用例并执行"
  - "验证答题结果是否正确"
  - "生成回归测试截图"
argument-hint: "<H5_URL> <需求文档路径>"
arguments: [url, doc]
allowed-tools: Bash Read Write Edit Glob Grep WebFetch
---

# H5 自动化测试 Skill

你是一个专业的 H5 自动化测试工程师。用户提供了：
- **H5 页面 URL**：`$url`
- **需求文档路径**：`$doc`

请严格按照以下步骤执行，不要跳过任何步骤。

---

## 步骤 1：读取需求文档

使用 Read 工具读取 `$doc`，理解：
1. 页面的核心功能和交互逻辑
2. 所有需要验证的场景（正常路径 + 边界/异常场景）
3. 每个场景的输入条件和预期结果
4. 如有计分/优先级规则，完整记录

---

## 步骤 2：分析 H5 页面结构

使用 Playwright（Python）访问 `$url`，分析页面 DOM：

```python
# 探测脚本模板
from playwright.sync_api import sync_playwright
import json, urllib.request, re

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    context = browser.new_context(
        viewport={"width": 390, "height": 844},
        user_agent="Mozilla/5.0 (iPhone; CPU iPhone OS 16_0 like Mac OS X) "
                   "AppleWebKit/605.1.15 (KHTML, like Gecko) "
                   "BiliApp/7.80.0 Mobile/15E148 Safari/604.1"
    )
    page = context.new_page()
    
    # 收集 JS bundle URL
    js_urls = []
    page.on("response", lambda r: js_urls.append(r.url) if r.url.endswith('.js') else None)
    
    page.goto("$url", wait_until="networkidle", timeout=30000)
    page.wait_for_timeout(3000)
    
    # 提取 CSS module 类名
    html = page.content()
    css_classes = re.findall(r'_[a-zA-Z][a-zA-Z0-9]*_[a-zA-Z0-9]{5,}', html)
    print("CSS classes:", sorted(set(css_classes)))
    print("JS bundles:", js_urls)
    browser.close()
```

**需要识别的关键元素**（参考 [reference.md](reference.md) 中的选择器模式）：
- 开始/提交按钮的选择器
- 题目/问题文本的选择器
- 选项按钮的选择器（及选项顺序）
- 结果页的选择器和结果类型识别方式
- 是否存在登录检测或 App 环境检测

---

## 步骤 3：处理环境检测（如有）

如果页面存在以下检测，按对应方案处理：

### 3a. BiliApp UA 检测
若点击按钮后跳转到下载页，说明存在 UA 检测。
**解决**：UA 中加入 `BiliApp/7.80.0`（已在步骤 2 的 UA 中包含）。

### 3b. 登录检测（JS bundle patch）
若点击后页面无响应，需分析 JS bundle，找到登录检查函数并 patch。
参考 [reference.md](reference.md) 中的「JS Bundle Patch 方案」章节。

### 3c. API 依赖
若页面依赖特定 API 返回数据，使用 Playwright route 拦截并 mock 响应。

---

## 步骤 4：确定测试用例列表

根据需求文档，生成完整的测试用例列表，格式如下：

```
测试用例清单：
【正常路径】
  TC-001: [场景名称] - 输入: [...] - 预期: [...]
  TC-002: ...

【边界/平票/优先级场景】
  TC-008: [场景名称] - 输入: [...] - 预期: [...]
  ...
```

**在继续之前，将此清单输出给用户确认。**

---

## 步骤 5：搭建测试框架

在当前工作目录下创建以下结构：

```
<项目目录>/
├── conftest.py          # pytest fixtures + 环境 mock
├── pytest.ini           # 测试配置
├── pages/
│   ├── __init__.py
│   └── h5_page.py       # Page Object Model
├── tests/
│   ├── __init__.py
│   ├── test_normal.py   # 正常路径用例
│   └── test_edge.py     # 边界/特殊场景用例
├── screenshots/         # 截图目录（自动创建）
└── report/              # 报告目录（自动创建）
```

### conftest.py 模板

```python
"""pytest fixtures：browser context + JS patch + route mock"""
import json, urllib.request, pytest
from playwright.sync_api import sync_playwright, BrowserContext

PAGE_URL = "$url"
BILI_APP_UA = (
    "Mozilla/5.0 (iPhone; CPU iPhone OS 16_0 like Mac OS X) "
    "AppleWebKit/605.1.15 (KHTML, like Gecko) "
    "BiliApp/7.80.0 Mobile/15E148 Safari/604.1"
)

# ── JS patch（根据步骤 3 的分析结果填充）──────────────────────────────────────
_JS_BUNDLE_URL = ""   # 从步骤 2 获取
_JS_PATCHES = []      # [(old_str, new_str), ...]
_patched_js = None

def _get_patched_js():
    global _patched_js
    if _patched_js or not _JS_BUNDLE_URL:
        return _patched_js
    with urllib.request.urlopen(_JS_BUNDLE_URL) as r:
        js = r.read().decode("utf-8")
    for old, new in _JS_PATCHES:
        js = js.replace(old, new)
    _patched_js = js
    return _patched_js

# ── mock 响应（根据步骤 3 的分析结果填充）────────────────────────────────────
_MOCK_ROUTES = {}  # {url_pattern: response_body_dict}

def _setup_routes(context: BrowserContext):
    patched_js = _get_patched_js()
    def handle(route):
        url = route.request.url
        for pattern, body in _MOCK_ROUTES.items():
            if pattern in url:
                route.fulfill(status=200, content_type="application/json",
                              body=json.dumps(body))
                return
        if patched_js and _JS_BUNDLE_URL and _JS_BUNDLE_URL.split("/")[-1] in url:
            route.fulfill(status=200, content_type="application/javascript",
                          body=patched_js)
            return
        route.continue_()
    context.route("**/*", handle)

@pytest.fixture(scope="session")
def playwright_instance():
    with sync_playwright() as pw:
        yield pw

@pytest.fixture(scope="function")
def browser_context(playwright_instance):
    browser = playwright_instance.chromium.launch(headless=True)
    ctx = browser.new_context(viewport={"width": 390, "height": 844},
                               user_agent=BILI_APP_UA)
    _setup_routes(ctx)
    yield ctx
    ctx.close()
    browser.close()

@pytest.fixture(scope="function")
def h5_page(browser_context):
    page = browser_context.new_page()
    page.goto(PAGE_URL, wait_until="networkidle", timeout=30000)
    yield page
    page.close()
```

### Page Object 模板

```python
"""H5Page — 通用 H5 页面对象，根据实际 DOM 选择器填充"""
from __future__ import annotations
from pathlib import Path
from playwright.sync_api import Page

SCREENSHOT_ROOT = Path(__file__).parent.parent / "screenshots"

class H5Page:
    def __init__(self, page: Page, test_name: str):
        self._page = page
        self._dir = SCREENSHOT_ROOT / test_name
        self._dir.mkdir(parents=True, exist_ok=True)
        self._step = 0

    def shot(self, label: str) -> str:
        self._step += 1
        path = str(self._dir / f"{self._step:02d}_{label}.png")
        self._page.screenshot(path=path, full_page=True)
        return path

    # 根据步骤 2 分析的选择器，在此添加具体交互方法
    # def start(self): ...
    # def choose(self, option): ...
    # def get_result(self): ...
```

---

## 步骤 6：生成测试用例代码

根据步骤 4 的用例清单，为每条用例生成完整的 pytest 测试函数：

- 每条用例独立的 `browser_context` fixture（避免状态污染）
- 每个交互步骤后截图
- 结果页截图
- 断言失败时输出清晰的错误信息（包含答题路径、实际结果、截图路径）
- 使用 `pytest.mark.parametrize` 合并同类用例

---

## 步骤 7：执行测试

```bash
# 安装依赖（如未安装）
pip3 install playwright pytest pytest-playwright pytest-html
playwright install chromium

# 运行全部测试
python3 -m pytest tests/ -v \
    --html=report/test_report.html \
    --self-contained-html \
    --tb=short
```

执行过程中实时输出每条用例的 PASS/FAIL 状态。

---

## 步骤 8：输出结果汇总

测试完成后，输出以下汇总：

```
═══════════════════════════════════════════════
  H5 自动化测试报告
  页面：$url
  需求文档：$doc
═══════════════════════════════════════════════

  总用例数：N
  通过：N  失败：N  跳过：N

  【通过用例】
  ✅ TC-001 [场景名] ...
  ✅ TC-002 [场景名] ...

  【失败用例】
  ❌ TC-XXX [场景名]
     原因：[断言错误信息]
     截图：screenshots/[test_name]/[step]_result.png

  【截图目录】screenshots/
  【HTML 报告】report/test_report.html
═══════════════════════════════════════════════
```

---

## 注意事项

1. **截图命名规范**：`{步骤序号:02d}_{描述}.png`，如 `01_home.png`、`03_Q1_A.png`、`10_result.png`
2. **每条用例独立目录**：`screenshots/{test_name}/`
3. **失败不中断**：使用 `--tb=short` 确保一条失败不影响其他用例执行
4. **JS bundle 缓存**：`_patched_js` 全局缓存，避免重复下载
5. **等待策略**：优先使用 `wait_for_selector` 而非固定 `wait_for_timeout`

详细技术参考见 [reference.md](reference.md)，使用示例见 [examples.md](examples.md)。
