# 贡献指南

感谢你对 CQUE-ACM-Templates-Py 的关注！本项目由 **CQUE-ACMers** 集训队维护，主要贡献与维护者为 **Aki**。

---

## 项目理念

- **`ACM-Templates-Py.md` 是唯一核心交付物**。所有模板修改应直接更新此文件，它是算法的唯一真相源（single source of truth）。
- `src/` 和 `tests/` 中的 Python 代码仅用于**验证模板正确性**，不对外发布为可安装包。
- 目标用户是算法竞赛选手（CSP / NOIP / ICPC / 蓝桥杯），模板应**可直接复制粘贴**到比赛代码中使用。

---

## 如何贡献

### 报告问题

如果你发现模板中的错误（算法逻辑、复杂度标注、题目链接失效等），请提交 Issue：

1. 在标题中注明受影响的章节（如 `[13. 数论] 线性筛模板溢出`）
2. 描述问题现象和预期行为
3. 如可能，附上可以复现问题的测试用例

### 提交改进（Pull Request）

1. **Fork 本仓库**
2. **创建功能分支**：`feat/add-segment-tree-beats`、`fix/kmp-border-array`
3. **修改 `ACM-Templates-Py.md`**（这是主要维护目标）
4. **（可选）更新对应 `src/` 和 `tests/` 代码**以验证改动
5. **更新 CHANGELOG.md** 的 `[Unreleased]` 部分
6. **提交 PR** 到 `main` 分支

---

## 模板编写规范

### 结构要求

每个算法模板应遵循以下格式：

````markdown
### N.M 算法名称

**复杂度**：时间 O(...)，空间 O(...)

**应用场景**：1-2 句话说明何时使用

```python
def algorithm_name(params) -> ReturnType:
    """简短说明"""
    # 实现代码
    pass
```

**题目链接**：
- 洛谷 PXXXX — [题目名称](https://www.luogu.com.cn/problem/PXXXX)
- LeetCode XXX — [题目名称](https://leetcode.cn/problems/...)
````

### 代码风格

- 遵循 [PEP 8](https://peps.python.org/pep-0008/)，4 空格缩进
- 使用 Python 3.10+ 的类型标注（`list[int]`、`dict[str, int]` 等）
- 变量名简洁但不失可读性（竞赛风格）
- 注释使用中文，解释算法思路而非复述代码
- 核心函数在 **10-30 行** 以内，力求清晰可读

### 题目链接

- **优先选择洛谷**（国内选手常用）和 **LeetCode 中国站**（leetcode.cn）
- 每个算法至少附带 **1-2 个** 题目链接
- 链接格式：`- 洛谷 PXXXX — [题目名称](URL)`

### 文档风格

- 章节标题：`## N 标题`（N 为章节编号）
- 子章节：`### N.M 子标题`
- 用 `**加粗**` 标注关键概念和复杂度
- 用表格整理多算法对比（如 DP 选型速记表）

---

## 验证模板正确性

项目的 `src/` 和 `tests/` 目录用于验证模板代码的逻辑正确性：

```bash
# 安装测试依赖
pip install pytest

# 运行全部测试
pytest tests/

# 运行特定模块测试
pytest tests/test_string/
```

为新增的模板添加测试：

1. 在 `tests/` 下对应目录创建测试文件
2. 使用洛谷 / LeetCode 的样例输入输出作为测试用例
3. 确保 `pytest` 全部通过后再提交

---

## 行为准则

- 尊重点子原创性，引用他人的算法实现时在注释中注明来源
- 讨论聚焦于技术问题，保持专业和友善
- 对初学者友好——这是面向 CQUE 集训队的学习资源

---

## 许可

本项目采用 [MIT License](./LICENSE)，支持二次创作与修改，所有人均可使用。提交贡献即表示你同意在此许可下分发你的代码。

如二次创作涉及学校标识元素，请注意其版权归重庆第二师范学院所有，不在本模板开源许可的授权范围内（详见 [README](./README.md#许可与声明)）。
