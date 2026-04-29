# H5 自动化测试 Skill

针对 bilibili H5 活动页面的 Claude Code skill，根据需求文档自动生成测试用例、执行测试、保存截图、生成 HTML 报告，用于功能验证和回归测试。

## 快速开始

### 安装

```bash
# 克隆到 Claude Code 个人 skills 目录
git clone https://github.com/qiaoyuan0902-cpu/H5-skill- ~/.claude/skills/h5-test
```

安装后重启 Claude Code，输入 `/h5-test` 即可调用。

### 使用

```
/h5-test <H5页面URL> <需求文档路径>
```

**示例：**

```
/h5-test https://www.bilibili.com/blackboard/era/8OV8jijgDis2Pw7S.html ./需求文档.md
```

## 功能

- **自动分析页面结构**：识别按钮、选项、结果页的 DOM 选择器
- **自动处理环境检测**：绕过 BiliApp UA 检测、登录检测、数据加载检测
- **根据需求文档生成测试用例**：正常路径 + 边界/平票/优先级场景
- **执行测试并截图**：每个操作步骤自动截图，按用例分目录保存
- **生成 HTML 报告**：`report/test_report.html`，可直接在浏览器查看

## 输出结构

```
<项目目录>/
├── conftest.py
├── pytest.ini
├── pages/h5_page.py
├── tests/
│   ├── test_normal.py
│   └── test_edge.py
├── screenshots/
│   ├── <test_case_1>/
│   │   ├── 01_home.png
│   │   ├── 03_Q1_A.png
│   │   └── 10_result.png
│   └── <test_case_2>/...
└── report/test_report.html
```

## 文件说明

| 文件 | 说明 |
|------|------|
| `h5-test/SKILL.md` | Skill 主文件，包含完整执行流程指令 |
| `h5-test/reference.md` | 技术参考：JS patch 方案、选择器模式、代码模板 |
| `h5-test/examples.md` | 使用示例和常见问题 |

## 适用场景

- 答题类 H5（多选题、结果分类）
- 投票类 H5
- 表单类 H5
- 任何需要验证交互逻辑和结果正确性的 bilibili 活动页面

## 依赖

```bash
pip3 install playwright pytest pytest-playwright pytest-html
playwright install chromium
```
