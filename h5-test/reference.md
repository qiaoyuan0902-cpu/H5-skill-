# H5 测试技术参考手册

本文档供 Claude 在执行 `/h5-test` skill 时参考，包含已验证的技术方案和代码模板。

---

## 一、bilibili H5 活动页面通用特征

### 1.1 技术栈
- 框架：SolidJS（响应式，DOM 更新无需 React 的 virtual DOM diff）
- 样式：CSS Modules（类名格式 `_componentName_hash`，如 `_optionBtn_1s9n2_101`）
- 构建：Vite（bundle 文件名含 hash，如 `index-B2S96-lx.js`）
- 部署：`activity.hdslb.com/blackboard/activity{activityId}/assets/`

### 1.2 常见环境检测

| 检测类型 | 检测方式 | 绕过方案 |
|---------|---------|---------|
| App 环境 | UA 中是否含 `BiliApp\|BiliComic\|hikari` | UA 加入 `BiliApp/7.80.0` |
| 登录状态 | `window.__BiliUser__` 或 `/x/web-interface/nav` API | mock nav API + patch JS |
| 数据加载 | SolidJS `createResource` 的 `loading` 状态 | patch `N()` 函数 |

### 1.3 CSS Module 类名规律

活动页面的 CSS 类名格式：`_<语义名>_<5位hash>`

常见语义名（可用 `re.findall(r'_[a-zA-Z][a-zA-Z0-9]*_[a-zA-Z0-9]{5,}', html)` 提取）：

```
_homePage_*     首页
_startBtn_*     开始按钮
_quizPage_*     答题页
_question_*     题目容器
_questionTitle_* 题目文本
_optionList_*   选项列表
_optionBtn_*    选项按钮（可点击）
_label_*        选项标签（A/B/C/D）
_progressBar_*  进度条
_resultPage_*   结果页
_retryBtn_*     重新测试按钮
_shareBtn_*     分享按钮
```

---

## 二、JS Bundle Patch 方案

### 2.1 定位 JS bundle URL

```python
js_urls = []
page.on("response", lambda r: js_urls.append(r.url) if r.url.endswith('.js') else None)
page.goto(url, wait_until="networkidle")
# 找 activity.hdslb.com 下的主 bundle
main_bundle = next((u for u in js_urls if 'activity.hdslb.com' in u and 'index-' in u), None)
```

### 2.2 提取所有 CSS Module 类名

```python
import urllib.request, re
with urllib.request.urlopen(main_bundle) as r:
    js = r.read().decode('utf-8')
css_classes = re.findall(r'_[a-zA-Z][a-zA-Z0-9]*_[a-zA-Z0-9]{5,}', js)
print(sorted(set(css_classes)))
```

### 2.3 定位登录检查函数

在 JS bundle 中搜索以下模式：

```python
# 找 isLogin 相关
for kw in ['isLogin', 'isApp', 'BiliApp', 'checkLogin', 'Se()', 'N()']:
    idx = js.find(kw)
    if idx >= 0:
        print(f'{kw}: {js[max(0,idx-100):idx+300]}')
```

### 2.4 「你大脑里有什么」H5 的具体 Patch

```python
# Patch 1: 跳过题目加载检查
js = js.replace(
    "N=xe(()=>!P.loading&&!P.error&&Q()>0)",
    "N=xe(()=>true)"
)

# Patch 2: 跳过登录检查
se_orig = (
    "async function Se(){const U=!Fr&&Br();"
    "if(!Fr&&!U)return Bw(),!1;"
    "const F=await Ff();"
    "if(F.error&&console.warn(\"[login:\".concat(F.source,\"]\"),F.error),"
    "on().isLogin)return!0;"
    "try{if(!await xS())return!1}"
    "catch($e){return console.warn(\"[login:request]\",$e),!1}"
    "const Z=await Ff();"
    "return Z.error&&console.warn(\"[login:\".concat(Z.source,\"]\"),Z.error),"
    "on().isLogin}"
)
js = js.replace(se_orig, "async function Se(){return true;}")
```

### 2.5 通用 Patch 策略

当遇到新的 H5 页面时，按以下顺序排查：

1. **点击按钮无响应** → 搜索 `disabled` 相关逻辑，找到控制 disabled 的计算属性，patch 为 `true`
2. **跳转到下载页** → UA 加入 `BiliApp/7.80.0`
3. **弹出登录框** → 找到 `requestLogin`/`checkLogin` 函数，patch 为直接返回 `true`
4. **数据加载失败** → mock 对应 API 的响应

