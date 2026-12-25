# CQUE-ACM-Templates-Py

<div align="center">

**CQUE-ACMers · 算法竞赛模板库（Python 版）**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
[![Python](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/)
[![Lines](https://img.shields.io/badge/total%20lines-8600+-brightgreen.svg)](./ACM-Templates-Py.md)

</div>

一份面向算法竞赛的 **Python 3** 模板参考手册，涵盖从基础数据结构到高级计算几何的 **21 个主题章节**，附带洛谷 & LeetCode 题目链接。

---

## 版本历史

详见 **[CHANGELOG.md](./CHANGELOG.md)** 。

## 快速开始

核心文档即为仓库根目录下的 **[ACM-Templates-Py.md](./ACM-Templates-Py.md)**，直接在编辑器 / 浏览器中打开即可查阅和搜索。

```bash
git clone https://github.com/AlanAkillove/CQUE-ACM-Competition-Templates-Py.git
cd CQUE-ACM-Competition-Templates-Py
```

---

## 内容概览

| 章节 | 标题 | 主要内容 |
|:---:|------|----------|
| 1 | 常用数据结构 API | `list` / `dict` / `set` / `deque` / `heapq` / `itertools` 速查 |
| 2 | 常用内置库 | `math` / `bisect` / `sys` / `functools` / `string` / `random` |
| 3 | 字符串 | BF / KMP / Z 函数 / Manacher / 字符串哈希 / Trie / AC 自动机 / 后缀数组 |
| 4 | 排序 | 快排 / 归并 / 堆排 / Top-K / 逆序对 |
| 5 | 离散化 | 数组离散化 |
| 6 | 二分查找 | 整数二分 / 浮点二分 / 二分答案 / 多维二分 |
| 7 | 双指针 | 相向 / 同向 / 三指针 |
| 8 | 滑动窗口 | 定长 / 不定长 / 枚举型 / 分组型 |
| 9 | 前缀和与差分 | 一维 / 二维前缀和 & 差分 / 树上差分 |
| 10 | 区间问题 | 区间选点 / 最大不相交区间 / 区间分组 / 区间覆盖 / 区间合并 / 扫描线 / 区间交集 |
| 11 | 搜索 | DFS / BFS / 记忆化搜索 |
| 12 | 单调结构 | 单调栈 / 单调队列 |
| 13 | 数论 | 素数筛 / 约数 / 欧拉函数 / GCD & exgcd / 同余 / 乘法逆元 / CRT / exCRT / 数论分块 / 和式运算 |
| 14 | 组合数学 | 排列组合 / 容斥原理 / 卡特兰数 / 斯特林数 / 错排 / 隔板法 / 矩阵快速幂 |
| 15 | 位运算 | 基础位操作 / lowbit / 拆位贡献 / LogTrick / 枚举子集 / Gosper's Hack / 状压 DP / 避坑指南 |
| 16 | 数据结构 | 并查集 / 带权并查集 / 树状数组（3 种）/ 线段树（含 Lazy）/ ST 表 / 对顶堆 |
| 17 | 图论 | 存储方式 / 拓扑排序 / 最短路（Dijkstra / SPFA / Floyd）/ MST / Tarjan / 二分图 / 欧拉路径 / 2-SAT / 环计数 / 着色 / 随机游走 / 平面图 / 匹配 |
| 18 | 树上问题 | 树的直径 / 重心 / LCA / 树上差分 / 树形 DP / 换根 DP / 树链剖分简述 |
| 19 | 动态规划 | 线性 DP / 背包（7 种）/ 区间 DP / 树形 & 状压 / 数位 DP / 概率 & 期望 DP / DP 优化（单调队列 / 斜率 / 四边形不等式）|
| 20 | 博弈论 | Bash / Nim & Anti-Nim / Staircase Nim / NimK / Wythoff / Fibonacci / SG 函数 / 树上删边 |
| 21 | 计算几何 | Point 类 / 线段相交 / 多边形 / 凸包 & 旋转卡壳 / 半平面交 / 最小圆覆盖 / 最近点对 |

---

## 文档统计

| 指标 | 数值 |
|------|------|
| 总行数 | 8,600+ |
| 章节数 | 21 |
| 洛谷 / LeetCode 题目链接 | 160+ |
| Python 代码片段 | 220+ |

---

## 项目结构

```
CQUE-ACM-Competition-Templates-Py/
├── ACM-Templates-Py.md   ← 核心模板文档（主要维护目标）
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md       ← 贡献指南
├── LICENSE               ← MIT
├── .gitignore
├── pyproject.toml
├── src/                  ← 模板代码的 Python 实现（用于验证正确性）
│   └── acm_templates/
└── tests/                ← 单元测试（用于验证模板正确性）
```

---

## 使用方式

### 1. 直接查阅（推荐）

打开 `ACM-Templates-Py.md`，按章节查找所需算法模板，复制代码到解题文件中使用。

### 2. 命令行搜索

```bash
# 搜索所有包含 "Dijkstra" 的行
grep -n "Dijkstra" ACM-Templates-Py.md

# 列出所有章节
grep -n "^# " ACM-Templates-Py.md
```

### 3. 验证模板正确性

```bash
pip install pytest

# 运行全部测试
pytest tests/

# 运行特定模块测试
pytest tests/test_string/
```

---

## 贡献

请参阅 **[CONTRIBUTING.md](./CONTRIBUTING.md)** 了解贡献流程、模板编写规范和代码风格要求。

---

## 许可与声明

本模板库（文档、模板代码与测试）采用 [MIT License](./LICENSE) 开源，支持二次创作与修改，所有个人与组织均可自由使用。

**学校标识元素声明**：本仓库不包含学校标识素材；如你在二次创作中使用了重庆第二师范学院的校徽、校名、校训等学校标识元素，其版权归重庆第二师范学院所有，不在本模板开源许可的授权范围内，使用时请遵守学校相关规定。

---

<div align="center">

**Made with ❤️ for CQUE-ACMers**

</div>
