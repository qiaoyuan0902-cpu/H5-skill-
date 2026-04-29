# 使用示例

## 示例一：「你大脑里有什么？」答题 H5

### 调用命令

```
/h5-test https://www.bilibili.com/blackboard/era/8OV8jijgDis2Pw7S.html /Users/bilibili/PythonProject/H5test/答题路径与平票验证参考.md
```

### 需求文档摘要

- 7 道题，双标签加权计分（主标签 +2，副标签 +1）
- 7 种结果类型：雾/草/TA/锈/结/洞/水
- 优先级：雾 > 草 > TA > 锈 > 结 > 洞 > 水
- 需验证：7 条纯净胜出路径 + 6 个平票优先级场景

### 生成的测试用例清单

```
【纯净胜出路径 - 7条】
TC-001: 雾(wu)胜出   路径: A-B-B-A-B-A-C  预期: wu=10分
TC-002: 草(cao)胜出  路径: B-A-D-D-B-B-D  预期: cao=9分
TC-003: TA(ta)胜出   路径: C-D-C-B-D-C-B  预期: ta=9分
TC-004: 锈(xiu)胜出  路径: A-D-B-D-D-D-A  预期: xiu=11分
TC-005: 结(jie)胜出  路径: B-A-C-B-A-D-C  预期: jie=10分
TC-006: 洞(keng)胜出 路径: D-D-B-C-D-A-B  预期: keng=10分
TC-007: 水(shui)胜出 路径: D-C-A-D-C-B-D  预期: shui=10分

【平票优先级场景 - 6条】
TC-008: 雾 vs 草 平票→雾胜  路径: A-D-D-A-B-C-C  并列5分
TC-009: 草 vs TA 平票→草胜  路径: B-A-D-B-D-D-B  并列5分
TC-010: TA vs 锈 平票→TA胜  路径: D-B-D-B-A-D-A  并列4分
TC-011: 锈 vs 结 平票→锈胜  路径: A-D-C-D-A-D-C  并列6分
TC-012: 结 vs 洞 平票→结胜  路径: D-A-C-B-D-A-C  并列6分
TC-013: 洞 vs 水 平票→洞胜  路径: D-D-A-D-C-A-D  并列7分
```

### 执行结果

```
======================== 13 passed in 151.33s (0:02:31) ========================

截图目录：screenshots/（13个子目录，每目录10张截图）
HTML报告：report/test_report.html
```

### 截图目录结构

```
screenshots/
├── pure_win_wu/
│   ├── 01_home.png          # 首页截图
│   ├── 02_quiz_start.png    # 答题页开始
│   ├── 03_Q1_A.png          # 第1题选A后
│   ├── 04_Q2_B.png
│   ├── 05_Q3_B.png
│   ├── 06_Q4_A.png
│   ├── 07_Q5_B.png
│   ├── 08_Q6_A.png
│   ├── 09_Q7_C.png
│   └── 10_result.png        # 结果页截图
├── pure_win_cao/
│   └── ...（同上结构）
└── tie_wu_vs_cao/
    └── ...
```

---

## 示例二：通用 H5 表单/投票页面

### 调用命令

```
/h5-test https://example.bilibili.com/activity/vote.html ./需求文档.md
```

### 需求文档示例内容

```markdown
# 投票活动需求

## 功能说明
- 用户可以为 3 个候选项投票
- 每人只能投一票
- 投票后显示当前票数百分比
- 未登录用户点击投票弹出登录引导

## 验证场景
1. 正常投票流程：选择候选项 → 点击投票 → 显示结果
2. 重复投票：已投票用户再次点击 → 提示"已投票"
3. 未登录投票：未登录状态点击 → 弹出登录引导
```

### skill 执行流程

1. **读取需求文档** → 识别 3 个验证场景
2. **分析页面 DOM** → 找到投票按钮、候选项、结果展示区的选择器
3. **处理登录检测** → mock nav API 返回已登录/未登录状态
4. **生成测试用例**：
   - `test_normal_vote`: 正常投票流程
   - `test_duplicate_vote`: 重复投票提示
   - `test_unlogin_vote`: 未登录引导
5. **执行并截图** → 每步操作截图
6. **生成报告** → `report/test_report.html`

---

## 安装 skill 的方式

### 方式一：个人全局安装（推荐）

```bash
# 克隆仓库到本地
git clone https://github.com/qiaoyuan0902-cpu/H5-skill- ~/.claude/skills/h5-test

# 或者只复制 skill 目录
mkdir -p ~/.claude/skills/h5-test
curl -o ~/.claude/skills/h5-test/SKILL.md \
  https://raw.githubusercontent.com/qiaoyuan0902-cpu/H5-skill-/main/h5-test/SKILL.md
```

安装后在任意项目中输入 `/h5-test` 即可调用。

### 方式二：项目级安装

```bash
# 在项目根目录下
mkdir -p .claude/skills/h5-test
cp -r ~/.claude/skills/h5-test/* .claude/skills/h5-test/
```

### 方式三：通过 Claude Code 插件安装（未来支持）

```bash
claude install https://github.com/qiaoyuan0902-cpu/H5-skill-
```

---

## 常见问题

### Q: 页面点击后无响应怎么办？
A: 通常是登录检测或数据加载检测。skill 会自动分析 JS bundle，找到对应的检查函数并 patch。详见 reference.md 第二节。

### Q: 结果类型识别不到怎么办？
A: skill 会先尝试背景图 URL 识别，再尝试文本内容识别，最后尝试 data 属性识别。如果都失败，会输出结果页的完整 HTML 供人工分析。

### Q: 测试执行很慢怎么办？
A: 每条用例约 10-15 秒（含页面加载 + 7次点击 + 截图）。13 条用例约 2-3 分钟。可以用 `-k` 参数只跑特定用例：`pytest tests/ -k "wu or cao"`。

### Q: 如何更新 skill？
```bash
cd ~/.claude/skills/h5-test
git pull
```