---

## 三、Playwright Route 拦截模板

### 3.1 Mock nav API（登录状态）

```python
MOCK_NAV = {
    "code": 0, "message": "0", "ttl": 1,
    "data": {
        "isLogin": True, "mid": 123456789,
        "uname": "test_user", "face": "",
        "level_info": {"current_level": 6},
        "money": 0, "moral": 70,
        "official": {"role": 0, "title": "", "desc": "", "type": -1},
        "vipType": 0, "vipStatus": 0,
        "email_verified": 1, "phone_verified": 1,
        "wbi_img": {"img_url": "", "sub_url": ""},
    }
}

def handle(route):
    url = route.request.url
    if "web-interface/nav" in url:
        route.fulfill(status=200, content_type="application/json",
                      body=json.dumps(MOCK_NAV))
    elif "index-B2S96-lx.js" in url:  # 替换为实际 bundle 文件名
        route.fulfill(status=200, content_type="application/javascript",
                      body=patched_js)
    else:
        route.continue_()

context.route("**/*", handle)
```

### 3.2 Mock 业务 API

```python
# 如果页面依赖特定业务 API，mock 其响应
def handle(route):
    url = route.request.url
    if "eva_operation/list" in url and "source_id=xxx" in url:
        route.fulfill(status=200, content_type="application/json",
                      body=json.dumps({"code": 0, "data": {"list": [...]}}))
    else:
        route.continue_()
```

---

## 四、结果类型识别方案

### 4.1 通过背景图 URL 识别（「你大脑里有什么」H5）

```python
RESULT_BG_MAP = {
    "wu":   "UAjO1wvovb",   # 雾
    "cao":  "5SxX4pNtuS",   # 草
    "ta":   "2MYkFlsu1S",   # TA
    "xiu":  "gg1XzpaScF",   # 锈
    "jie":  "Iiwrvjj6vt",   # 结
    "keng": "XzvN0xK4MU",   # 洞
    "shui": "QA5pqOaWQ0",   # 水
}

def get_result_type(page) -> str:
    section = page.query_selector("[class*='resultPage']")
    if not section:
        return "unknown"
    style = section.get_attribute("style") or ""
    for key, fragment in RESULT_BG_MAP.items():
        if fragment in style:
            return key
    return "unknown"
```

### 4.2 通过文本内容识别（通用方案）

```python
def get_result_text(page) -> str:
    # 尝试多种选择器
    for selector in [
        "[class*='resultTitle']",
        "[class*='result'] h1",
        "[class*='result'] [class*='title']",
        "[class*='resultType']",
    ]:
        el = page.query_selector(selector)
        if el:
            return el.inner_text().strip()
    return ""
```

### 4.3 通过 data 属性识别

```python
# 如果结果页有 data-result 或 data-type 属性
result_el = page.query_selector("[data-result], [data-type]")
if result_el:
    return result_el.get_attribute("data-result") or result_el.get_attribute("data-type")
```

---

## 五、完整 conftest.py（「你大脑里有什么」H5）

```python
import json, urllib.request, pytest
from playwright.sync_api import sync_playwright, BrowserContext

PAGE_URL = "https://www.bilibili.com/blackboard/era/8OV8jijgDis2Pw7S.html"
JS_BUNDLE_URL = (
    "https://activity.hdslb.com/blackboard/activity3ERAcwloghvzpu00"
    "/assets/index-B2S96-lx.js"
)
BILI_APP_UA = (
    "Mozilla/5.0 (iPhone; CPU iPhone OS 16_0 like Mac OS X) "
    "AppleWebKit/605.1.15 (KHTML, like Gecko) "
    "BiliApp/7.80.0 Mobile/15E148 Safari/604.1"
)
MOCK_NAV = {
    "code": 0, "message": "0", "ttl": 1,
    "data": {
        "isLogin": True, "mid": 123456789, "uname": "test_user", "face": "",
        "level_info": {"current_level": 6}, "money": 0, "moral": 70,
        "official": {"role": 0, "title": "", "desc": "", "type": -1},
        "vipType": 0, "vipStatus": 0, "email_verified": 1, "phone_verified": 1,
        "wbi_img": {"img_url": "", "sub_url": ""},
    }
}

_patched_js = None

def _get_patched_js():
    global _patched_js
    if _patched_js is not None:
        return _patched_js
    with urllib.request.urlopen(JS_BUNDLE_URL) as r:
        js = r.read().decode("utf-8")
    js = js.replace(
        "N=xe(()=>!P.loading&&!P.error&&Q()>0)",
        "N=xe(()=>true)"
    )
    se_orig = (
        "async function Se(){const U=!Fr&&Br();"
        "if(!Fr&&!U)return Bw(),!1;"
        "const F=await Ff();"
        "if(F.error&&console.warn(\"[login:\".concat(F.source,\"]\"),F.error),"
        "on().isLogin)return!0;"
        "try{if(!await xS())return!1}"
        "catch($e){return console.warn(\"[login:request]\",$e),!1}"
        "const Z=await Ff();"
        "return Z.error&&console.warn(\"[login:\".concat(Z.source,\"]\"),Z.error),"
        "on().isLogin}"
    )
    js = js.replace(se_orig, "async function Se(){return true;}")
    _patched_js = js
    return _patched_js

def _setup_routes(context: BrowserContext):
    patched_js = _get_patched_js()
    def handle(route):
        url = route.request.url
        if "web-interface/nav" in url:
            route.fulfill(status=200, content_type="application/json",
                          body=json.dumps(MOCK_NAV))
        elif "index-B2S96-lx.js" in url:
            route.fulfill(status=200, content_type="application/javascript",
                          body=patched_js)
        else:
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
def quiz_page(browser_context):
    page = browser_context.new_page()
    page.goto(PAGE_URL, wait_until="networkidle", timeout=30000)
    page.wait_for_selector("div[class*='startBtn']", timeout=10000)
    yield page
    page.close()
```

---

## 六、Page Object 完整实现（「你大脑里有什么」H5）

```python
from __future__ import annotations
from pathlib import Path
from typing import Literal
from playwright.sync_api import Page

RESULT_BG_MAP = {
    "wu": "UAjO1wvovb", "cao": "5SxX4pNtuS", "ta": "2MYkFlsu1S",
    "xiu": "gg1XzpaScF", "jie": "Iiwrvjj6vt", "keng": "XzvN0xK4MU",
    "shui": "QA5pqOaWQ0",
}
OPTION_INDEX = {"A": 0, "B": 1, "C": 2, "D": 3}
SCREENSHOT_ROOT = Path(__file__).parent.parent / "screenshots"

class QuizPage:
    def __init__(self, page: Page, test_name: str):
        self._page = page
        self._dir = SCREENSHOT_ROOT / test_name
        self._dir.mkdir(parents=True, exist_ok=True)
        self._step = 0

    def _shot(self, label: str) -> str:
        self._step += 1
        path = str(self._dir / f"{self._step:02d}_{label}.png")
        self._page.screenshot(path=path, full_page=True)
        return path

    def start(self):
        self._shot("home")
        self._page.click("div[class*='startBtn']")
        self._page.wait_for_selector("[class*='quizPage']", timeout=10000)
        self._shot("quiz_start")

    def choose(self, question_no: int, option: Literal["A","B","C","D"]):
        idx = OPTION_INDEX[option.upper()]
        self._page.wait_for_selector("[class*='optionBtn']", timeout=8000)
        opts = self._page.query_selector_all("[class*='optionBtn']")
        opts[idx].click()
        self._page.wait_for_timeout(800)
        self._shot(f"Q{question_no}_{option}")

    def answer_all(self, answers: list[str]):
        for q_no, opt in enumerate(answers, start=1):
            self.choose(q_no, opt)

    def wait_for_result(self, timeout: int = 10000):
        self._page.wait_for_selector("[class*='resultPage']", timeout=timeout)
        self._shot("result")

    def get_result_type(self) -> str:
        section = self._page.query_selector("[class*='resultPage']")
        if not section:
            return "unknown"
        style = section.get_attribute("style") or ""
        for key, fragment in RESULT_BG_MAP.items():
            if fragment in style:
                return key
        return "unknown"
```

---

## 七、pytest.ini 标准配置

```ini
[pytest]
testpaths = tests
addopts =
    -v
    --tb=short
    --html=report/test_report.html
    --self-contained-html
    --no-header
```

---

## 八、依赖安装

```bash
pip3 install playwright pytest pytest-playwright pytest-html
playwright install chromium
```
