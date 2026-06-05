# CQUE 算法竞赛模板 Python

> Made by Aki. 
>
> 最后更新时间：2026.4.26
>
> 受限于笔者水平，难免有误，如若发现问题请及时向笔者反馈。

[TOC]

# 1. 常用数据结构API

## 1.1 列表

### 1.1.1 列表初始化

（1）初始化固定长度列表

```python
n = 5
zeros = [0] * n  # [0,0,0,0,0]
```

（2）初始化二维列表（避免浅拷贝陷阱！）

```python
# 错误写法：所有行引用同一个列表！
# bad = [[0]*3]*3 → 修改bad[0][0]会影响所有行

# 正确写法：用列表推导式，每行独立
m, n = 3, 4  # m行n列
matrix = [[0]*n for _ in range(m)]  # 3行4列的全0矩阵
```

### 1.1.2 遍历列表

（1）同时遍历索引与元素（enumerate）

```python
nums = [10,20,30]
for idx, num in enumerate(nums):
    print(idx, num)  # 输出 0 10; 1 20; 2 30
```

（2）同时遍历多个列表（zip）

```python
a = [1,2,3]
b = ['a','b','c']
for num, char in zip(a, b):
    print(num, char)  # 1 a; 2 b; 3 c
```

### 1.1.3 类型转换

（1）int 转 list

```python
num = 123
nums = list(map(int, str(num))) # nums = [1, 2, 3]
```

（2）str 转 list

```python
s = 'abc'
chars = list(s)  # chars = ['a', 'b', 'c']
```

### 1.1.4 列表推导式

（1）展平矩阵

```
matrix = [[1,2,3],[4,5,6],[7,8,9]]
nums = [e for row in matrix for e in row]
```

（2）条件筛选

```python
nums = [1,2,3,4,5,6]
evens = [x for x in nums if x % 2 == 0] # [2,4,6]
```

### 1.1.5 切片

（1）反转列表

```python
nums = [1,2,3]
rev = nums[::-1]  # rev = [3,2,1]
```

（2）取子数组（左闭右开）

```python
nums = [0,1,2,3,4]
sub = nums[1:4]  # sub = [1,2,3]
```

（3）复制列表（浅拷贝）

```python
nums = [1,2,3]
copy = nums[:]  # 或 copy = nums.copy()
```

### 1.1.6 常用list方法

（1）尾部添加/弹出（模拟栈操作）

```python
stack = []
stack.append(1)  # 压栈: [1]
stack.append(2)  # [1,2]
top = stack.pop()  # 弹栈: top=2, stack=[1]
```

（2）按索引删除

```python
nums = [0, 1, 2, 3]
nums.pop(2) # nums = [0, 1, 3]
```

（3）按值删除

```
nums = [0, 1, 2, 3]
nums.remove(2) # nums = [0, 1, 3]
```

（4）合并列表

```python
a = [1,2]
b = [3,4]
a.extend(b)  # a = [1,2,3,4]
```

（5）查找元素位置

```python
nums = [10,20,30]
idx = nums.index(20)  # idx=1（元素不存在会报错，需先判断）
```

（6）统计元素出现次数

```python
nums = [1,2,2,3,3,3]
cnt = nums.count(2)  # cnt=2
```

### 1.1.7 排序与反转

（1）原地排序

```python
nums = [3,1,4,1,5]
nums.sort()  # 升序: [1,1,3,4,5]
nums.sort(reverse=True)  # 降序: [5,4,3,1,1]
```

（2）返回新列表排序

```python
nums = [3,1,4]
sorted_nums = sorted(nums)  # sorted_nums=[1,3,4]
```

（3）自定义排序

```python
# 按绝对值升序
nums = [-3,1,-2,4]
nums.sort(key=lambda x: abs(x))  # [1,-2,-3,4]

# 多关键字排序：先按第一个元素升序，再按第二个降序
pairs = [(2,3),(1,5),(1,2)]
pairs.sort(key=lambda x: (x[0], -x[1]))  # [(1,5),(1,2),(2,3)]
```

### 1.1.8 列表去重与统计

（1）去重

```python
nums = [1,2,2,3,1]
# 方法1：不保持顺序（简单快速）
unique = list(set(nums))  # 如 [1,2,3]（顺序可能变）

# 方法2：保持顺序（Python 3.7+ dict有序，推荐）
unique_ordered = list(dict.fromkeys(nums))  # [1,2,3]
```

（2）统计元素频率（collections.Counter）

```python
from collections import Counter
nums = [1,2,2,3,3,3]
cnt = Counter(nums)  # cnt类似字典: {1:1, 2:2, 3:3}
print(cnt[3])  # 3（获取3的出现次数）
# 快速获取前k高频元素
print(cnt.most_common(2))  # [(3,3), (2,2)]
```

## 1.2 字典

### 1.2.1 字典初始化
（1）普通初始化
```python
# 空字典
d = {}
# 带初始值
d = {'a': 1, 'b': 2}
```

（2）fromkeys初始化（所有key对应同一初始value）
```python
keys = ['a', 'b', 'c']
d = dict.fromkeys(keys, 0)  # d = {'a':0, 'b':0, 'c':0}
```

### 1.2.2 遍历字典
（1）遍历键
```python
d = {'a':1, 'b':2}
for key in d:  # 等价于 for key in d.keys()
    print(key)  # 输出 'a', 'b'
```

（2）遍历值
```python
for val in d.values():
    print(val)  # 输出 1, 2
```

（3）遍历键值对（items，竞赛最常用）
```python
for key, val in d.items():
    print(key, val)  # 输出 'a' 1; 'b' 2
```

### 1.2.3 常用dict方法
（1）get（安全获取值，避免KeyError）
```python
d = {'a':1}
val = d.get('a', 0)  # 存在则返回值，否则返回默认值0 → 1
val = d.get('b', 0)  # 'b'不存在 → 0
```

（2）pop（删除键并返回值）
```python
d = {'a':1, 'b':2}
val = d.pop('a')  # val=1, d变为{'b':2}
```

（3）update（合并字典，相同key覆盖）
```python
d1 = {'a':1, 'b':2}
d2 = {'b':3, 'c':4}
d1.update(d2)  # d1变为 {'a':1, 'b':3, 'c':4}
```

### 1.2.4 字典推导式
（1）快速构建字典
```python
# 列表元素为键，索引为值
chars = ['a', 'b', 'c']
d = {char: idx for idx, char in enumerate(chars)}  # {'a':0, 'b':1, 'c':2}
```

（2）字典键值反转（仅适用于value唯一）
```python
d = {'a':1, 'b':2}
rev_d = {v: k for k, v in d.items()}  # {1:'a', 2:'b'}
```

### 1.2.5 带默认值的字典
用于自动处理缺失键，避免频繁写 `if key not in d: d[key] = []` 等判断
```python
from collections import defaultdict

# 1. 统计频率（默认值为0）
cnt = defaultdict(int)
s = 'abac'
for c in s:
    cnt[c] += 1  # 无需判断c是否在cnt中 → cnt={'a':2, 'b':1, 'c':1}

# 2. 构建图的邻接表（默认值为list）
adj = defaultdict(list)
edges = [(0,1), (0,2), (1,2)]
for u, v in edges:
    adj[u].append(v)  # adj[0] = [1,2], adj[1] = [2]

# 3. 默认值为set（去重邻接表）
adj_set = defaultdict(set)
```

### 1.2.6 字典排序
（1）按key排序
```python
d = {'b':2, 'a':1, 'c':3}
sorted_by_key = sorted(d.items(), key=lambda x: x[0])  # [('a',1), ('b',2), ('c',3)]
```

（2）按value排序
```python
sorted_by_val = sorted(d.items(), key=lambda x: x[1])  # [('a',1), ('b',2), ('c',3)]
# 按value降序
sorted_by_val_desc = sorted(d.items(), key=lambda x: -x[1])
```

## 1.3 集合

### 1.3.1 集合初始化
（1）空集合（注意：不能用`{}`，那是空字典！）
```python
s = set()  # 空集合
```

（2）带初始值
```python
s = {1, 2, 3}  # {1,2,3}
```

（3）从列表转换（自动去重）
```python
nums = [1,2,2,3,3,3]
s = set(nums)  # {1,2,3}
```

### 1.3.2 遍历集合
```python
s = {1,2,3}
for num in s:
    print(num)  # 输出顺序不固定，集合无序
```

### 1.3.3 常用set方法
（1）添加元素
```python
s = {1,2}
s.add(3)  # s变为 {1,2,3}
```

（2）删除元素
```python
s = {1,2,3}
s.remove(2)  # 删除2，s变为 {1,3}（元素不存在会报错！）
s.discard(4)  # 删除4，不存在也不报错（更安全）
```

（3）随机弹出元素
```python
s = {1,2,3}
elem = s.pop()  # 随机弹出一个元素（集合无序，无固定顺序）
```

（4）清空集合
```python
s = {1,2,3}
s.clear()  # s变为空集合 set()
```

（5）判断元素存在（O(1)复杂度）
```python
s = {1,2,3}
if 2 in s:
    print("存在")  # 比列表的in快很多
```

### 1.3.4 集合运算
（1）交集（两个集合都有的元素）
```python
a = {1,2,3}
b = {2,3,4}
# 方法1：运算符 &
inter = a & b  # {2,3}
# 方法2：方法 intersection
inter = a.intersection(b)
```

（2）并集（两个集合所有元素，去重）
```python
# 方法1：运算符 |
union = a | b  # {1,2,3,4}
# 方法2：方法 union
union = a.union(b)
```

（3）差集（在a中但不在b中的元素）
```python
# 方法1：运算符 -
diff = a - b  # {1}
# 方法2：方法 difference
diff = a.difference(b)
```

（4）对称差集（在a或b中，但不同时在两者中）
```python
# 方法1：运算符 ^
sym_diff = a ^ b  # {1,4}
# 方法2：方法 symmetric_difference
sym_diff = a.symmetric_difference(b)
```

### 1.3.5 集合推导式
```python
# 快速构建集合
nums = [1,2,3,4,5]
s = {x for x in nums if x % 2 == 0}  # {2,4}
```

## 1.4 Deque

### 1.4.1 初始化
（1）导入模块并创建空deque
```python
from collections import deque
dq = deque()  # 空双端队列
```

（2）带初始值初始化
```python
dq = deque([1,2,3])  # deque([1,2,3])
```

### 1.4.2 常用deque方法
（1）右端添加/弹出
```python
dq = deque([1,2])
dq.append(3)   # 右端加: deque([1,2,3])
right = dq.pop()  # 右端弹: right=3, dq变为deque([1,2])
```

（2）左端添加/弹出
```python
dq = deque([2,3])
dq.appendleft(1)  # 左端加: deque([1,2,3])
left = dq.popleft()  # 左端弹: left=1, dq变为deque([2,3])
```

### 1.4.3 模拟队列与栈
（1）模拟队列（FIFO，用append+popleft）
```python
q = deque()
q.append(1)  # 入队: deque([1])
q.append(2)  # deque([1,2])
front = q.popleft()  # 出队: front=1, q=deque([2])（O(1)，比list.pop(0)快！）
```

（2）双端队列

自动维护**固定大小**的队列，超了自动丢最旧元素（滑动窗口专用）

```python
from collections import deque
dq = deque(maxlen=3)  # 最多存3个元素
dq.extend([1,2,3,4])  # 自动丢弃1 → dq = [2,3,4]
```

（3）模拟栈（LIFO，用append+pop）

```python
stack = deque()
stack.append(1)  # 压栈: deque([1])
stack.append(2)  # deque([1,2])
top = stack.pop()  # 弹栈: top=2, stack=deque([1])
```

### 1.4.4 其他实用方法
（1）批量添加元素
```python
dq = deque([1])
dq.extend([2,3])     # 右端批量加: deque([1,2,3])
dq.extendleft([0,-1])# 左端批量加（注意顺序是逆的！）: deque([-1,0,1,2,3])
```

（2）旋转操作
```python
dq = deque([1,2,3,4,5])
dq.rotate(2)   # 向右旋转2步: deque([4,5,1,2,3])
dq.rotate(-1)  # 向左旋转1步: deque([5,1,2,3,4])
```

（3）清空与计数
```python
dq = deque([1,2,2,3])
cnt = dq.count(2)  # 统计2的个数: 2
dq.clear()         # 清空: deque([])
```

---

## 1.5 Heapq

### 1.5.1 堆初始化
（1）导入模块并创建空堆
```python
import heapq
heap = []  # 用列表表示堆，初始为空
```

（2）从列表构建堆（heapify，O(n)复杂度，竞赛常用！）
```python
nums = [3,1,4,1,5]
heapq.heapify(nums)  # 原地将列表转为最小堆，nums变为[1,1,4,3,5]（堆结构）
```

### 1.5.2 常用堆操作（最小堆）
（1）heappush（添加元素，保持堆性质）
```python
heap = []
heapq.heappush(heap, 3)  # heap: [3]
heapq.heappush(heap, 1)  # heap: [1,3]（自动调整为最小堆）
heapq.heappush(heap, 4)  # heap: [1,3,4]
```

（2）heappop（弹出最小元素，保持堆性质）
```python
heap = [1,3,4]
min_elem = heapq.heappop(heap)  # min_elem=1，heap变为[3,4]
```

（3）heapreplace（弹出最小元素并推入新元素，比pop+push高效）
```python
heap = [1,3,4]
min_elem = heapq.heapreplace(heap, 2)  # min_elem=1，heap变为[2,3,4]
```

### 1.5.3 实现最大堆
```python
nums = [3,1,4,1,5]
# 方法：将元素取负数存入，弹出时再取负
max_heap = []
for num in nums:
    heapq.heappush(max_heap, -num)  # 存负数: [-5,-3,-4,-1,-1]（堆顶是-5，对应原数5）

max_elem = -heapq.heappop(max_heap)  # 弹出-5，取负得5
```

### 1.5.4 竞赛常用场景
（1）Top K 问题（求前K大/小元素）
```python
# 求前K大元素：用最小堆存前K大的元素，堆顶是第K大
nums = [3,1,4,1,5,9,2,6]
k = 3
heap = []
for num in nums:
    heapq.heappush(heap, num)
    if len(heap) > k:
        heapq.heappop(heap)  # 弹出最小的，保持堆大小为k
# 最终heap是[5,6,9]（顺序可能不同），即前3大元素
```

（2）优先队列（按优先级处理元素）
```python
# 元素格式：(priority, value)，heapq按priority从小到大排序
pq = []
heapq.heappush(pq, (2, '任务B'))
heapq.heappush(pq, (1, '任务A'))
heapq.heappush(pq, (3, '任务C'))
# 弹出顺序：任务A（优先级1）→ 任务B（2）→ 任务C（3）
while pq:
    priority, task = heapq.heappop(pq)
    print(task)
```

## 1.6 迭代器

慎用迭代器！！！尤其是需要对该迭代内部过程进行操作的时候。
无关剪枝优化或对迭代内部过程进行操作时可用于简化代码。

### 1.6.1 排列

```python
from itertools import permutations
arr = [1,2,3]
# 全排列 O(n!)
for p in permutations(arr):
    print(p)  # (1,2,3),(1,3,2)...
```

### 1.6.2 组合

```python
from itertools import combinations
# C(3,2) 选2个不重复组合
for c in combinations([1,2,3], 2):
    print(c)  # (1,2),(1,3),(2,3)
```

### 1.6.3 累加

```
from itertools import accumulate
a = [1,2,3,4]
pre_sum = list(accumulate(a))  # [1,3,6,10] 前缀和
```

### 1.6.4 累乘

```python
from itertools import prod
a = [2,3,4]
res = prod(a)  # 2*3*4 = 24
```

# 2 常用内置库

## 2.1 math

数学函数

### 2.1.1 常数
```python
import math
pi = math.pi  # 圆周率 3.1415926535...
e = math.e    # 自然对数底数 2.718281828...
```

### 2.1.2 取整函数
```python
x = 3.7
ceil_x = math.ceil(x)   # 向上取整 → 4
floor_x = math.floor(x) # 向下取整 → 3
trunc_x = math.trunc(x) # 截断整数部分 → 3
```

### 2.1.3 幂次与开方
```python
a = 2
b = 3
pow_ab = math.pow(a, b)  # a^b → 8.0（注意返回浮点数）
sqrt_x = math.sqrt(16)   # 平方根 → 4.0
```

### 2.1.4 对数函数
```python
x = 100
log_x = math.log(x)     # 自然对数 ln(x)
log2_x = math.log2(x)   # 以2为底 → 7.0（x=128时）
log10_x = math.log10(x) # 以10为底 → 2.0
```

### 2.1.5 最大公约数与最小公倍数
```python
a = 12
b = 18
gcd_ab = math.gcd(a, b) # 最大公约数 → 6（Python3.5+）
# lcm_ab = math.lcm(a, b) # 最小公倍数 → 36（Python3.9+，注意版本）
```

## 2.2 bisect

二分查找

### 2.2.1 查找位置
```python
import bisect
nums = [1,2,2,3,5]
# bisect_left：找第一个 >= target 的位置（下界）
pos1 = bisect.bisect_left(nums, 2)  # pos1=1
# bisect_right：找第一个 > target 的位置（上界）
pos2 = bisect.bisect_right(nums, 2) # pos2=3（元素2的个数为 pos2-pos1=2）
```

### 2.2.2 插入元素
```python
bisect.insort(nums, 4)  # 在有序数组中插入4，保持有序 → [1,2,2,3,4,5]
```

## 2.3 sys

输入输出

### 2.3.1 快速输入

比input()快很多，处理大量输入时必用

（1）逐行读取

```python
import sys
line = sys.stdin.readline().strip()  # 读取一行
# 读取多个整数
a, b = map(int, sys.stdin.readline().split())
```

（2）一次读完

比input()快很多，但是内存开销较高，胜在简洁

```python
import sys
data = sys.stdin.read().split() # 完整输入按空白符分割存放在列表中
ptr = 0 # 使用下标访问
n = int(data[ptr])
ptr += 1
nums = list(map(int, data[ptr:ptr+n])) 
ptr += n
```

（3）字节流输入

最快且最省空间的写法：

```python
data = sys.stdin.buffer.read()  # 一次性读取全部输入（字节流）
ptr = 0                          # 字节流读取指针

# 读取单个整数
def next_int():
    global ptr
    # 跳过所有空白字符（空格、换行、制表符等，ASCII <= 32）
    while ptr < length and data[ptr] <= 32:
        ptr += 1
    # 逐字节解析数字（ASCII 48-57 对应 '0'-'9'）
    num = 0
    while ptr < length and 48 <= data[ptr] <= 57:
        num = num * 10 + (data[ptr] - 48)  # 字节转整数
        ptr += 1
    return num

# 读取单个无空格字符串（单词）
def next_str():
    global ptr
    # 跳过所有空白字符（空格、换行、制表符）
    while ptr < length and data[ptr] <= 32:
        ptr += 1
    # 收集连续的非空白字节
    res = []
    while ptr < length and data[ptr] > 32:
        res.append(data[ptr])
        ptr += 1
    # 字节转字符串返回
    return bytes(res).decode()

# 读取一整行字符串
def next_line():
    global ptr
    res = []
    # 读取直到换行符 \n (ASCII 10)
    while ptr < length and data[ptr] != 10:
        # 跳过回车符 \r (Windows换行\r\n，避免字符串带\r)
        if data[ptr] != 13:
            res.append(data[ptr])
        ptr += 1
    # 跳过换行符本身
    if ptr < length:
        ptr += 1
    return bytes(res).decode()
```



### 2.3.2 修改递归深度

```python
# 防止递归过深爆栈（如DFS、递归DP）
sys.setrecursionlimit(1 << 25)  # 设置为约3300万，根据题目调整
```

### 2.3.3 快速输出

（1）简洁写法

缺少一些print()内置操作，且只能接受一个参数，但胜在简洁

```python
# 比print()快，大量输出时用
sys.stdout.write("Hello\n")  # 需手动加换行符
```

（2）更方便的写法

无缝替换print()，适配print()的一些操作

```python
def fast_print(*args, sep=' ', end='\n', file=sys.stdout):
    file.write(sep.join(map(str, args)) + end)
print = fast_print  # 替换默认 print
```

---

一步到位：

```python
import sys
input = lambda:sys.stdin.readline().strip()
write = lambda x:sys.stdout.write(str(x)+'\n')
```

## 2.4 functools

### 2.4.1 lru_cache

记忆化搜索

```python
from functools import lru_cache
# 装饰器，自动缓存函数返回值，递归DP常用
@lru_cache(maxsize=None)  # maxsize=None表示不限制缓存大小
def fib(n):
    if n <= 1:
        return n
    return fib(n-1) + fib(n-2)
print(fib(50))  # 快速计算，不会重复递归
```

### 2.4.2 cmp_to_key

自定义比较函数

```python
from functools import cmp_to_key
# Python3中sort的key不能直接用比较函数，需用cmp_to_key转换
def compare(a, b):
    # 自定义比较：按a+b和b+a的大小排序（如最大数问题）
    if a + b > b + a:
        return -1  # a应在b前面
    else:
        return 1
arr = ["3", "30", "34", "5", "9"]
arr.sort(key=cmp_to_key(compare))  # 排序后为["9","5","34","3","30"]
```

## 2.5 string

字符常量

### 2.5.1 常用字符集
```python
import string
lower = string.ascii_lowercase  # 小写字母 'abcdefghijklmnopqrstuvwxyz'
upper = string.ascii_uppercase  # 大写字母 'ABCDEFGHIJKLMNOPQRSTUVWXYZ'
digits = string.digits          # 数字 '0123456789'
letters = string.ascii_letters  # 大小写字母总和
```

# 3 字符串

## 3.1 BF算法

**Brute Force** 暴力匹配

```python
def bf(main: str, pattern: str) -> int:
    """
    暴力匹配算法：在主串中查找子串第一次出现的起始索引,时间复杂度O(n^2)
    :param main: 主字符串
    :param pattern: 模式串
    :return: 找到返回起始索引，未找到返回 -1
    """
    m_len, s_len = len(main), len(pattern)
    for i in range(m_len - s_len + 1):
        j = 0
        while j < s_len and main[i + j] == pattern[j]:
            j += 1
        if j == s_len: return i
    return -1
```

## 3.2 KMP算法

```python
def KMP(main: str, pattern: str) -> int:
    """
    KMP算法：在主串中查找子串第一次出现的起始索引，时间复杂度O(n)
    :param pattern: 模式串
    :param main: 主串
    :return: 模式串在主串中最小匹配索引，若为 -1 说明匹配失败
    """
    n, m = len(pattern),  len(main)
    if n == 0: return 0 if m >= 0 else -1
    s = pattern + '#' + main  
    pi = [0 for _ in range(n+m+1)]  
    for i in range(1, n+m+1): 
        l = pi[i-1] 
        while l != 0 and s[i] != s[l]: 
            l = pi[l-1]
        if s[i] == s[l]:
            pi[i] = l + 1 
            if pi[i] == n: 
                return i - n * 2 
    return -1
```

## 3.3 Z函数

函数 $z[i]$ 表示 $s$ 和 $s[i:]$ 的最长公共前缀（LCP）的长度，特别定义 $z[0]=0$ ，即
$$
z[i]=len(LCP(s,s[i:]))
$$
例如：s = "abacaba" 的 z 数组为 $[0,0,1,0,3,0,1]$ 。

```python
def z_func(s: str) -> list[int]:
    """
    计算字符串的Z数组：Z[i] = s 与 s[i:] 的最长公共前缀长度
    :param s: 输入字符串
    :return: Z数组（长度=输入字符串长度）
    """
    n = len(s)
    if n == 0: return []
    Z = [0] * n
    l, r = 0, 0
    for i in range(1, n):
        if i <= r: Z[i] = min(r - i + 1, Z[i - l])
        while i + Z[i] < n and s[Z[i]] == s[i + Z[i]]:
            Z[i] += 1
        if i + Z[i] - 1 > r: l, r = i, i + Z[i] - 1
    return Z
```

## 3.4 Manacher算法

线性时间 $O(n)$ 求解**字符串最长回文子串长度 + 位置**，自动处理奇偶长度回文

```python
def manacher(s: str) -> int:
    """
    Manacher算法 求最长回文子串长度
    """
    t = '#' + '#'.join(s) + '#'
    n = len(t)
    p = [0] * n
    mx, mid = 0, 0
    ans = 0
    for i in range(1, n):
        if i < mx: p[i] = min(mx - i, p[2 * mid - i])
        while i + p[i] + 1 < n and t[i + p[i] + 1] == t[i - p[i] - 1]:
            p[i] += 1
        if i + p[i] > mx: mx, mid = i + p[i], i
        ans = max(ans, p[i])
    return ans
```

## 3.5 字符串哈希

多项式滚动哈希，**O (1) 离线查询任意子串哈希**，字符串匹配、回文二分、子串判重万能算法。

### 3.5.1 单模数哈希

存在极小哈希碰撞概率，代码最短、运行速度最快。

```python
BASE = 131
MOD = 1 << 64

def string_hash(s: str) -> tuple[list[int], list[int], callable]:
    """
    单模数滚动哈希：预处理字符串，O(1)查询任意子串哈希值
    :param s: 输入字符串
    :return: 前缀哈希数组h, 幂次数组p, 子串哈希查询函数get(l, r)（1下标）
    """
    n = len(s)
    h = [0] * (n + 1)
    p = [1] * (n + 1)
    for i in range(n):
        h[i+1] = h[i] * BASE + ord(s[i])
        p[i+1] = p[i] * BASE
    def get(l: int, r: int) -> int:
        """
        查询子串 s[l-1 ... r-1] 的哈希值（1下标转0下标）
        :param l: 子串左端点
        :param r: 子串右端点
        :return: 子串哈希值
        """
        return h[r] - h[l-1] * p[r - l + 1]
    return h, p, get
```

### 3.5.2 双模数哈希

哈希碰撞概率 ≈ 10−18，几乎可以忽略。

```python
BASE1 = 131
MOD1 = 998244353
BASE2 = 13331
MOD2 = 1000000007

def double_hash(s: str) -> tuple[list[int], list[int], list[int], list[int], callable]:
    """
    双模数滚动哈希：两组独立哈希组合，杜绝哈希碰撞，竞赛安全首选
    :param s: 输入字符串
    :return: 哈希数组h1/h2, 幂次数组p1/p2, 子串双哈希查询函数get(l, r)（1下标）
    """
    n = len(s)
    h1 = [0]*(n+1)
    p1 = [1]*(n+1)
    h2 = [0]*(n+1)
    p2 = [1]*(n+1)

    for i in range(n):
        h1[i+1] = (h1[i] * BASE1 + ord(s[i])) % MOD1
        p1[i+1] = (p1[i] * BASE1) % MOD1
        h2[i+1] = (h2[i] * BASE2 + ord(s[i])) % MOD2
        p2[i+1] = (p2[i] * BASE2) % MOD2

    def get(l: int, r: int) -> tuple[int, int]:
        """
        查询子串双哈希值，两组值均相等则判定子串相同
        :param l: 子串左端点
        :param r: 子串右端点
        :return: (第一组哈希值, 第二组哈希值)
        """
        hash_a = (h1[r] - h1[l-1] * p1[r-l+1]) % MOD1
        hash_b = (h2[r] - h2[l-1] * p2[r-l+1]) % MOD2
        return (hash_a, hash_b)
    
    return h1, h2, p1, p2, get
```

### 3.5.3 应用场景
所有场景均沿用上述单/双哈希模板，统一使用 **1下标区间查询**。

（1）判断两个子串是否相同
单哈希：
```python
s = "abacaba"
h, p, get = string_hash(s)
# 查询子串[1,3]和[5,7]（均为"aba"）
hash1 = get(1, 3)
hash2 = get(5, 7)
if hash1 == hash2: print("两个子串相同")
else: print("两个子串不同")
```

双哈希：
```python
s = "abacaba"
h1, h2, p1, p2, get = double_hash(s)
# 必须两组哈希值均相等，才判定相同
hash1 = get(1, 3)
hash2 = get(5, 7)
if hash1 == hash2: print("两个子串相同")
else: print("两个子串不同")
```

（2）字符串模式匹配
单哈希：
```python
main_str = "ababacaba"  # 主串
pat_str = "aba"         # 模式串
# 预处理主串和模式串
hm, pm, get_m = string_hash(main_str)
hp, pp, get_p = string_hash(pat_str)

pat_len = len(pat_str)
main_len = len(main_str)
target = get_p(1, pat_len)  # 模式串哈希值

# 滑动窗口匹配（1下标遍历）
for i in range(1, main_len - pat_len + 2):
    current = get_m(i, i + pat_len - 1)
    if current == target:
        print(f"匹配成功，起始下标（0-based）：{i-1}")
        break
```

双哈希：
```python
main_str = "ababacaba"
pat_str = "aba"
# 预处理双哈希
_, _, _, _, get_m = double_hash(main_str)
_, _, _, _, get_p = double_hash(pat_str)

pat_len = len(pat_str)
main_len = len(main_str)
target = get_p(1, pat_len)

for i in range(1, main_len - pat_len + 2):
    current = get_m(i, i + pat_len - 1)
    if current == target:
        print(f"匹配成功，起始下标（0-based）：{i-1}")
        break
```

（3）统计本质不同子串个数
单哈希：
```python
s = "aaaaa"
h, p, get = string_hash(s)
n = len(s)
unique_hashes = set()  # 用集合去重

# 枚举所有子串（1下标）
for l in range(1, n + 1):
    for r in range(l, n + 1):
        unique_hashes.add(get(l, r))

print("本质不同子串个数：", len(unique_hashes))  # 输出5（a,aa,aaa,aaaa,aaaaa）
```

双哈希：
```python
s = "aaaaa"
_, _, _, _, get = double_hash(s)
n = len(s)
unique_hashes = set()

for l in range(1, n + 1):
    for r in range(l, n + 1):
        unique_hashes.add(get(l, r))  # 存储双哈希元组，杜绝碰撞

print("本质不同子串个数：", len(unique_hashes))
```

（4）判断循环同构字符串
单哈希：
```python
s1 = "abc"  # 原串
s2 = "bca"  # 待判断串（循环同构）
t = s1 + s1
ht, pt, get_t = string_hash(t)
hs, ps, get_s = string_hash(s2)

n = len(s1)
target = get_s(1, n)  # 待判断串的哈希值

for i in range(1, n + 1):
    if get_t(i, i + n - 1) == target:
        print("两字符串是循环同构")
        break
	else: print("两字符串不是循环同构")
```

双哈希：
```python
s1 = "abc"
s2 = "bca"
t = s1 + s1
_, _, _, _, get_t = double_hash(t)
_, _, _, _, get_s = double_hash(s2)

n = len(s1)
target = get_s(1, n)

for i in range(1, n + 1):
    if get_t(i, i + n - 1) == target:
        print("两字符串是循环同构")
        break
	else: print("两字符串不是循环同构")
```

## 3.6 字典树
又称**Trie/前缀树**，高效存储字符串集合，支持**快速插入、查询单词、查询前缀**，时间复杂度 $O(字符串长度)$，适用于前缀统计、字符串去重、关键词检索。
```python
class TrieNode:
    """字典树节点"""
    def __init__(self):
        self.children = dict()  # 子节点：{字符: 子节点}
        self.is_end = False    # 标记是否为单词结尾

class Trie:
    def __init__(self):
        self.root = TrieNode()  # 根节点

    def insert(self, word: str) -> None:
        """
        向字典树中插入一个字符串
        :param word: 待插入的字符串
        :return: 无返回值
        """
        node = self.root
        for c in word:
            if c not in node.children:
                node.children[c] = TrieNode()
            node = node.children[c]
        node.is_end = True  # 标记单词结束

    def search(self, word: str) -> bool:
        """
        查询字典树中是否存在完整字符串
        :param word: 待查询的字符串
        :return: 存在返回True，不存在返回False
        """
        node = self.root
        for c in word:
            if c not in node.children:
                return False
            node = node.children[c]
        return node.is_end

    def starts_with(self, prefix: str) -> bool:
        """
        查询字典树中是否有以prefix为前缀的字符串
        :param prefix: 待查询的前缀
        :return: 存在返回True，不存在返回False
        """
        node = self.root
        for c in prefix:
            if c not in node.children:
                return False
            node = node.children[c]
        return True
```

## 3.7 AC自动机
Aho-Corasick，**多模式串匹配算法**（Trie + KMP 结合），一次性预处理所有模式串，**线性时间**匹配文本中所有模式串，竞赛高频用于**多关键词检索、敏感词过滤**。
```python
from collections import deque

class ACNode:
    """AC自动机节点"""
    def __init__(self):
        self.children = dict()    # 子节点
        self.fail = None          # 失配指针
        self.count = 0            # 以当前节点结尾的模式串数量

class ACAutomaton:
    def __init__(self):
        self.root = ACNode()

    def insert(self, pattern: str) -> None:
        """
        向AC自动机中插入一个模式串
        :param pattern: 待插入的模式串
        :return: 无返回值
        """
        node = self.root
        for c in pattern:
            if c not in node.children:
                node.children[c] = ACNode()
            node = node.children[c]
        node.count += 1  # 模式串结尾计数+1

    def build(self) -> None:
        """
        构建AC自动机的失配指针（BFS实现）
        :return: 无返回值
        """
        q = deque()
        self.root.fail = None
        # 初始化根节点的子节点
        for child in self.root.children.values():
            child.fail = self.root
            q.append(child)

        # BFS遍历构建fail指针
        while q:
            cur_node = q.popleft()
            for c, child in cur_node.children.items():
                # 查找当前节点的失配节点
                fail_node = cur_node.fail
                while fail_node and c not in fail_node.children:
                    fail_node = fail_node.fail
                # 设置子节点的失配指针
                child.fail = fail_node.children[c] if fail_node else self.root
                # 累加失配节点的计数
                child.count += child.fail.count
                q.append(child)

    def query(self, text: str) -> int:
        """
        查询文本中所有模式串的出现总次数
        :param text: 待匹配的文本字符串
        :return: 模式串总匹配次数
        """
        node = self.root
        res = 0
        for c in text:
            # 失配跳转
            while node and c not in node.children:
                node = node.fail
            node = node.children[c] if node else self.root
            res += node.count
        return res
```

## 3.8 后缀数组
### 3.8.1 核心概念
后缀数组（SA）是算法竞赛中处理**字符串子串问题**的核心工具，可线性/线性对数时间解决子串排序、LCP、最长重复子串等问题。
- **SA数组**：`sa[i]` 表示**排名为i的后缀的起始下标**（0-based）
- **Rank数组**：`rk[i]` 表示**起始下标为i的后缀的排名**（0-based）
- **Height数组**：`height[i]` 表示`sa[i]`与`sa[i-1]`的**最长公共前缀（LCP）长度**（特殊定义`height[0]=0`）

### 3.8.2 倍增法构建后缀数组
倍增法时间复杂度 $O(n\log n)$ 。
```python
def build_sa(s: str) -> tuple[list[int], list[int], list[int]]:
    """
    倍增法构建后缀数组：同时生成SA、Rank、Height数组
    :param s: 输入字符串（0-based）
    :return: (sa, rk, height)
             sa: 后缀数组，sa[i] = 排名i的后缀起始下标
             rk: 名次数组，rk[i] = 起始下标i的后缀排名
             height: 最长公共前缀数组，height[i] = sa[i]与sa[i-1]的LCP长度
    """
    n = len(s)
    sa = [0] * n  # 后缀数组
    rk = [0] * n  # 名次数组
    height = [0] * n  # 高度数组

    # 初始化：按单个字符排序
    for i in range(n):
        sa[i] = i
        rk[i] = ord(s[i])

    # 倍增：k表示当前排序的长度，逐步翻倍
    k = 1
    while k < n:
        # 排序规则：先按前k位(rk)，再按后k位(rk[i+k])
        sa.sort(key=lambda x: (rk[x], rk[x + k] if x + k < n else -1))
        
        # 重新计算排名rk
        tmp = [0] * n
        p = 0  # 新排名
        for i in range(n):
            if i > 0 and (rk[sa[i]] != rk[sa[i-1]] or (sa[i]+k < n and sa[i-1]+k < n and rk[sa[i]+k] != rk[sa[i-1]+k])):
                p += 1
            tmp[sa[i]] = p
        rk = tmp
        if rk[sa[-1]] == n - 1:  # 排名已完全唯一，提前终止
            break
        k *= 2

    # 计算Height数组（经典递推法）
    k = 0
    for i in range(n):
        if rk[i] == 0:  # 排名0的后缀无前置，height[0]=0
            continue
        j = sa[rk[i] - 1]  # 排名i-1的后缀起始下标
        # 跳过已匹配的部分
        while i + k < n and j + k < n and s[i + k] == s[j + k]:
            k += 1
        height[rk[i]] = k
        if k > 0:  # 递推优化：k至少减1
            k -= 1
    return sa, rk, height
```

关键使用规则：

1. 调用函数后直接获取三个核心数组：`sa, rk, height = build_sa(s)`
2. 子串对比：通过`rk`数组快速判断两个子串的字典序大小（`rk[i] < rk[j]` → 起始下标为i的子串更小）
3. 最长公共前缀（LCP）：任意两个后缀`i`和`j`的LCP = `height[min(rk[i],rk[j])+1 ... max(rk[i],rk[j])]`的最小值（需结合ST表预处理）

### 3.8.3 应用场景
（1）查询字符串的字典序排名

判断指定起始下标的子串在所有后缀中的字典序位置
```python
s = "abacaba"
sa, rk, _ = build_sa(s)
# 查询起始下标为0的子串（"abacaba"）的排名
target_idx = 0
print(f"子串起始下标{target_idx}的字典序排名：{rk[target_idx]}")

# 查询排名为3的后缀对应的子串
target_rank = 3
print(f"排名{target_rank}的后缀起始下标：{sa[target_rank]}，子串：{s[sa[target_rank]:]}")
```

（2）求字符串的最长重复子串

最长重复子串 = `height`数组中的**最大值**（对应两个相同后缀的最长公共前缀）
```python
s = "ababacababa"
sa, rk, height = build_sa(s)
max_len = max(height)  # 最长重复子串长度
# 找到对应排名的后缀，截取子串
max_rank = height.index(max_len)
start_idx = sa[max_rank]
longest_sub = s[start_idx: start_idx + max_len]
print(f"最长重复子串：{longest_sub}，长度：{max_len}")
```

（3）统计本质不同子串个数

本质不同子串数 = 总子串数 - 所有`height`数组的和
总子串数 = $n*(n+1)/2$（n为字符串长度）
```python
s = "aaaaa"
n = len(s)
sa, rk, height = build_sa(s)
total_sub = n * (n + 1) // 2  # 总子串数
sum_height = sum(height)     # 所有重复子串的长度和
unique_sub = total_sub - sum_height
print(f"本质不同子串个数：{unique_sub}")  # 输出5（a,aa,aaa,aaaa,aaaaa）
```

（4）查询两个后缀的最长公共前缀（LCP）

需结合 **ST表** 预处理`height`数组（实现O(1)区间最小值查询），以下为基础查询逻辑：
```python
import math

def build_st(height: list[int]) -> tuple[list[list[int]], list[int]]:
    """构建ST表，用于查询区间最小值"""
    n = len(height)
    k = math.floor(math.log2(n)) if n > 0 else 0
    st = [[0]*n for _ in range(k+1)]
    log_table = [0]*(n+1)  # 预处理log2值，加速查询
    for i in range(n):
        st[0][i] = height[i]
    for i in range(1, n+1):
        log_table[i] = log_table[i//2] + 1 if (i & (i-1)) == 0 else log_table[i-1]
    for j in range(1, k+1):
        for i in range(n - (1 << j) + 1):
            st[j][i] = min(st[j-1][i], st[j-1][i + (1 << (j-1))])
    return st, log_table

def query_lcp(st: list[list[int]], log_table: list[int], l: int, r: int) -> int:
    """查询区间[l,r]的最小值（LCP）"""
    if l > r: return 0
    length = r - l + 1
    k = log_table[length]
    return min(st[k][l], st[k][r - (1 << k) + 1])

# 主流程
s = "abacaba"
sa, rk, height = build_sa(s)
st, log_table = build_st(height)

# 查询后缀i=0和后缀j=5的LCP
i, j = 0, 5
l = min(rk[i], rk[j]) + 1
r = max(rk[i], rk[j])
lcp_len = query_lcp(st, log_table, l, r)
print(f"后缀{i}和{j}的最长公共前缀长度：{lcp_len}，子串：{s[i:i+lcp_len]}")
```

# 4 排序
## 4.1 内置排序函数

算法竞赛核心基础，Python内置排序为Timsort（归并+插入混合优化），效率最优，优先使用；手写排序用于原理理解与特定场景适配。

使用详见见 **1.1.7、1.2.6、2.4.2**

## 4.2 快速排序

分治思想，平均时间复杂度**O(nlogn)**，最坏O(n²)，不稳定排序，原地排序空间复杂度O(logn)。
```python
def quick_sort(nums: list[int], l: int, r: int) -> None:
    """
    快速排序（原地分区）
    :param nums: 待排序数组
    :param l: 排序左边界
    :param r: 排序右边界
    :return: 无返回值，原地修改数组
    """
    if l >= r:
        return
    # 基准值选中间，避免有序数组触发最坏情况
    pivot = nums[(l + r) // 2]
    i, j = l, r
    while i <= j:
        while nums[i] < pivot: i += 1
        while nums[j] > pivot: j -= 1
        if i <= j:
            nums[i], nums[j] = nums[j], nums[i]
            i += 1
            j -= 1
    quick_sort(nums, l, j)
    quick_sort(nums, i, r)

# 使用示例
nums = [3,1,4,1,5]
quick_sort(nums, 0, len(nums)-1)
```

## 4.3 归并排序
分治思想，时间复杂度**O(nlogn)**，稳定排序，空间复杂度O(n)，可同步统计逆序对。
```python
def merge_sort(nums: list[int], l: int, r: int) -> None:
    """
    归并排序
    :param nums: 待排序数组
    :param l: 排序左边界
    :param r: 排序右边界
    :return: 无返回值，原地修改数组
    """
    if l >= r:
        return
    mid = (l + r) // 2
    merge_sort(nums, l, mid)
    merge_sort(nums, mid+1, r)
    # 合并两个有序区间
    tmp, i, j = [], l, mid+1
    while i <= mid and j <= r:
        if nums[i] <= nums[j]:
            tmp.append(nums[i])
            i += 1
        else:
            tmp.append(nums[j])
            j += 1
    tmp.extend(nums[i:mid+1])
    tmp.extend(nums[j:r+1])
    nums[l:r+1] = tmp

# 使用示例
nums = [3,1,4,1,5]
merge_sort(nums, 0, len(nums)-1)
```

## 4.4 堆排序
基于完全二叉树的选择排序，时间复杂度**O(nlogn)**，不稳定排序，原地排序空间复杂度O(1)。
```python
import heapq
def heap_sort_heapq(nums: list[int]) -> list[int]:
    """
    使用heapq最小堆实现升序堆排序
    :param nums: 待排序数组
    :return: 排序后的新数组（升序）
    """
    heap = []
    # 1. 将所有元素推入最小堆
    for num in nums:
        heapq.heappush(heap, num)
    # 2. 依次弹出堆顶元素（最小元素），组成升序数组
    sorted_nums = []
    while heap:
        sorted_nums.append(heapq.heappop(heap))
    return sorted_nums

# 使用示例
nums = [3,1,4,1,5]
sorted_nums = heap_sort_heapq(nums)
print(sorted_nums)  # 输出 [1,1,3,4,5]
```

## 4.5 排序经典问题
### 4.5.1 Top-K问题
求数组中第K大/小的元素，或前K大/小的元素。

#### （1）快速选择算法
平均时间复杂度**O(n)**，原地修改，Top-K问题最优解。
```python
def quick_select(nums: list[int], l: int, r: int, k: int) -> int:
    """
    快速选择：求数组中第k小的元素（k从0开始）
    :param nums: 目标数组
    :param l: 左边界
    :param r: 右边界
    :param k: 目标排名（0-based）
    :return: 第k小的元素
    """
    if l == r:
        return nums[l]
    pivot = nums[(l + r) // 2]
    i, j = l, r
    while i <= j:
        while nums[i] < pivot: i += 1
        while nums[j] > pivot: j -= 1
        if i <= j:
            nums[i], nums[j] = nums[j], nums[i]
            i += 1
            j -= 1
    if k <= j:
        return quick_select(nums, l, j, k)
    elif k >= i:
        return quick_select(nums, i, r, k)
    return nums[k]

# 示例：求第3大的元素（等价于第len(nums)-3小）
nums = [3,2,1,5,6,4]
k = 2  # 第3大，0-based
print(quick_select(nums, 0, len(nums)-1, len(nums)-1 - k))
```

#### （2）堆排序解法
时间复杂度**O(nlogk)**，不修改原数组，适合海量数据处理。
```python
import heapq

def top_k_heap(nums: list[int], k: int) -> list[int]:
    """
    堆解法：求数组前k大的元素
    :param nums: 目标数组
    :param k: 前k大
    :return: 前k大的元素列表
    """
    heap = []
    for num in nums:
        heapq.heappush(heap, num)
        if len(heap) > k:
            heapq.heappop(heap)
    return heap

# 示例
nums = [3,2,1,5,6,4]
k = 2
print(top_k_heap(nums, k))  # 输出[5,6]
```

### 4.5.2 逆序对问题
逆序对定义：数组中满足 `i<j 且 nums[i]>nums[j]` 的数对。

#### （1）归并排序解法
时间复杂度**O(nlogn)**，排序同步统计逆序对，经典通用解法。
```python
def count_reverse_pairs_merge(nums: list[int], l: int, r: int) -> int:
    """
    归并排序统计逆序对数量
    :param nums: 目标数组
    :param l: 左边界
    :param r: 右边界
    :return: 区间[l,r]内的逆序对总数
    """
    if l >= r:
        return 0
    mid = (l + r) // 2
    res = count_reverse_pairs_merge(nums, l, mid) + count_reverse_pairs_merge(nums, mid+1, r)
    # 合并区间并统计逆序对
    tmp, i, j = [], l, mid+1
    while i <= mid and j <= r:
        if nums[i] <= nums[j]:
            tmp.append(nums[i])
            i += 1
        else:
            tmp.append(nums[j])
            j += 1
            res += mid - i + 1  # 核心：统计当前逆序对数量
    tmp.extend(nums[i:mid+1])
    tmp.extend(nums[j:r+1])
    nums[l:r+1] = tmp
    return res

# 示例
nums = [7,5,6,4]
print(count_reverse_pairs_merge(nums, 0, len(nums)-1))  # 输出5
```

#### （2）树状数组解法
时间复杂度**O(nlogn)**，需离散化处理，适合数值范围大的数组。
```python
class FenwickTree:
    def __init__(self, size: int):
        self.n = size
        self.tree = [0]*(self.n + 1)
    
    def update(self, idx: int, delta: int = 1) -> None:
        while idx <= self.n:
            self.tree[idx] += delta
            idx += idx & -idx
    
    def query(self, idx: int) -> int:
        res = 0
        while idx > 0:
            res += self.tree[idx]
            idx -= idx & -idx
        return res

def count_reverse_pairs_fenwick(nums: list[int]) -> int:
    """树状数组统计逆序对数量"""
    # 离散化处理大数值
    sorted_nums = sorted(list(set(nums)))
    rank = {v:i+1 for i, v in enumerate(sorted_nums)}  # 树状数组1-based
    ft = FenwickTree(len(sorted_nums))
    res = 0
    # 从后往前遍历统计
    for num in reversed(nums):
        r = rank[num]
        res += ft.query(r - 1)
        ft.update(r)
    return res

# 示例
nums = [7,5,6,4]
print(count_reverse_pairs_fenwick(nums))  # 输出5
```

#### （3）线段树解法
时间复杂度**O(nlogn)**，支持动态更新，适合复杂区间查询扩展场景。
```python
class SegmentTree:
    def __init__(self, size: int):
        self.n = size
        self.tree = [0]*(4 * self.n)
    
    def update(self, node: int, l: int, r: int, idx: int) -> None:
        if l == r:
            self.tree[node] += 1
            return
        mid = (l + r) // 2
        if idx <= mid:
            self.update(2*node, l, mid, idx)
        else:
            self.update(2*node+1, mid+1, r, idx)
        self.tree[node] = self.tree[2*node] + self.tree[2*node+1]
    
    def query(self, node: int, l: int, r: int, ql: int, qr: int) -> int:
        if qr < l or ql > r:
            return 0
        if ql <= l and r <= qr:
            return self.tree[node]
        mid = (l + r) // 2
        return self.query(2*node, l, mid, ql, qr) + self.query(2*node+1, mid+1, r, ql, qr)

def count_reverse_pairs_segment(nums: list[int]) -> int:
    """线段树统计逆序对数量"""
    # 离散化
    sorted_nums = sorted(list(set(nums)))
    rank = {v:i+1 for i, v in enumerate(sorted_nums)}
    n = len(sorted_nums)
    st = SegmentTree(n)
    res = 0
    for num in reversed(nums):
        r = rank[num]
        res += st.query(1, 1, n, 1, r-1)
        st.update(1, 1, n, r)
    return res

# 示例
nums = [7,5,6,4]
print(count_reverse_pairs_segment(nums))  # 输出5
```

# 5 离散化

离散化是**值域压缩映射**算法，专门解决「数值范围极大，但有效数值稀疏」的竞赛场景。

**核心目标**：将大数值映射到**连续、紧凑的整数区间**，同时严格保留原数值的**大小关系**。

```python
nums = [1,10,1000,100000,10000000,100000000]
sorted_unique = sorted(list(set(nums)))  # 1. 排序去重，建立有序基准
rank= {v: i+1 for i, v in enumerate(sorted_unique)}  # 2. 建立数值→排名的映射（1下标） 
discretized = [rank[v] for v in nums]  # 3. 生成离散化后的数组
# discretized = [1, 2, 3, 4, 5, 6]
```

# 6 二分查找
## 6.1 整数二分
（1）找【第一个 ≥ x】的元素

```python
pos = bisect.bisect_left(a, 3)
```

（2）找【第一个 > x】的元素

```python
pos = bisect.bisect_right(a, 3)
```

（3）找【最后一个 ≤ x】的元素

```python
pos = bisect.bisect_right(a, 3) - 1
```

（4）找【最后一个 < x】的元素

```python
pos = bisect.bisect_left(a, 3) - 1
```

（5）找【与 x 最接近】的元素

```python
pos = bisect.bisect_left(a, x)
min_val = float('inf')  # 无穷大
# 比较右边（第一个≥x）
if pos < n: min_val = min(min_val, abs(a[pos]-x))
# 比较左边（最后一个<x）
if pos > 0: min_val = min(min_val, abs(a[pos-1]-x))
```

## 6.2 浮点二分
精度控制通用模板，适用于实数域最值/求解
```python
eps = 1e-8  # 精度(根据题目给出精度确定，通常比给出精度更高即可)
def float_binary_search(l: float, r: float, check) -> float:
    while r - l > eps:  
        mid = (l + r) / 2
        if check(mid): l = mid
        else: r = mid
    return l
```

---

## 6.3 二分答案
**模板一：求最大可行值（最大化最小值，可行时收缩左边界）**

```python
def max_feasible(l, r):
    while l < r:
        mid = (l + r + 1) // 2   # 上取整
        if check(mid):
            l = mid     # mid 可行，尝试更大
        else:
            r = mid - 1
    return l            # 最终 l 是满足条件的最大值
```

**模板二：求最小可行值（最小化最大值，可行时收缩右边界）**

```python
def min_feasible(l, r):
    while l < r:
        mid = (l + r) // 2  # 下取整
        if check(mid):
            r = mid     # mid 可行，尝试更小
        else:
            l = mid + 1
    return l            # 最终 l 是满足条件的最小值
```

## 6.4 多维二分

```python
a = [(1, 20), (2, 1),(2, 1), (2, 19),(2, 19), (4, 15), (7, 12)]
pos1 = bisect.bisect_left(a, (2,))  # 输出：1
pos2 = bisect.bisect_left(a, (2, 19))  # 输出：3
```

常见场景：**构造「前缀元组」+ `bisect_left`/`bisect_right`** 实现**范围查询**

例子：找所有「第 0 位等于 2」的元素

```python
import bisect
a = [(1, 20), (2, 1),(2, 1), (2, 19),(2, 19), (4, 15), (7, 12)]
left = bisect.bisect_left(a, (2,))
right = bisect.bisect_right(a, (2, float('inf')))
print(a[left:right])  # 输出：[(2, 1), (2, 1), (2, 19), (2, 19)]
```

# 7 双指针

## 7.1 相向双指针

两个指针分别从序列**左右两端**出发，向中间相向移动，直到两指针相遇 / 交叉。

（1）有序数组两数之和

```python
def two_sum_sorted(nums: list[int], target: int) -> tuple[int, int]:
    """
    有序数组两数之和，返回两个数的下标
    :param nums: 升序排列的数组
    :param target: 目标和
    :return: 两个数的下标，未找到返回(-1,-1)
    """
    left, right = 0, len(nums) - 1
    while left < right:
        cur_sum = nums[left] + nums[right]
        if cur_sum == target:
            return (left, right)
        elif cur_sum < target:
            left += 1  # 和过小，左指针右移增大和
        else:
            right -= 1  # 和过大，右指针左移减小和
    return (-1, -1)
```

（2）验证回文字符串

```python
def is_palindrome(s: str) -> bool:
    """
    相向双指针验证回文字符串
    :param s: 输入字符串
    :return: 是回文返回True，否则返回False
    """
    left, right = 0, len(s) - 1
    while left < right:
        if s[left] != s[right]:
            return False
        left += 1
        right -= 1
    return True
```

（3）盛最多水的容器（接雨水）

```python
def max_area(height: list[int]) -> int:
    """
    相向双指针求盛最多水的容器
    :param height: 柱子高度数组
    :return: 最大盛水容量
    """
    left, right = 0, len(height) - 1
    max_res = 0
    while left < right:
        cur_area = min(height[left], height[right]) * (right - left)
        max_res = max(max_res, cur_area)
        # 移动较矮的指针，才有可能获得更大容量
        if height[left] < height[right]:
            left += 1
        else:
            right -= 1
    return max_res
```

## 7.2 同向双指针

又称**快慢指针 / 滑动窗口**，两个指针从序列**同一端**出发，同方向移动，分为两类核心用法：

1. 快慢指针：一快一慢遍历，处理原地修改、链表环检测等问题
2. 滑动窗口：左右指针维护一个合法窗口，处理子数组 / 子串的最值、计数问题

时间复杂度：O (n)，每个元素最多被两个指针各访问一次

适用场景：数组原地去重、链表环检测、最长不重复子串、子数组和问题

（1）有序数组原地去重

```python
def remove_duplicates(nums: list[int]) -> int:
    """
    有序数组原地去重，返回去重后的长度
    :param nums: 升序排列的数组
    :return: 去重后数组的长度
    """
    n = len(nums)
    if n == 0:
        return 0
    slow = 0
    for fast in range(1, n):
        if nums[fast] != nums[slow]:
            slow += 1
            nums[slow] = nums[fast]
    return slow + 1
```

（2）链表环检测

```python
class ListNode:
    def __init__(self, x):
        self.val = x
        self.next = None

def has_cycle(head: ListNode) -> bool:
    """
    快慢指针检测链表是否存在环
    :param head: 链表头节点
    :return: 有环返回True，否则返回False
    """
    if not head or not head.next:
        return False
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            return True
    return False
```

## 7.3 三指针

在双指针基础上增加一个基准指针，通常**固定一个指针作为基准**，另外两个指针做相向 / 同向移动，将暴力 O (n³) 的复杂度优化至 O (n²)。

核心前提：多数场景要求序列**有序**

适用场景：三数之和、颜色分类（荷兰国旗问题）、多元素目标和问题。

（1）三数之和

```python
def three_sum(nums: list[int], target: int = 0) -> list[list[int]]:
    """
    三指针求数组中和为target的不重复三元组
    :param nums: 输入数组
    :param target: 目标和，默认0
    :return: 不重复的三元组列表
    """
    nums.sort()  # 排序为核心前提
    n = len(nums)
    res = []
    # 固定第一个指针i作为基准
    for i in range(n - 2):
        # 去重：跳过重复的基准元素
        if i > 0 and nums[i] == nums[i - 1]:
            continue
        # 另外两个指针相向移动
        left, right = i + 1, n - 1
        while left < right:
            cur_sum = nums[i] + nums[left] + nums[right]
            if cur_sum == target:
                res.append([nums[i], nums[left], nums[right]])
                # 去重：跳过重复的左右元素
                while left < right and nums[left] == nums[left + 1]:
                    left += 1
                while left < right and nums[right] == nums[right - 1]:
                    right -= 1
                # 移动指针继续查找
                left += 1
                right -= 1
            elif cur_sum < target:
                left += 1  # 和过小，左移增大和
            else:
                right -= 1  # 和过大，右移减小和
    return res
```

（2）荷兰国旗问题（颜色分类）

[75. 颜色分类 - 力扣（LeetCode）](https://leetcode.cn/problems/sort-colors/description/) 

```python
def sort_colors(nums: list[int]) -> None:
    """
    三指针原地排序0、1、2（荷兰国旗问题）
    :param nums: 仅包含0、1、2的数组
    :return: 无返回值，原地修改数组
    """
    # p0：0的最右边界；p2：2的最左边界；cur：当前遍历指针
    p0, cur, p2 = 0, 0, len(nums) - 1
    while cur <= p2:
        if nums[cur] == 0:
            # 遇到0，交换到p0位置
            nums[p0], nums[cur] = nums[cur], nums[p0]
            p0 += 1
            cur += 1
        elif nums[cur] == 2:
            # 遇到2，交换到p2位置
            nums[p2], nums[cur] = nums[cur], nums[p2]
            p2 -= 1
        else:
            # 遇到1，直接前进
            cur += 1
```

# 8 滑动窗口
滑动窗口是**同向双指针的进阶应用**，通过左右指针维护一个「合法窗口」，动态调整窗口大小，将暴力 $O(n^2)$ 的子数组/子串问题优化至 $O(n)$，是处理子数组最值、计数、匹配问题的核心技巧。

核心前提：窗口需满足**单调性**（即窗口扩大时合法条件不会突然失效，或缩小时不会突然恢复），这是滑动窗口适用的关键。

---

## 8.1 定长滑动窗口
核心特征：窗口大小**固定为k**，先初始化第一个窗口，再通过「加右边元素、减左边元素」的方式滑动，无需重新计算整个窗口。

时间复杂度：$O(n)$，每个元素仅被加入/移出窗口各一次。

适用场景：长度为k的子数组最大和、字符串中所有字母异位词、定长窗口的统计问题。

（1）长度为k的子数组最大和

```python
def max_subarray_sum_k(nums: list[int], k: int) -> int:
    """
    定长滑动窗口求长度为k的子数组最大和
    :param nums: 输入数组
    :param k: 固定窗口长度
    :return: 最大子数组和
    """
    n = len(nums)
    if n < k:
        return 0
    # 初始化第一个窗口的和
    cur_sum = sum(nums[:k])
    max_sum = cur_sum
    # 滑动窗口：从第k个元素开始
    for right in range(k, n):
        # 加右边元素，减左边元素
        cur_sum += nums[right] - nums[right - k]
        max_sum = max(max_sum, cur_sum)
    return max_sum
```

（2）找到字符串中所有字母异位词

[438. 找到字符串中所有字母异位词 - 力扣（LeetCode）](https://leetcode.cn/problems/find-all-anagrams-in-a-string/)
```python
def find_anagrams(s: str, p: str) -> list[int]:
    """
    定长滑动窗口找s中所有p的字母异位词的起始下标
    :param s: 主字符串
    :param p: 模式字符串
    :return: 所有起始下标列表
    """
    from collections import defaultdict
    n, m = len(s), len(p)
    if n < m:
        return []
    # 统计p的字符频率
    cnt_p = defaultdict(int)
    for c in p:
        cnt_p[c] += 1
    # 初始化第一个窗口的字符频率
    cnt_s = defaultdict(int)
    for c in s[:m]:
        cnt_s[c] += 1
    res = []
    if cnt_s == cnt_p:
        res.append(0)
    # 滑动窗口
    for right in range(m, n):
        # 加入右边字符
        cnt_s[s[right]] += 1
        # 移出左边字符
        left_char = s[right - m]
        cnt_s[left_char] -= 1
        if cnt_s[left_char] == 0:
            del cnt_s[left_char]
        # 判断是否匹配
        if cnt_s == cnt_p:
            res.append(right - m + 1)
    return res
```

---

## 8.2 不定长滑动窗口
核心特征：窗口大小**不固定**，通过「枚举右端点，调整左端点」的方式，动态维护满足条件的最长/最短窗口，是滑动窗口的最核心题型。

时间复杂度：$O(n)$，每个元素最多被左右指针各访问一次。

### 8.2.1 最长不定长滑动窗口
适用场景：最长无重复子串、至多包含k个不同字符的最长子串、替换后的最长重复字符。

（1）最长无重复子串

[3. 无重复字符的最长子串 - 力扣（LeetCode）](https://leetcode.cn/problems/longest-substring-without-repeating-characters/)
```python
def length_of_longest_substring(s: str) -> int:
    """
    不定长滑动窗口求最长无重复字符子串的长度
    :param s: 输入字符串
    :return: 最长子串长度
    """
    from collections import defaultdict
    # 哈希表记录字符最后一次出现的位置
    last_pos = defaultdict(int)
    left = 0
    max_len = 0
    # 枚举右端点
    for right, c in enumerate(s):
        # 如果字符c在窗口内重复，左指针移到重复位置的右边
        if c in last_pos and last_pos[c] >= left:
            left = last_pos[c] + 1
        # 更新字符c的最后出现位置
        last_pos[c] = right
        # 更新最长长度
        max_len = max(max_len, right - left + 1)
    return max_len
```

### 8.2.2 最短不定长滑动窗口
适用场景：长度最小的子数组、最小覆盖子串。

（1）长度最小的子数组

[209. 长度最小的子数组 - 力扣（LeetCode）](https://leetcode.cn/problems/minimum-size-subarray-sum/)
```python
def min_subarray_len(target: int, nums: list[int]) -> int:
    """
    不定长滑动窗口求和大于等于target的最短子数组长度
    :param target: 目标和
    :param nums: 输入数组
    :return: 最短子数组长度，不存在返回0
    """
    n = len(nums)
    left = 0
    cur_sum = 0
    min_len = float('inf')
    # 枚举右端点
    for right, num in enumerate(nums):
        cur_sum += num
        # 只要当前和满足条件，就尝试缩小左端点
        while cur_sum >= target:
            min_len = min(min_len, right - left + 1)
            # 移出左端点元素
            cur_sum -= nums[left]
            left += 1
    return min_len if min_len != float('inf') else 0
```

（2）最小覆盖子串

[76. 最小覆盖子串 - 力扣（LeetCode）](https://leetcode.cn/problems/minimum-window-substring/)
```python
def min_window(s: str, t: str) -> str:
    """
    不定长滑动窗口求s中覆盖t所有字符的最小子串
    :param s: 主字符串
    :param t: 模式字符串
    :return: 最小覆盖子串，不存在返回空字符串
    """
    from collections import defaultdict
    # 统计t的字符频率
    cnt_t = defaultdict(int)
    for c in t:
        cnt_t[c] += 1
    # 窗口内的字符频率
    cnt_s = defaultdict(int)
    left = 0
    # valid：窗口内满足t频率要求的字符数
    valid = 0
    # 记录最小窗口的起始位置和长度
    start, min_len = 0, float('inf')
    # 枚举右端点
    for right, c in enumerate(s):
        if c in cnt_t:
            cnt_s[c] += 1
            # 如果当前字符的频率满足t的要求，valid加1
            if cnt_s[c] == cnt_t[c]:
                valid += 1
        # 只要valid等于t的字符种类数，就尝试缩小左端点
        while valid == len(cnt_t):
            # 更新最小窗口
            if right - left + 1 < min_len:
                start = left
                min_len = right - left + 1
            # 移出左端点字符
            left_c = s[left]
            if left_c in cnt_t:
                if cnt_s[left_c] == cnt_t[left_c]:
                    valid -= 1
                cnt_s[left_c] -= 1
            left += 1
    return s[start:start+min_len] if min_len != float('inf') else ""
```

---

## 8.3 枚举型滑动窗口
核心特征：**枚举右端点**，左端点尽可能右移以满足条件，统计「以当前右端点结尾的所有合法子数组数量」，是计数类子数组问题的核心技巧。

时间复杂度：$O(n)$，每个元素最多被左右指针各访问一次。

适用场景：乘积小于k的子数组、和小于等于target的子数组、所有满足条件的子数组计数。

（1）乘积小于k的子数组

[713. 乘积小于k的子数组 - 力扣（LeetCode）](https://leetcode.cn/problems/subarray-product-less-than-k/)
```python
def num_subarray_product_less_than_k(nums: list[int], k: int) -> int:
    """
    枚举型滑动窗口统计乘积小于k的连续子数组数量
    :param nums: 输入数组（元素均为正整数）
    :param k: 目标乘积
    :return: 合法子数组数量
    """
    if k <= 1:
        return 0
    n = len(nums)
    left = 0
    cur_prod = 1
    res = 0
    # 枚举右端点
    for right, num in enumerate(nums):
        cur_prod *= num
        # 只要乘积不满足条件，就右移左端点
        while cur_prod >= k:
            cur_prod //= nums[left]
            left += 1
        # 以right结尾的合法子数组数量：right-left+1
        res += right - left + 1
    return res
```

---

## 8.4 分组型滑动窗口
核心特征：先按**某种条件将数组/字符串分组**，再在每个「连续的组内」应用滑动窗口，适合处理「仅包含特定元素」的子数组问题。

时间复杂度：$O(n)$，分组和滑动窗口各遍历一次。

适用场景：替换后的最长重复字符、仅包含元音的最长子串、最多删除一个字符的最长回文子数组。

（1）替换后的最长重复字符

[424. 替换后的最长重复字符 - 力扣（LeetCode）](https://leetcode.cn/problems/longest-repeating-character-replacement/)
```python
def character_replacement(s: str, k: int) -> int:
    """
    分组型滑动窗口求最多替换k个字符后的最长重复字符子串长度
    :param s: 输入字符串
    :param k: 最多替换次数
    :return: 最长子串长度
    """
    from collections import defaultdict
    # 统计窗口内各字符的频率
    cnt = defaultdict(int)
    left = 0
    # max_freq：窗口内出现次数最多的字符的频率
    max_freq = 0
    max_len = 0
    # 枚举右端点
    for right, c in enumerate(s):
        cnt[c] += 1
        max_freq = max(max_freq, cnt[c])
        # 只要窗口内需要替换的字符数 > k，就右移左端点
        while (right - left + 1) - max_freq > k:
            left_c = s[left]
            cnt[left_c] -= 1
            left += 1
        # 更新最长长度
        max_len = max(max_len, right - left + 1)
    return max_len
```

## 滑动窗口选型速记
| 窗口类型       | 核心特征               | 适用场景                            | 关键操作                                 |
| -------------- | ---------------------- | ----------------------------------- | ---------------------------------------- |
| 定长滑动窗口   | 窗口大小固定为k        | 定长子数组最值、字母异位词          | 初始化窗口，滑动时「加右减左」           |
| 最长不定长窗口 | 求满足条件的最长窗口   | 最长无重复子串、至多k个不同字符     | 枚举右端点，左端点尽可能不移动           |
| 最短不定长窗口 | 求满足条件的最短窗口   | 最小覆盖子串、长度最小的子数组      | 枚举右端点，左端点尽可能右移             |
| 枚举型滑动窗口 | 统计所有合法子数组数量 | 乘积小于k的子数组、和小于等于target | 枚举右端点，累加「right-left+1」         |
| 分组型滑动窗口 | 先分组再滑窗           | 替换后的最长重复字符、仅含特定元素  | 维护组内条件（如max_freq），动态调整窗口 |

# 9 前缀和与差分
## 9.1 前缀和
核心思想：预处理数组的前缀累加和，将「区间和查询」转化为两个前缀和的差值，实现 $O(1)$ 快速查询。

### 9.1.1 一维前缀和
#### 9.1.1.1 基础实现
时间复杂度：预处理 $O(n)$，单次区间和查询 $O(1)$
```python
nums = [1,2,3,4,5]
n = len(nums)
# 前缀和数组pre，pre[0]=0，pre[i] = nums[0]+nums[1]+...+nums[i-1]
pre = [0] * (n + 1)
for i in range(n):
    pre[i+1] = pre[i] + nums[i]

# 区间和查询：闭区间[l, r]（0基）的和 = pre[r+1] - pre[l]
print(pre[3] - pre[0])  # 前3个元素和：1+2+3=6
print(pre[5] - pre[2])  # 区间[2,4]和：3+4+5=12
```
> 核心设计：pre数组长度为n+1，pre[0]=0，无需处理l=0的边界情况，是通用标准写法。

#### 9.1.1.2 和为k的子数组（结合哈希表）
时间复杂度：$O(n)$，空间复杂度 $O(n)$
```python
def subarray_sum(nums, k):
    pre_sum = 0
    # 哈希表记录前缀和出现的次数，初始pre_sum=0出现1次
    cnt = dict()
    cnt[0] = cnt.get(0,0) + 1
    res = 0
    for num in nums:
        pre_sum += num
        # 找pre_sum - k，即满足pre[r] - pre[l] = k的l的数量
        res += cnt.get(pre_sum - k, 0)
        cnt[pre_sum] = cnt.get(pre_sum, 0)+ 1
    return res
```
> 核心原理：将「区间和等于k」转化为「pre[r] - pre[l] = k」，通过哈希表快速统计符合条件的pre[l]的数量，避免双重循环暴力枚举。

### 9.1.2 二维前缀和（矩阵前缀和）
核心原理：基于**容斥原理**，预处理矩阵的前缀和，实现 $O(1)$ 子矩阵和查询。
时间复杂度：预处理 $O(nm)$，单次子矩阵和查询 $O(1)$

```python
matrix = [[1,2,3],[4,5,6],[7,8,9]]
n, m = len(matrix), len(matrix[0])
# 前缀和矩阵pre，(n+1)行(m+1)列，pre[0][*]和pre[*][0]均为0
pre = [[0]*(m+1) for _ in range(n+1)]
for i in range(n):
    for j in range(m):
        # 标准容斥递推式
        pre[i+1][j+1] = pre[i][j+1] + pre[i+1][j] - pre[i][j] + matrix[i][j]

# 子矩阵和查询：左上角(x1,y1)到右下角(x2,y2)（0基闭区间）
def query_2d(pre, x1, y1, x2, y2):
    return pre[x2+1][y2+1] - pre[x1][y2+1] - pre[x2+1][y1] + pre[x1][y1]

print(query_2d(pre, 0,0,1,1))  # 子矩阵[[1,2],[4,5]]的和：12
```
> 核心设计：pre矩阵多开1行1列的0，避免x1=0或y1=0的边界判断；递推式需减去重复计算的左上角区域，是容斥原理的核心应用。

### 9.1.3 前缀和进阶变种
#### 9.1.3.1 异或前缀和
核心原理：利用异或的性质 `a^a=0`、`a^0=a`，区间异或和 = 两个前缀异或和的异或，逻辑与普通前缀和完全一致。
时间复杂度：预处理 $O(n)$，单次区间异或查询 $O(1)$
```python
nums = [1,2,3,4]
n = len(nums)
pre_xor = [0]*(n+1)
for i in range(n):
    pre_xor[i+1] = pre_xor[i] ^ nums[i]
# 区间[l, r]（0基）的异或和 = pre_xor[r+1] ^ pre_xor[l]
print(pre_xor[3] ^ pre_xor[0])  # 1^2^3 = 0
```
> 适用场景：区间异或查询、找异或和为k的子数组、最大异或子数组等。

#### 9.1.3.2 前缀积（模意义下）
核心原理：普通前缀积可实现区间乘积查询，模意义下通过**乘法逆元**处理除法，避免浮点数精度丢失。
时间复杂度：预处理 $O(n)$，单次区间乘积查询 $O(1)$

```python
mod = 10**9+7
nums = [2,3,4,5]
n = len(nums)
pre_prod = [1]*(n+1)
for i in range(n):
    pre_prod[i+1] = pre_prod[i] * nums[i] % mod

# 费马小定理求逆元（mod必须为质数）
def inv(x, mod=10**9+7):
    return pow(x, mod-2, mod)

# 区间[l, r]（0基）的乘积 = pre_prod[r+1] * inv(pre_prod[l]) % mod
print(pre_prod[3] * inv(pre_prod[0]) % mod)  # 2*3*4 = 24
```
> 注意：仅当mod为质数时，可使用费马小定理求逆元；非质数场景需用扩展欧几里得算法求解逆元。

---

## 9.2 差分
核心思想：前缀和的**逆运算**，将「区间批量修改」转化为常数次单点修改，最后通过一次前缀和还原数组，适合**多次区间修改、最终统一查询结果**的场景。

### 9.2.1 一维差分
时间复杂度：单次区间修改 $O(1)$，最终还原数组 $O(n)$
```python
nums = [1,2,3,4,5]
n = len(nums)
# 差分数组d，长度开n+1，避免r+1越界
d = [0]*(n+1)
d[0] = nums[0]
for i in range(1, n):
    d[i] = nums[i] - nums[i-1]

# 区间修改：对闭区间[l, r]（0基）加val
def add_diff(d, l, r, val):
    d[l] += val
    d[r+1] -= val

# 还原修改后的数组
def restore_diff(d, n):
    res = [0]*n
    res[0] = d[0]
    for i in range(1, n):
        res[i] = res[i-1] + d[i]
    return res

add_diff(d, 1, 3, 2)  # 区间[1,3]加2：[1,4,5,6,5]
add_diff(d, 0, 0, 3)  # 区间[0,0]加3：[4,4,5,6,5]
print(restore_diff(d, len(nums)))  # [4, 4, 5, 6, 5]
```
> 核心设计：差分数组长度开n+1，无需判断r+1是否越界；多次区间修改仅需重复调用add_diff，最后统一还原，效率远高于暴力循环修改。

### 9.2.2 二维差分（矩阵差分）
核心原理：二维前缀和的逆运算，实现 $O(1)$ 子矩阵批量修改，最后通过二维前缀和还原矩阵。
时间复杂度：单次子矩阵修改 $O(1)$，最终还原矩阵 $O(nm)$
```python
matrix = [[1,2],[3,4]]
n, m = len(matrix), len(matrix[0])
# 差分数组d，开(n+2)行(m+2)列，完全避免越界
d = [[0]*(m+2) for _ in range(n+2)]

# 子矩阵修改：对左上角(x1,y1)到右下角(x2,y2)（0基闭区间）加val
def add_diff_2d(d, x1, y1, x2, y2, val):
    d[x1][y1] += val
    d[x1][y2+1] -= val
    d[x2+1][y1] -= val
    d[x2+1][y2+1] += val

for i in range(n):
    for j in range(m):
        add_diff_2d(d, i, j, i, j, matrix[i][j])

# 还原修改后的矩阵
def restore_diff_2d(d, n, m):
    res = [[0]*m for _ in range(n)]
    for i in range(n):
        for j in range(m):
            # 二维前缀和还原
            up = res[i-1][j] if i > 0 else 0
            left = res[i][j-1] if j > 0 else 0
            up_left = res[i-1][j-1] if i>0 and j>0 else 0
            res[i][j] = up + left - up_left + d[i][j]
    return res

add_diff_2d(d, 0,0,1,1, 2)  # 整个矩阵加2
add_diff_2d(d, 0,0,0,0, 1)  # 左上角加1
print(restore_diff_2d(d, 2, 2))  # 输出[[4,4],[5,6]]
```
> 核心设计：差分数组开n+2行m+2列，无需任何边界判断；4个修改点对应二维容斥的逆操作，是二维差分的核心。

### 9.2.3 差分进阶用法
#### 9.2.3.1 树上差分（点差分）
核心原理：将树上路径的批量修改，转化为4个单点的差分操作，最后通过一次DFS后序遍历还原，适合树上多次路径加/减的场景。
时间复杂度：单次路径修改 $O(1)$（需预处理LCA），最终还原 $O(n)$
```python
def tree_diff_demo():
    import sys
    sys.setrecursionlimit(1 << 25)
    # 1. 树的初始化（1基节点）
    n = 5  # 节点总数
    g = [[] for _ in range(n+1)]
    edges = [[1,2],[1,3],[2,4],[2,5]]
    for u, v in edges:
        g[u].append(v)
        g[v].append(u)
    
    # 2. 预处理倍增LCA（最近公共祖先）
    LOG = 20
    parent = [[0]*LOG for _ in range(n+1)]
    depth = [0]*(n+1)
    
    def dfs_lca(u, fa):
        parent[u][0] = fa
        depth[u] = depth[fa] + 1
        # 倍增预处理
        for i in range(1, LOG):
            parent[u][i] = parent[parent[u][i-1]][i-1]
        # 遍历子节点
        for v in g[u]:
            if v != fa:
                dfs_lca(v, u)
    dfs_lca(1, 0)
    
    # 倍增求LCA核心函数
    def lca(u, v):
        if depth[u] < depth[v]:
            u, v = v, u
        # 提升u到与v同深度
        for i in range(LOG-1, -1, -1):
            if depth[parent[u][i]] >= depth[v]:
                u = parent[u][i]
        if u == v:
            return u
        # 同步提升u和v，直到LCA的子节点
        for i in range(LOG-1, -1, -1):
            if parent[u][i] != parent[v][i]:
                u = parent[u][i]
                v = parent[v][i]
        return parent[u][0]
    
    # 3. 树上差分核心逻辑
    diff = [0]*(n+1)
    
    # 路径修改：u到v的路径上所有点加val
    def add_tree_diff(u, v, val):
        ancestor = lca(u, v)
        diff[u] += val
        diff[v] += val
        diff[ancestor] -= val
        if parent[ancestor][0] != 0:
            diff[parent[ancestor][0]] -= val
    
    # 后序DFS还原每个点的最终值
    res = [0]*(n+1)
    def dfs_restore(u, fa):
        res[u] = diff[u]
        for v in g[u]:
            if v != fa:
                dfs_restore(v, u)
                res[u] += res[v]
    
    # 示例：路径4到5加2，路径1到3加1
    add_tree_diff(4, 5, 2)
    add_tree_diff(1, 3, 1)
    dfs_restore(1, 0)
    print(res[1:])  # 输出节点1-5的结果：[1, 2, 1, 2, 2]

tree_diff_demo()
```
> 核心原理：树上路径u-v的修改，等价于u、v加val，LCA(u,v)和LCA的父节点减val；通过后序遍历累加子树的差分结果，完成全树还原。

# 10 区间问题

区间问题是贪心算法的经典应用场景，核心在于**排序策略**的选择——不同问题按左端点或右端点排序，配合堆、扫描线等结构求解。

## 区间问题排序策略速查

| 问题类型 | 排序方式 | 核心数据结构 |
|----------|----------|-------------|
| 区间选点 | **按右端点**升序 | 贪心指针 |
| 最大不相交区间 | **按右端点**升序 | 贪心指针（代码同选点） |
| 区间分组 | **按左端点**升序 | **小根堆**（维护各组右端点） |
| 区间覆盖 | **按左端点**升序 | 双指针贪心取最大右端点 |
| 区间合并 | **按左端点**升序 | 结果数组 |

> **口诀**：「选点/不相交」看右端点；「分组/覆盖/合并」看左端点。

---

## 10.1 区间选点（最少点覆盖所有区间）

给定 $n$ 个闭区间 $[l_i, r_i]$，选择尽量少的点，使得每个区间内至少包含一个点。

**贪心策略**：按右端点升序排序，每次将点放在当前未被覆盖区间的**右端点**（最贪位置）。

```python
def min_points(intervals: list[tuple[int, int]]) -> int:
    """最少点数覆盖所有区间，O(n log n)"""
    intervals.sort(key=lambda x: x[1])  # 按右端点升序
    res = 0
    last = -10 ** 18
    for l, r in intervals:
        if l > last:         # 当前区间未被上一个点覆盖
            res += 1
            last = r         # 在右端点放点
    return res
```

> **正确性**：右端点排序保证每次选的点"尽量靠右"，留给后续区间最大覆盖余地。

---

## 10.2 最大不相交区间

选择尽量多的区间，使它们两两不相交（端点也不能重合）。

```python
def max_non_overlap(intervals: list[tuple[int, int]]) -> int:
    """最大不相交区间数量，O(n log n)"""
    intervals.sort(key=lambda x: x[1])
    res = 0
    last_end = -10 ** 18
    for l, r in intervals:
        if l > last_end:     # 严格大于（端点不能重合）
            res += 1
            last_end = r
    return res
```

> **与区间选点代码完全一致**（仅注释不同）。选最少数量的点覆盖 → 等价于选最多不相交区间。这是同一问题的对偶视角。

[P1803 凌乱的yyy / 线段覆盖 - 洛谷](https://www.luogu.com.cn/problem/P1803)

---

## 10.3 区间分组（最少组数，组内不相交）

将区间分成尽量少的组，使每组内的区间两两不相交。

**贪心策略**：按左端点升序排序，用小根堆维护各组的最大右端点。新区间若可加入「最早结束」的组则加入，否则新开一组。

```python
import heapq

def min_groups(intervals: list[tuple[int, int]]) -> int:
    """最小区间分组数，O(n log n)"""
    intervals.sort(key=lambda x: x[0])  # 按左端点升序
    heap = []  # 小根堆，存每组的最大右端点

    for l, r in intervals:
        if heap and heap[0] < l:  # 可加入最早结束的组（<：端点可重合，<=：不可重合）
            heapq.heapreplace(heap, r)
        else:
            heapq.heappush(heap, r)  # 新开一组

    return len(heap)
```

**Dilworth 对偶**：最小组数 = 最大区间厚度（任意时刻重叠区间的最大数量）。

```python
def max_overlap(intervals: list[tuple[int, int]]) -> int:
    """扫描线求区间最大重叠数 = 最少分组数"""
    events = []
    for l, r in intervals:
        events.append((l * 2, 1))       # 左端点：+1
        events.append((r * 2 + 1, -1))  # 右端点：-1（乘2+1使同坐标时右端后处理）
    events.sort()
    cur = ans = 0
    for _, delta in events:
        cur += delta
        ans = max(ans, cur)
    return ans
```

[P2859 [USACO06FEB] Stall Reservations S - 洛谷](https://www.luogu.com.cn/problem/P2859)

---

## 10.4 区间覆盖（最少区间覆盖目标线段）

给定目标线段 $[start, end]$，用最少的区间完全覆盖它。

**贪心策略**：按左端点升序，每次在**所有能覆盖当前起点的区间中**选右端点最大的。

```python
def min_cover(intervals: list[tuple[int, int]], start: int, end: int) -> int:
    """最少区间数覆盖 [start, end]，无法覆盖返回 -1，O(n log n)"""
    intervals.sort(key=lambda x: x[0])
    n = len(intervals)
    res = 0
    i = 0
    cur = start

    while i < n and cur < end:
        max_r = -10 ** 18
        # 在所有左端点 <= cur 的区间中找最大右端点
        while i < n and intervals[i][0] <= cur:
            max_r = max(max_r, intervals[i][1])
            i += 1
        if max_r <= cur:       # 无法前进
            return -1
        res += 1
        cur = max_r

    return res if cur >= end else -1
```

[P1668 [USACO04DEC] Cleaning Shifts S - 洛谷](https://www.luogu.com.cn/problem/P1668)

---

## 10.5 区间合并

将所有有交集的区间合并为若干不相交区间。

```python
def merge_intervals(intervals: list[tuple[int, int]]) -> list[tuple[int, int]]:
    """合并所有重叠区间，O(n log n)"""
    if not intervals:
        return []
    intervals.sort(key=lambda x: x[0])
    res = [list(intervals[0])]

    for l, r in intervals[1:]:
        if l <= res[-1][1]:            # 有交集：扩展
            res[-1][1] = max(res[-1][1], r)
        else:                           # 无交集：新区间
            res.append([l, r])
    return [tuple(x) for x in res]


def interval_union_length(intervals: list[tuple[int, int]]) -> int:
    """合并后所有区间的总长度（覆盖的实际范围）"""
    merged = merge_intervals(intervals)
    return sum(r - l for l, r in merged)
```

[P2434 [SDOI2005] 区间 - 洛谷](https://www.luogu.com.cn/problem/P2434)

[P2082 区间覆盖（加强版） - 洛谷](https://www.luogu.com.cn/problem/P2082) （求合并后的总长度）

---

## 10.6 扫描线（区间最大重叠 / 区间厚度）

扫描线本质上是在时间轴上做**差分**，常用于求区间最大重叠数、区间厚度、区间覆盖面积等。

```python
def scanline_max_overlap(intervals: list[tuple[int, int]]) -> int:
    """扫描线求区间最大重叠数，O(n log n)"""
    events = []
    for l, r in intervals:
        events.append((l, 1))
        events.append((r, -1))
    # 同坐标时先处理 +1（左端点）再处理 -1（右端点），保证端点相接不算重叠
    events.sort(key=lambda x: (x[0], -x[1]))
    cur = ans = 0
    for _, delta in events:
        cur += delta
        ans = max(ans, cur)
    return ans


def scanline_with_compress(intervals: list[tuple[int, int]]) -> int:
    """扫描线 + 离散化变种：求被覆盖的总长度（任意段覆盖至少1次即计入）"""
    diff = {}
    for l, r in intervals:
        diff[l] = diff.get(l, 0) + 1
        diff[r] = diff.get(r, 0) - 1
    keys = sorted(diff.keys())
    ans = 0
    cur = 0
    for i in range(len(keys) - 1):
        cur += diff[keys[i]]
        if cur > 0:
            ans += keys[i + 1] - keys[i]
    return ans
```

**应用场景**：一维区间覆盖面积、二维矩形面积并（扫描线 + 线段树）、区间最大厚度等。二维扫描线通常配合线段树维护当前扫描线上各区间的覆盖情况，复杂度 $O(n \log n)$，在省选及以上偶有出现。

---

## 10.7 区间交集

```python
def interval_intersection(a: tuple[int, int],
                          b: tuple[int, int]) -> tuple[int, int] | None:
    """两区间交集，无交集返回 None"""
    l = max(a[0], b[0])
    r = min(a[1], b[1])
    return (l, r) if l < r else None


def batch_intersection(intervals: list[tuple[int, int]]
                       ) -> tuple[int, int] | None:
    """多个区间共同的交集（所有区间的公共部分）"""
    if not intervals:
        return None
    l = max(iv[0] for iv in intervals)
    r = min(iv[1] for iv in intervals)
    return (l, r) if l < r else None
```

---

## 区间问题选型速记

| 问题 | 排序 | 核心技巧 | 复杂度 |
|------|------|---------|--------|
| 区间选点 | 右端点 ↑ | `if l > last: res++; last = r` | $O(n \log n)$ |
| 最大不相交 | 右端点 ↑ | 同上（对偶问题） | $O(n \log n)$ |
| 区间分组 | 左端点 ↑ | 小根堆维护各组右端点 | $O(n \log n)$ |
| 区间覆盖 | 左端点 ↑ | 双指针贪心取最大右端点 | $O(n \log n)$ |
| 区间合并 | 左端点 ↑ | `l <= last_r` 扩展 | $O(n \log n)$ |
| 最大重叠数 | 事件点排序 | 扫描线差分 `+1/-1` | $O(n \log n)$ |
| 区间交集 | — | `max(l), min(r)` | $O(n)$ |

# 11 搜索

## 11.1 DFS

### 11.1.1 回溯型DFS

#### 11.1.1.1 子集型回溯

三种写法的时间复杂度均为 $O(n\cdot 2^n)$

（1）选/不选

```python
def subsets(nums):
    n = len(nums)
    res, path = [], []
    def dfs(i):
        if i == n:
            res.append(path.copy())
            return
        path.append(nums[i])
        dfs(i+1)
        path.pop()
        dfs(i+1)
    dfs(0)
    return res
```

（2）枚举选哪个数，记录可以选的范围

dfs(i) 表示当前已经选择了 path 后，path下一个元素可以从 i 及其往后选。每个 dfs 状态都是合法状态，需要记录。

```python
def subsets(nums):
    n = len(nums)
    res, path = [], []
    def dfs(i):
        res.append(path.copy())
        for j in range(i, n):
            path.append(nums[j])
            dfs(j+1)
            path.pop()
    dfs(0)
    return res
```

（3）位运算写法

```python
def subsets(nums):
    n = len(nums)
    s = (1 << n) - 1
    res = [[]]
    sub = s
    while sub:
        res.append([nums[j] for j in range(n) if ((sub >> j) & 1)])
        sub = (sub - 1) & s
    return res
```

> 三种写法中只有第二种是按照字典序枚举的，如果题目中要求按字典序输出，建议选择第二种。

#### 11.1.1.2 组合型回溯

（1）选/不选 $O（n\cdot 2^n）$ 

```python
def combine(n, k):
    nums = list(range(1, n+1))
    res, path = [], []
    def dfs(i):
        if i == n:
            if len(path) == k: 
                res.append(path.copy())
            return
        dfs(i+1)
        path.append(nums[i])
        dfs(i+1)
        path.pop()
    dfs(0)
    return res
```

（2）枚举选哪个数，记录可以选的范围 $O(k\cdot C(n,k))$ 

剪枝：

1. 确保子集长度不会超过 k 
2. 确保枚举当前选择的数的位置，不会使得最终整个子集长度达不到 k

通过两个剪枝操作，确保只会得到恰好长度为 k 的子集。

```python
def combine(n, k):
    nums = list(range(1, n+1))
    res, path = [], []
    
    def dfs(i):
        if len(path) == k:
            res.append(path.copy())
            return
        
        max_j = n - (k - len(path)) + 1
        for j in range(i, max_j):
            path.append(nums[j])
            dfs(j + 1)  
            path.pop()  
    
    dfs(0)  
    return res
```

（3）位运算写法+Gosper's Hack $O(n\cdot C(n,k))$ 

```python
def combine(n, k):
    nums = list(range(1, n+1))
    s = (1 << n) - 1
    sub = (1 << k) - 1
    res = []
    def next_sub(x):
        lb = x & -x
        left = x + lb
        right = ((left ^ x) >> 2) // lb
        return left | right
    while sub <= s:
        res.append([nums[i] for i in range(n) if (sub >> i) & 1])
        sub = next_sub(sub)
    return res  
```

> 三种写法中只有第二种是按照字典序枚举的，如果题目中要求按字典序输出，建议选择第二种。

#### 11.1.1.3 排列型回溯

（1）$dfs(i, S)$  表示枚举到第 $i$ 位，没有枚举过的集合为 $S$ ，外层 path 表示当前回溯的路径。

```python
def permute(nums):
    n = len(nums)
    path = [0] * n
    res = []
    def dfs(i, S):
        if i == n:
            res.append(path.copy())
            return
        for j in S:
            path[i] = j
            dfs(i + 1, S - {j})
    dfs(0, set(nums))
    return res 
```

（2）外层 on_path 维护结点是否已经出现在回溯的路径中，外层 path 表示当前回溯的路径。

```python
def permute(nums):
    n = len(nums)
    path = []
    on_path = [False] * n
    res = []
    def dfs(i):
        if i == n:
            res.append(path.copy())
            return
        for pj, on in enumerate(on_path):
            if not on:
                on_path[pj] = True
                path.append(nums[pj])
                dfs(i+1)
                on_path[pj] = False
                path.pop()    
    dfs(0)
    return res 
```

> 两种写法均不能处理有重复值的数组的排列

（3）可处理重复值的写法

```python
def permute(nums):
    n = len(nums)
    res = []
    path, on_path = [0] * n, [0] * n   

    def dfs(i):
        if i == n:  
            res.append(path.copy())
            return
        S = set()
        for j, on in enumerate(on_path):
            if not on and nums[j] not in S:
                S.add(nums[j])
                path[i] = nums[j]  
                on_path[j] = 1
                dfs(i + 1)  
                on_path[j] = 0  
    dfs(0)
    return res
```

> 三种写法均满足字典序。

### 11.1.2 搜索型DFS 

搜索型DFS核心是**遍历/标记连通区域、判断可达性**，无需枚举所有方案，仅需标记“已访问”避免走回头路，天然无“选/不选”的回溯撤销操作，时间复杂度通常为线性。

#### 11.1.2.1 网格连通块DFS（岛屿/洪水填充）
时间复杂度 $O(mn)$，$m,n$ 为网格行列数。
```python
def grid_dfs(grid):
    m, n = len(grid), len(grid[0])
    dirs = [[-1,0],[1,0],[0,-1],[0,1]]  # 上下左右
    
    def dfs(x, y):
        # 越界 / 已访问 / 不合法，直接返回
        if not (0<=x<m and 0<=y<n) or grid[x][y] != 1:
            return
        grid[x][y] = 0  # 原地打标记，替代visited数组
        for dx, dy in dirs:
            dfs(x+dx, y+dy)
    
    # 遍历所有网格点，启动DFS
    cnt = 0
    for i in range(m):
        for j in range(n):
            if grid[i][j] == 1:
                cnt += 1
                dfs(i, j)
    return cnt
```
> 若题目不允许修改原网格，需额外开 `visited = [[False]*n for _ in range(m)]` 标记访问。

#### 11.1.2.2 图的DFS（邻接表/邻接矩阵）
时间复杂度 $O(n+m)$，$n$ 为节点数，$m$ 为边数。
```python
def graph_dfs(n, edges, start):
    # 构建邻接表
    g = [[] for _ in range(n)]
    for u, v in edges:
        g[u].append(v)
        g[v].append(u)  # 无向图，双向存边；有向图删去此行
    
    visited = [False] * n
    res = []
    
    def dfs(u):
        visited[u] = True
        res.append(u)
        for v in g[u]:
            if not visited[v]:
                dfs(v)
    
    dfs(start)
    return res
```
> 无向图每条边会存两次，靠 `visited` 去重；有向图仅按边的单向方向遍历。

## 11.2 BFS

BFS 基于队列层序遍历，天然无回溯，核心用于无权图最短路、多源扩散等场景。

### 11.2.1 普通层序 BFS（二叉树/图遍历）

时间复杂度 $O(n)$，$n$ 为节点数。
```python
from collections import deque

def level_order(root):
    if not root: return []
    res, q = [], deque([root])
    while q:
        sz = len(q)
        level = []
        for _ in range(sz):
            u = q.popleft()
            level.append(u.val)
            if u.left: q.append(u.left)
            if u.right: q.append(u.right)
        res.append(level)
    return res
```

### 11.2.2 无权图最短路 BFS

时间复杂度 $O(n+m)$，$n$ 为节点数，$m$ 为边数。
```python
from collections import deque

def shortest_path(n, edges, start, end):
    g = [[] for _ in range(n)]
    for u, v in edges:
        g[u].append(v)
        g[v].append(u)
    dist = [-1] * n
    q = deque([start])
    dist[start] = 0
    while q:
        u = q.popleft()
        if u == end: return dist[u]
        for v in g[u]:
            if dist[v] == -1:
                dist[v] = dist[u] + 1
                q.append(v)
    return -1
```
> 第一次访问到的节点即为最短距离，无需再次更新。

### 11.2.3 多源 BFS

时间复杂度 $O(n+m)$，所有起点同时入队，同步向外扩散。
```python
from collections import deque

def multi_source_bfs(grid):
    m, n = len(grid), len(grid[0])
    q = deque()
    dist = [[-1]*n for _ in range(m)]
    # 所有起点先入队
    for i in range(m):
        for j in range(n):
            if grid[i][j] == 2:
                q.append((i, j))
                dist[i][j] = 0
    dirs = [[-1,0],[1,0],[0,-1],[0,1]]
    while q:
        x, y = q.popleft()
        for dx, dy in dirs:
            nx, ny = x+dx, y+dy
            if 0<=nx<m and 0<=ny<n and grid[nx][ny] == 1 and dist[nx][ny] == -1:
                dist[nx][ny] = dist[x][y] + 1
                q.append((nx, ny))
    return dist
```

### 11.2.4 01-BFS（边权仅 0/1 最短路）

时间复杂度 $O(n+m)$，双端队列优化，0 权边头插、1 权边尾插。
```python
from collections import deque

def zero_one_bfs(n, g, start):
    INF = float('inf')
    dist = [INF] * n
    dist[start] = 0
    dq = deque([start])
    while dq:
        u = dq.popleft()
        for v, w in g[u]:
            if dist[v] > dist[u] + w:
                dist[v] = dist[u] + w
                if w == 0:
                    dq.appendleft(v)
                else:
                    dq.append(v)
    return dist
```

### 11.2.5 双向 BFS（大搜索空间优化）

时间复杂度视场景而定，起点、终点同时搜索，相遇即停，大幅降低搜索量。
```python
from collections import deque

def bidirectional_bfs(begin, end, next_state):
    q1, q2 = deque([begin]), deque([end])
    v1, v2 = {begin}, {end}
    step = 0
    while q1 and q2:
        # 每次扩散短的一侧，优化效率
        if len(q1) > len(q2):
            q1, q2 = q2, q1
            v1, v2 = v2, v1
        for _ in range(len(q1)):
            cur = q1.popleft()
            if cur in v2: return step
            for nxt in next_state(cur):
                if nxt not in v1:
                    v1.add(nxt)
                    q1.append(nxt)
        step += 1
    return -1
```


## 11.3 记忆化搜索
记忆化搜索 = DFS + 缓存（避免重复计算），本质等价于动态规划（DP），核心用于最优子结构、重复子状态问题。

### 11.3.1 网格/图的记忆化（最长路径/计数）

时间复杂度 $O(nm)$，$n,m$ 为网格尺寸。
```python
from functools import lru_cache

def longest_path(grid):
    m, n = len(grid), len(grid[0])
    dirs = [[-1,0],[1,0],[0,-1],[0,1]]
    
    @lru_cache(maxsize=None)
    def dfs(x, y):
        res = 1
        for dx, dy in dirs:
            nx, ny = x+dx, y+dy
            if 0<=nx<m and 0<=ny<n and grid[nx][ny] > grid[x][y]:
                res = max(res, dfs(nx, ny) + 1)
        return res
    
    return max(dfs(i, j) for i in range(m) for j in range(n))
```
> 用 `lru_cache` 或二维数组 `memo` 缓存已计算状态，避免重复 DFS。

### 11.3.2 线性 DP 的记忆化（爬楼梯/背包）

时间复杂度 $O(n)$，状态数为 $n$。
```python
from functools import lru_cache

def climb_stairs(n):
    @lru_cache(maxsize=None)
    def dfs(i):
        if i <= 1: return 1
        return dfs(i-1) + dfs(i-2)
    return dfs(n)
```
> 记忆化搜索将递归的指数级复杂度降为线性，等价于迭代 DP。

### 11.3.3 状态压缩记忆化（旅行商/排列状态）

时间复杂度 $O(n \cdot 2^n)$，状态数为 $n \cdot 2^n$。
```python
from functools import lru_cache

def tsp(n, cost):
    @lru_cache(maxsize=None)
    def dfs(u, mask):
        if mask == (1 << n) - 1:
            return cost[u][0]  # 回到起点
        res = float('inf')
        for v in range(n):
            if not (mask >> v) & 1:
                res = min(res, cost[u][v] + dfs(v, mask | (1 << v)))
        return res
    return dfs(0, 1 << 0)
```
> 用整数 `mask` 表示「已访问节点集合」，是状态压缩的经典写法。



# 12 单调结构
核心定位：单调结构是通过**严格维护元素的单调性**，将暴力 $O(n^2)$ 的「区间最值查询」「下一个更大/更小元素」「Top-K」类问题优化至线性/对数级复杂度，是栈与队列的进阶高频考点，分为单调栈、优先队列（堆）两大核心分支。

---

## 12.1 单调栈
核心原理：栈内元素始终保持**严格单调递增/递减**的特殊栈，核心能力是**为每个元素找到左侧/右侧第一个比它大/小的元素**，每个元素仅入栈、出栈各1次，整体时间复杂度 $O(n)$，空间复杂度 $O(n)$。

核心规则速记：
- 单调递减栈（栈底→栈顶递减）：找**下一个更大元素**
- 单调递增栈（栈底→栈顶递增）：找**下一个更小元素**
- 栈内通常存储**元素下标**（而非元素值），方便定位和计算区间长度

### 12.1.1 单调栈模板
（1）找每个元素右侧第一个更大的元素

```python
def next_greater_element(nums: list[int]) -> list[int]:
    """
    单调递减栈，找每个元素右侧第一个比它大的元素的下标，无则返回-1
    :param nums: 输入数组
    :return: 结果数组，res[i]为nums[i]右侧第一个更大元素的下标
    """
    n = len(nums)
    res = [-1] * n
    stack = []  # 栈内存储元素下标，保持栈底→栈顶对应数值递减
    for i in range(n):
        # 当当前元素大于栈顶元素，找到栈顶元素的下一个更大值
        while stack and nums[i] > nums[stack[-1]]:
            top_idx = stack.pop()
            res[top_idx] = i
        stack.append(i)
    return res
```

（2）找每个元素右侧第一个更小的元素

```python
def next_smaller_element(nums: list[int]) -> list[int]:
    """
    单调递增栈，找每个元素右侧第一个比它小的元素的下标，无则返回-1
    :param nums: 输入数组
    :return: 结果数组，res[i]为nums[i]右侧第一个更小元素的下标
    """
    n = len(nums)
    res = [-1] * n
    stack = []  # 栈内存储元素下标，保持栈底→栈顶对应数值递增
    for i in range(n):
        while stack and nums[i] < nums[stack[-1]]:
            top_idx = stack.pop()
            res[top_idx] = i
        stack.append(i)
    return res
```

（3）双向查找：找每个元素左右两侧第一个更小的元素

核心应用：柱状图中最大的矩形，通过左右边界计算以当前元素为高的最大矩形宽度。

### 12.1.2 经典题型
**（1）每日温度**

[739. 每日温度 - 力扣（LeetCode）](https://leetcode.cn/problems/daily-temperatures/description/)

```python
def daily_temperatures(temperatures: list[int]) -> list[int]:
    """
    单调递减栈，计算每个温度需要等待多少天才能遇到更高的温度
    :param temperatures: 每日温度数组
    :return: 等待天数数组，无更高温度则为0
    """
    n = len(temperatures)
    res = [0] * n
    stack = []
    for i in range(n):
        while stack and temperatures[i] > temperatures[stack[-1]]:
            top_idx = stack.pop()
            res[top_idx] = i - top_idx  # 计算天数差
        stack.append(i)
    return res
```

**（2）柱状图中最大的矩形**

[84. 柱状图中最大的矩形 - 力扣（LeetCode）](https://leetcode.cn/problems/largest-rectangle-in-histogram/)
```python
def largest_rectangle_area(heights: list[int]) -> int:
    """
    单调递增栈，求柱状图中最大的矩形面积
    :param heights: 柱子高度数组
    :return: 最大矩形面积
    """
    # 首尾加0，避免处理边界情况（栈空、遍历完栈内还有元素）
    heights = [0] + heights + [0]
    n = len(heights)
    stack = []
    max_area = 0
    for i in range(n):
        # 单调递增栈，遇到更小元素，计算栈顶柱子的最大矩形
        while stack and heights[i] < heights[stack[-1]]:
            # 以栈顶元素为矩形的高
            h_idx = stack.pop()
            h = heights[h_idx]
            # 右边界是当前i，左边界是新的栈顶，宽度=右-左-1
            w = i - stack[-1] - 1
            max_area = max(max_area, h * w)
        stack.append(i)
    return max_area
```

**（3）接雨水**

[42. 接雨水 - 力扣（LeetCode）](https://leetcode.cn/problems/trapping-rain-water/)
```python
def trap(height: list[int]) -> int:
    """
    单调递减栈，计算能接的雨水总量
    :param height: 柱子高度数组
    :return: 能接的雨水总量
    """
    stack = []
    res = 0
    n = len(height)
    for i in range(n):
        # 单调递减栈，遇到更高的柱子，形成凹槽，计算接水量
        while stack and height[i] > height[stack[-1]]:
            # 凹槽底部的下标
            bottom_idx = stack.pop()
            if not stack:
                break  # 无左边界，无法接水
            # 左边界是新的栈顶，右边界是当前i
            left_idx = stack[-1]
            # 凹槽的有效高度：左右边界的较小值 - 凹槽底部高度
            h = min(height[left_idx], height[i]) - height[bottom_idx]
            # 凹槽的宽度
            w = i - left_idx - 1
            res += h * w
        stack.append(i)
    return res
```

## 12.2 优先队列（堆）
核心原理：优先队列是一种**能快速获取队列中最值元素**的数据结构，工程上通常用**二叉堆**实现。Python 标准库 `heapq` 实现了**小顶堆**（堆顶为最小值），大顶堆可通过对元素取负数间接实现。

核心操作时间复杂度：
- 入队（heappush）：$O(\log n)$
- 出队（heappop，弹出堆顶最值）：$O(\log n)$
- 获取堆顶元素：$O(1)$

适用场景：Top-K 问题、动态数据流最值、合并有序序列、贪心算法核心辅助结构。

### 12.2.1 优先队列模板
**（1）基础小顶堆/大顶堆实现**

```python
import heapq

def heap_demo():
    # 1. 小顶堆基础操作
    min_heap = []
    # 入队
    heapq.heappush(min_heap, 3)
    heapq.heappush(min_heap, 1)
    heapq.heappush(min_heap, 2)
    # 获取堆顶（最小值）
    print(min_heap[0])  # 输出1
    # 出队（弹出最小值）
    print(heapq.heappop(min_heap))  # 输出1
    print(min_heap[0])  # 输出2

    # 2. 大顶堆实现（取负数）
    max_heap = []
    nums = [3,1,2,5,4]
    for num in nums:
        heapq.heappush(max_heap, -num)  # 存入负数
    # 获取堆顶（最大值）
    print(-max_heap[0])  # 输出5
    # 出队（弹出最大值）
    print(-heapq.heappop(max_heap))  # 输出5
```

**（2）堆化数组：批量构建堆**

```python
import heapq

def heapify_demo(nums: list[int]) -> None:
    # 原地将列表堆化为小顶堆，时间复杂度O(n)，比逐个push更高效
    heapq.heapify(nums)
    print(nums)  # 堆化后的数组，满足小顶堆性质
```

### 12.2.2 经典题型实现
**（1）数组中的第K个最大元素**

[215. 数组中的第K个最大元素 - 力扣（LeetCode）](https://leetcode.cn/problems/kth-largest-element-in-an-array/)
```python
import heapq

def find_kth_largest(nums: list[int], k: int) -> int:
    """
    小顶堆实现，求数组中第K个最大的元素
    :param nums: 输入数组
    :param k: 第K大
    :return: 第K个最大的元素
    """
    heap = []
    for num in nums:
        heapq.heappush(heap, num)
        # 堆大小超过k，弹出最小值，堆内始终保留当前最大的k个元素
        if len(heap) > k:
            heapq.heappop(heap)
    # 堆顶即为第K大元素
    return heap[0]
```

**（2）前K个高频元素**

[347. 前 K 个高频元素 - 力扣（LeetCode）](https://leetcode.cn/problems/top-k-frequent-elements/)
```python
import heapq
from collections import defaultdict

def top_k_frequent(nums: list[int], k: int) -> list[int]:
    """
    小顶堆实现，求数组中出现频率前K高的元素
    :param nums: 输入数组
    :param k: 前K高频
    :return: 前K个高频元素列表
    """
    # 统计每个元素的出现频率
    cnt = defaultdict(int)
    for num in nums:
        cnt[num] += 1
    # 小顶堆，按频率排序
    heap = []
    for num, freq in cnt.items():
        heapq.heappush(heap, (freq, num))
        # 堆大小超过k，弹出频率最小的
        if len(heap) > k:
            heapq.heappop(heap)
    # 提取堆内的元素
    return [num for (freq, num) in heap]
```

**（3）合并K个升序链表**

[23. 合并K个升序链表 - 力扣（LeetCode）](https://leetcode.cn/problems/merge-k-sorted-lists/)
```python
import heapq

class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

def merge_k_lists(lists: list[ListNode]) -> ListNode:
    """
    小顶堆实现，合并K个升序链表为一个升序链表
    :param lists: K个升序链表的头节点列表
    :return: 合并后的升序链表头节点
    """
    dummy = ListNode()
    cur = dummy
    heap = []
    # 初始化：将每个链表的头节点入堆
    for idx, head in enumerate(lists):
        if head:
            # 存入(节点值, 链表索引, 节点)，索引用于避免节点值相同时的比较错误
            heapq.heappush(heap, (head.val, idx, head))
    # 不断取出堆顶最小值，加入结果链表
    while heap:
        val, idx, node = heapq.heappop(heap)
        cur.next = node
        cur = cur.next
        # 将当前节点的下一个节点入堆
        if node.next:
            heapq.heappush(heap, (node.next.val, idx, node.next))
    return dummy.next
```

---

## 核心选型速记
| 数据结构       | 核心能力                    | 最优适用场景                        | 时间复杂度                            |
| -------------- | --------------------------- | ----------------------------------- | ------------------------------------- |
| 单调栈         | 找左右侧第一个更大/更小元素 | 每日温度、柱状图最大矩形、接雨水    | $O(n)$                                |
| 优先队列（堆） | 动态维护/获取最值           | Top-K问题、合并有序链表、数据流最值 | 单次操作$O(\log n)$，整体$O(n\log n)$ |

# 13 数论

## 13.1 素数

素数又称质数。

### 13.1.1 埃氏筛

时间复杂度：$O(n\log\log n)$ 

```python
primes = []
is_prime = [True] * (n + 1)
is_prime[0] = is_prime[1] = False
for i in range(2, int(math.sqrt(n)) + 1):
    if is_prime[i]:
        is_prime[i * i::i] = [False] * ((n - i * i) // i + 1)
for i in range(2, n + 1):
    if is_prime[i]: primes.append(i)
```

### 13.1.2 欧拉筛

```python
primes = []
is_prime = [True] * (n + 1)
is_prime[0] = is_prime[1] = False
for i in range(2, n + 1):
    if is_prime[i]: primes.append(i)
    for p in primes:
        if i * p > n: break
        is_prime[i * p] = False
        if i % p == 0: break
```

### 13.1.3 分解质因数

时间复杂度： $O(\sqrt{n})$ 

（1）返回质因数列表

```python
def breakdown(N):
    res = []
    for i in range(2, int(math.sqrt(N)) + 1):
        if N % i == 0: # 如果 i 能够整除 N，说明 i 为 N 的一个质因子。
            while N % i == 0:
                N //= i
                res.append(i)
    if N != 1: # 说明再经过操作之后 N 留下了一个素数
        res.append(N)
    return res
print(breakdown(24))  # [2, 2, 2, 3]
```

（2）统计质因数出现次数

```python
def breakdown(n):
    res = []
    for i in range(2, int(math.sqrt(n)) + 1):
        if n % i == 0:
            cnt = 0
            while n % i == 0:
                n //= i
                cnt += 1
            res.append((i, cnt))
    if n > 1: res.append((n, 1))
    return res 
print(breakdown(24))  # [(2, 3), (3, 1)]
```

### 13.1.4 阶乘分解质因子

（1）求 $n!$ 中质因子 $p$ 的出现次数

> 例如 $9!$ 中 2 的出现次数， $9!$  中有 $2,4,6,8$ 分别提供 个 $1,2,1,3$ 个 2 ，出现次数为 7 。

```python
def fpf(n, p): # factorial_prime_factor
    res = 0
    while n:
        res += n // p
        n //= p
    return res
print(fpf(9, 2)) # 7
```

（2）求 $n!$ 转换为 $b$ 进制数字后的末尾0的个数

> 例如：$(9!)_{10} = (720)_{10} = (880)_9 = 8 \times 9^2 + 8 \times 9^1 + 0 \times 1 = 3^4 \times 2^3 + 2^3 \times 3^2 = 3^2 \times 2^4 \times 5$；
>
> $5! = (120)_{10} = 1111000_2 = 2^3 \times 3^1 \times 5^1$。

$x$ 在 $b$ 进制下的表示是 $x = \sum d_i b^i$，最低非0位 $k$ 对应 $d_k \times b^k$，一定能将 $x$ 表示成 $b^k \times \left( \sum d_i \times b^{i-k} \right)$，实际上由于 $x$ 可以表示成标准分解式 $x = p_0^{k_0} \times p_1^{k_1} \cdots$，将 $b$ 分解成 $p_0^{k_0'} \times \cdots$，实际上 $k$ 等于 $\min \frac{k_i}{k_i'}$。转换为：$k_i$ 为 $b$ 的质因子在 $n!$ 中出现的次数。

[Problem - C - Codeforces](https://codeforces.com/contest/1114/problem/C) 

## 13.2 约数

时间复杂度： $O(\sqrt{n})$ 

（1）求约数

```python
def solve(x):
    res = []
    for i in range(2, int(math.sqrt(x)) + 1):
        if x % i == 0:
            res.append(i)
            if i != x // i:
                res.append(x // i)
    res.extend([1, x])  # 补充 1 和 x 本身
    res.sort()  # 试除出来的结果列表不一定有序
    return res
```

（2）统计约数个数

将上述添加元素操作改为计数操作即可

```python
def count(x):
    cnt = 0
    for i in range(2, int(math.sqrt(x)) + 1):
        if x % i == 0:
            cnt += 1
            if i != x // i:
                cnt += 1
    cnt += 2  # 补充 1 和 x 本身
    return cnt
```

（3）求约数之和

将上述添加元素操作改为累加答案即可

```python
def sumd(x):
    ans = 0
    for i in range(2, int(math.sqrt(x)) + 1):
        if x % i == 0:
            ans += i
            if i != x // i:
                ans += x // i
    ans += 1 + x  # 补充 1 和 x 本身
    return ans
```

（4）求 $1\sim N$ 的约数个数/和

时间复杂度：$O(n)$ 

```python
N = 1000000  # 根据需要修改上限
primes = []
is_comp = [False] * (N + 1)
d = [0] * (N + 1)        # 约数个数
sigma = [0] * (N + 1)    # 约数和
cnt = [0] * (N + 1)      # 最小质因子的指数
gp = [0] * (N + 1)       # 最小质因子的幂和: 1 + p + ... + p^cnt

d[1] = sigma[1] = 1

for i in range(2, N + 1):
    if not is_comp[i]:
        primes.append(i)
        d[i], sigma[i] = 2, i + 1
        cnt[i], gp[i] = 1, i + 1
    for p in primes:
        x = i * p
        if x > N: break
        is_comp[x] = True
        if i % p == 0:
            cnt[x] = cnt[i] + 1
            d[x] = (d[i] // cnt[x]) * (cnt[x] + 1)          # 整除：d[i] 含有因子 cnt[x]
            gp[x] = gp[i] * p + 1
            sigma[x] = (sigma[i] // gp[i]) * gp[x]          # 整除：sigma[i] 含有因子 gp[i]
            break
        else:
            cnt[x] = 1
            d[x] = d[i] * 2
            gp[x] = p + 1
            sigma[x] = sigma[i] * (p + 1)

# 输出 1~20 的结果
for i in range(1, 21):
    print(f"{i}: d={d[i]}, sigma={sigma[i]}")
```

（5）求 $1\sim N$ 的约数列表

时间复杂度：$O(n\sqrt{n})$  

```python
factors = [[] for _ in range(mx)]
for f in range(1, mx):
    for x in range(f, mx, f):
        factors[x].append(f)
```

## 13.3 最大公约数与最小公倍数

### 13.3.1 欧几里得算法（gcd）

辗转相除法，时间复杂度 $O(\log \min(a,b))$。

（1）递归写法

```python
def gcd(a: int, b: int) -> int:
    return a if b == 0 else gcd(b, a % b)
```

（2）迭代写法

```python
def gcd(a: int, b: int) -> int:
    while b:
        a, b = b, a % b
    return a
```

（3）Python 内置（推荐）

```python
import math
g = math.gcd(a, b)
```

### 13.3.2 最小公倍数（lcm）

$ab = \gcd(a,b) \times \operatorname{lcm}(a,b)$，先除再乘防溢出。

```python
import math
l = a // math.gcd(a, b) * b
```

Python 3.9+ 可直接用 `math.lcm(a, b)`。

### 13.3.3 裴蜀定理（Bézout）

对于任意整数 $a,b$，存在整数 $x,y$ 使得 $ax+by=\gcd(a,b)$。

**推论**：$ax+by=c$ 有整数解 $\iff \gcd(a,b)\mid c$。

[365. 水壶问题 - 力扣（LeetCode）](https://leetcode.cn/problems/water-and-jug-problem/) （判断能否量出目标水量 $z$：$\gcd(x,y)\mid z$）

### 13.3.4 扩展欧几里得算法（exgcd）

求解 $ax+by=\gcd(a,b)$ 的一组整数解 $(x,y)$。

```python
def exgcd(a: int, b: int):
    """返回 (g, x, y)，满足 a*x + b*y = g = gcd(a,b)"""
    if b == 0:
        return a, 1, 0
    g, y, x = exgcd(b, a % b)
    y -= a // b * x
    return g, x, y
```

**通解**：若 $(x_0,y_0)$ 为特解，则通解为 $x = x_0 + k\cdot\frac{b}{g}, \quad y = y_0 - k\cdot\frac{a}{g}$（$k\in\mathbb{Z}$）。

**应用**：求 $a$ 在模 $m$ 下的逆元（$\gcd(a,m)=1$ 时，$ax+my=1$ 的解 $x$ 即为 $a^{-1}\bmod m$）。

[P1082 [NOIP2012 提高组] 同余方程 - 洛谷](https://www.luogu.com.cn/problem/P1082)

## 13.4 快速幂

### 13.4.1 快速幂

> python中内置函数 `pow(a, b, MOD)` 底层采用快速幂算法实现，可直接用 

计算 $a^b \bmod p$，时间复杂度 $O(\log b)$。

```python
def qpow(a: int, b: int, mod: int) -> int:
    """a^b % mod，复杂度 O(log b)"""
    res = 1
    a %= mod
    while b:
        if b & 1:
            res = res * a % mod
        a = a * a % mod
        b >>= 1
    return res
```

[50. Pow(x, n) - 力扣（LeetCode）](https://leetcode.cn/problems/powx-n/)

### 13.4.2 矩阵快速幂

将快速幂中的**数乘法**替换为**矩阵乘法**，用于 $O(m^3\log n)$ 加速线性递推（$m$ 为矩阵阶数）。

（1）矩阵乘法

```python
def mat_mul(A: list[list[int]], B: list[list[int]], mod: int) -> list[list[int]]:
    """矩阵乘法 A * B % mod"""
    n, m, k = len(A), len(B[0]), len(B)
    C = [[0] * m for _ in range(n)]
    for i in range(n):
        for t in range(k):
            if A[i][t] == 0:
                continue  # 稀疏优化
            val = A[i][t]
            for j in range(m):
                C[i][j] = (C[i][j] + val * B[t][j]) % mod
    return C
```

（2）矩阵快速幂

```python
def mat_pow(mat: list[list[int]], exp: int, mod: int) -> list[list[int]]:
    """矩阵快速幂 mat^exp % mod"""
    n = len(mat)
    # 单位矩阵
    res = [[1 if i == j else 0 for j in range(n)] for i in range(n)]
    while exp:
        if exp & 1:
            res = mat_mul(res, mat, mod)
        mat = mat_mul(mat, mat, mod)
        exp >>= 1
    return res
```

（3）典型应用：斐波那契数列第 $n$ 项

递推关系 $\begin{pmatrix}F_n \\ F_{n-1}\end{pmatrix} = \begin{pmatrix}1&1\\1&0\end{pmatrix} \begin{pmatrix}F_{n-1} \\ F_{n-2}\end{pmatrix}$，即 $\begin{pmatrix}F_n \\ F_{n-1}\end{pmatrix} = \begin{pmatrix}1&1\\1&0\end{pmatrix}^{n-1} \begin{pmatrix}F_1 \\ F_0\end{pmatrix}$。

```python
def fib(n: int, mod: int) -> int:
    """斐波那契数列第 n 项 F(0)=0, F(1)=1，O(log n)"""
    if n == 0: return 0
    base = [[1, 1], [1, 0]]
    res = mat_pow(base, n - 1, mod)
    return res[0][0]  # F_n
```

（4）一般线性递推构造

对于递推 $a_n = c_1 a_{n-1} + c_2 a_{n-2} + \cdots + c_k a_{n-k}$，构造 $k\times k$ 矩阵：

$$
\begin{pmatrix}
c_1 & c_2 & \cdots & c_{k-1} & c_k \\
1 & 0 & \cdots & 0 & 0 \\
0 & 1 & \cdots & 0 & 0 \\
\vdots & \vdots & \ddots & \vdots & \vdots \\
0 & 0 & \cdots & 1 & 0
\end{pmatrix}
$$

[509. 斐波那契数 - 力扣（LeetCode）](https://leetcode.cn/problems/fibonacci-number/)

[70. 爬楼梯 - 力扣（LeetCode）](https://leetcode.cn/problems/climbing-stairs/) （$a_n=a_{n-1}+a_{n-2}$，二阶递推）

[1137. 第 N 个泰波那契数 - 力扣（LeetCode）](https://leetcode.cn/problems/n-th-tribonacci-number/) （$a_n=a_{n-1}+a_{n-2}+a_{n-3}$，三阶递推）

## 13.5 欧拉函数

欧拉函数 $\varphi(n)$ 表示 $1\sim n$ 中与 $n$ 互质的数的个数。

$\varphi(n) = n \prod_{p\mid n} \left(1-\frac{1}{p}\right)$，其中 $p$ 为 $n$ 的不同质因数。

### 13.5.1 单个数的欧拉函数

时间复杂度 $O(\sqrt{n})$。

```python
def phi(n: int) -> int:
    res = n
    i = 2
    while i * i <= n:
        if n % i == 0:
            res = res // i * (i - 1)
            while n % i == 0:
                n //= i
        i += 1
    if n > 1:
        res = res // n * (n - 1)
    return res
```

### 13.5.2 线性筛求 $1\sim N$ 欧拉函数

时间复杂度 $O(n)$。

```python
def euler_phi_sieve(n: int) -> list[int]:
    phi = [0] * (n + 1)
    primes = []
    is_comp = [False] * (n + 1)
    phi[1] = 1
    for i in range(2, n + 1):
        if not is_comp[i]:
            primes.append(i)
            phi[i] = i - 1
        for p in primes:
            x = i * p
            if x > n:
                break
            is_comp[x] = True
            if i % p == 0:
                phi[x] = phi[i] * p
                break
            else:
                phi[x] = phi[i] * (p - 1)
    return phi
```

### 13.5.3 欧拉定理与费马小定理

**欧拉定理**：若 $\gcd(a,m)=1$，则 $a^{\varphi(m)}\equiv 1\pmod m$。

**费马小定理**：当 $p$ 为质数且 $p\nmid a$ 时，$a^{p-1}\equiv 1\pmod p$（即 $\varphi(p)=p-1$）。

> **核心用途**：求乘法逆元——当 $p$ 为质数时，$a^{-1}\equiv a^{p-2}\pmod p$。

### 13.5.4 扩展欧拉定理（欧拉降幂）

用于指数极大时取模（如 $b$ 以字符串给出）。

$$
a^b \equiv
\begin{cases}
a^{b\bmod \varphi(m)} & \gcd(a,m)=1 \\[4pt]
a^{b\bmod \varphi(m)+\varphi(m)} & \gcd(a,m)\neq 1,\ b\ge \varphi(m) \\[4pt]
a^b & b < \varphi(m)
\end{cases}
\pmod m
$$

[P5091 【模板】扩展欧拉定理 - 洛谷](https://www.luogu.com.cn/problem/P5091)

## 13.6 同余与乘法逆元

### 13.6.1 同余基础

$a\equiv b\pmod m$ 表示 $m\mid (a-b)$。

| 性质 | 说明 |
|------|------|
| 加法 | $a+b\equiv c+d\pmod m$ |
| 减法 | $a-b\equiv c-d\pmod m$ |
| 乘法 | $a\times b\equiv c\times d\pmod m$ |
| 除法 | 不能直接除，需乘逆元 |

**常用取模安全操作**：

```python
def add_mod(a: int, b: int, mod: int) -> int: return (a + b) % mod
def sub_mod(a: int, b: int, mod: int) -> int: return (a - b + mod) % mod
def mul_mod(a: int, b: int, mod: int) -> int: return a * b % mod
```

### 13.6.2 乘法逆元（费马小定理法）

适用条件：**模数为质数**。

$a^{-1}\equiv a^{p-2}\pmod p$（直接调用 `qpow(a, p-2, p)` 即可）。

```python
def inv_fermat(a: int, p: int) -> int:
    """a 在模质数 p 下的逆元，要求 p 为质数且 a 与 p 互质"""
    return qpow(a, p - 2, p)
```

### 13.6.3 乘法逆元（exgcd 法）

适用条件：**$a$ 与 $m$ 互质即可**，$m$ 不要求为质数。

```python
def inv_exgcd(a: int, m: int) -> int:
    """a 在模 m 下的逆元，要求 gcd(a,m)=1"""
    g, x, _ = exgcd(a, m)
    assert g == 1, "逆元不存在"
    return x % m
```

[P3811 【模板】模意义下的乘法逆元 - 洛谷](https://www.luogu.com.cn/problem/P3811)

### 13.6.4 线性预处理 $1\sim N$ 逆元

$O(n)$ 批量求 $1,2,\dots,N$ 的逆元（模质数 $p$），公式：$\operatorname{inv}[i] = p - p/i\times \operatorname{inv}[p\bmod i]\bmod p$。

```python
def inv_range(n: int, p: int) -> list[int]:
    inv = [0] * (n + 1)
    inv[1] = 1
    for i in range(2, n + 1):
        inv[i] = p - p // i * inv[p % i] % p
    return inv
```

### 13.6.5 阶乘逆元

先求 $\operatorname{inv}[N!]$，再倒推 $\operatorname{inv}[(i-1)!] = \operatorname{inv}[i!]\times i \bmod p$。

```python
inv_fact = [0] * (n + 1)
inv_fact[n] = qpow(fact[n], p - 2, p)  # fact[n] 需预先计算
for i in range(n, 0, -1):
    inv_fact[i - 1] = inv_fact[i] * i % p
```

## 13.7 中国剩余定理（CRT）

### 13.7.1 CRT（模数互质）

求解同余方程组 $x\equiv a_i\pmod{m_i}$，其中 $m_i$ 两两互质。

设 $M=\prod m_i$，$M_i=M/m_i$，$t_i = M_i^{-1}\bmod m_i$，则：

$$x\equiv \sum a_i M_i t_i \pmod M$$

```python
def crt(a: list[int], m: list[int]) -> int:
    """模数 m[i] 两两互质，返回最小非负解 x"""
    M = 1
    for mi in m:
        M *= mi
    ans = 0
    for ai, mi in zip(a, m):
        Mi = M // mi
        ti = inv_exgcd(Mi % mi, mi)  # Mi 在模 mi 下的逆元
        ans = (ans + ai * Mi * ti) % M
    return ans
```

[P1495 【模板】中国剩余定理(CRT) / 曹冲养猪 - 洛谷](https://www.luogu.com.cn/problem/P1495)

### 13.7.2 扩展 CRT（模数不互质）

不要求 $m_i$ 互质，通过两两合并求解。

```python
def excrt(a: list[int], m: list[int]) -> int:
    """模数不一定互质，返回最小非负解 x（无解返回 -1）"""
    A, M = 0, 1  # 当前解 x ≡ A (mod M)
    for ai, mi in zip(a, m):
        g, x, y = exgcd(M, mi)
        if (ai - A) % g != 0:
            return -1  # 无解
        lcm = M // g * mi
        # x = x * (ai - A) // g % (mi // g)
        A = (A + M * ((ai - A) // g * x % (mi // g))) % lcm
        M = lcm
    return A
```

[P4777 【模板】扩展中国剩余定理(EXCRT) - 洛谷](https://www.luogu.com.cn/problem/P4777)

## 13.8 组合数取模

### 13.8.1 预处理阶乘与逆元求组合数

$n$ 范围较小时（$n\le 10^6$），$O(n)$ 预处理阶乘和阶乘逆元，$O(1)$ 查询。

$$C_n^m = \frac{n!}{m!(n-m)!}\bmod p$$

```python
class Combinatorics:
    def __init__(self, n: int, mod: int):
        self.mod = mod
        self.fact = [1] * (n + 1)
        self.inv_fact = [1] * (n + 1)
        for i in range(1, n + 1):
            self.fact[i] = self.fact[i - 1] * i % mod
        self.inv_fact[n] = qpow(self.fact[n], mod - 2, mod)
        for i in range(n, 0, -1):
            self.inv_fact[i - 1] = self.inv_fact[i] * i % mod

    def C(self, n: int, m: int) -> int:
        if m < 0 or m > n: return 0
        return self.fact[n] * self.inv_fact[m] % self.mod * self.inv_fact[n - m] % self.mod

    def A(self, n: int, m: int) -> int:
        if m < 0 or m > n: return 0
        return self.fact[n] * self.inv_fact[n - m] % self.mod
```

### 13.8.2 Lucas 定理

当 $n$ 极大但模数 $p$ 为**质数且不大**时（$p\le 10^5$）：

$$C_n^m\equiv C_{n/p}^{m/p}\times C_{n\bmod p}^{m\bmod p}\pmod p$$

```python
def lucas(n: int, m: int, p: int) -> int:
    """n, m 很大，p 是质数且较小时的 C(n,m) % p"""
    if m == 0:
        return 1
    comb = Combinatorics(p, p)  # 预处理到 p 即可
    return comb.C(n % p, m % p) * lucas(n // p, m // p, p) % p
```

[P3807 【模板】卢卡斯定理/Lucas 定理 - 洛谷](https://www.luogu.com.cn/problem/P3807)

> **组合模型选择**（何时用排列/组合/隔板法/卡特兰数等）详见 **[第17章 组合数学](#13-组合数学)**。

## 13.9 数论分块

### 13.9.1 基础数论分块

核心原理：$\lfloor n/i\rfloor$ 只有 $O(\sqrt{n})$ 种不同取值。对于一段连续区间 $[l,r]$ 值相同，右端点 $r = \lfloor n / \lfloor n/l\rfloor\rfloor$。

（1）求 $\sum_{i=1}^n \lfloor n/i\rfloor$

```python
def sum_floor(n: int) -> int:
    """sum_{i=1..n} floor(n/i)，O(sqrt(n))"""
    ans = 0
    l = 1
    while l <= n:
        val = n // l
        r = n // val          # 区间 [l, r] 内 floor(n/i) == val
        ans += (r - l + 1) * val
        l = r + 1
    return ans
```

（2）求 $\sum_{i=1}^n i\cdot\lfloor n/i\rfloor$

区间 $[l,r]$ 中 $\lfloor n/i\rfloor$ 相同，$i$ 的和为 $(l+r)\times(r-l+1)/2$。

```python
def sum_i_floor(n: int) -> int:
    """sum_{i=1..n} i * floor(n/i)，O(sqrt(n))"""
    ans = 0
    l = 1
    while l <= n:
        val = n // l
        r = n // val
        ans += (l + r) * (r - l + 1) // 2 * val
        l = r + 1
    return ans
```

（3）求 $\sum_{i=1}^{\min(n,m)} \lfloor n/i\rfloor \cdot \lfloor m/i\rfloor$（二维数论分块）

区间右端点为 $\min(\lfloor n/\lfloor n/l\rfloor\rfloor,\ \lfloor m/\lfloor m/l\rfloor\rfloor)$。

```python
def sum_floor_2d(n: int, m: int) -> int:
    """sum_{i=1..min(n,m)} floor(n/i) * floor(m/i)，O(sqrt(n+m))"""
    ans = 0
    l = 1
    while l <= min(n, m):
        r = min(n // (n // l), m // (m // l))
        ans += (r - l + 1) * (n // l) * (m // l)
        l = r + 1
    return ans
```

### 13.9.2 数论分块常见和式

| 和式 | 每段贡献 | 右端点 |
|------|----------|--------|
| $\sum \lfloor n/i\rfloor$ | $(r-l+1)\times val$ | $n/val$ |
| $\sum i\cdot\lfloor n/i\rfloor$ | $\frac{(l+r)(r-l+1)}{2}\times val$ | $n/val$ |
| $\sum \lfloor n/i\rfloor\cdot\lfloor m/i\rfloor$ | $(r-l+1)\times val_n\times val_m$ | $\min(n/val_n,\ m/val_m)$ |
| $\sum \lfloor k/i\rfloor$（余数求和） | — | 转化为 $k - i\cdot\lfloor k/i\rfloor$ |

### 13.9.3 典型应用

[P2261 [CQOI2007] 余数求和 - 洛谷](https://www.luogu.com.cn/problem/P2261)

$$\sum_{i=1}^n k\bmod i = \sum_{i=1}^n \left(k - i\cdot\left\lfloor\frac{k}{i}\right\rfloor\right) = nk - \sum_{i=1}^{\min(n,k)} i\cdot\left\lfloor\frac{k}{i}\right\rfloor$$

后半部分用数论分块 $O(\sqrt{k})$ 求解。

[P1403 [AHOI2005] 约数研究 - 洛谷](https://www.luogu.com.cn/problem/P1403) （$\sum_{i=1}^n d(i) = \sum_{i=1}^n \lfloor n/i\rfloor$，直接数论分块）

## 13.10 取整函数与取余

### 13.10.1 上下取整转换

```python
# 上取整（正数除法）
def ceil_div(a: int, b: int) -> int:
    """a/b 上取整，b > 0"""
    return (a + b - 1) // b

# 等价写法
import math
c = math.ceil(a / b)  # 注意浮点误差，整数建议用上式
```

### 13.10.2 取整不等式

| 不等式 | 条件 |
|--------|------|
| $\lfloor a/b\rfloor \ge c \iff a \ge bc$ | $b>0$ |
| $\lceil a/b\rceil \le c \iff a \le bc$ | $b>0$ |
| $x\bmod p < y\bmod p \iff$ 不能直接比较 | 模运算不保持序关系 |

### 13.10.3 取余性质

```python
# Python 的 % 结果符号与除数相同
# -7 % 3 = 2（非负余数）
# 7 % -3 = -2

# 获取 0~(m-1) 范围内的余数
def mod_pos(a: int, m: int) -> int:
    return (a % m + m) % m
```

## 13.11 和式运算

### 13.11.1 常见数列求和公式

| 数列 | 公式 | 复杂度 |
|------|------|--------|
| 等差数列 | $\sum_{i=1}^n i = \frac{n(n+1)}{2}$ | $O(1)$ |
| 平方和 | $\sum_{i=1}^n i^2 = \frac{n(n+1)(2n+1)}{6}$ | $O(1)$ |
| 立方和 | $\sum_{i=1}^n i^3 = \left(\frac{n(n+1)}{2}\right)^2$ | $O(1)$ |
| 等比数列 | $\sum_{i=0}^{n-1} ar^i = a\cdot\frac{r^n-1}{r-1}$（$r\neq 1$） | $O(\log n)$ 快速幂 |
| 调和数 | $H_n = \sum_{i=1}^n \frac{1}{i} \approx \ln n + \gamma + \frac{1}{2n}$ | $O(1)$ 近似 |

（1）等差数列求和

```python
def sum1(n: int) -> int:
    """1+2+...+n，O(1)"""
    return n * (n + 1) // 2

def sum_range(l: int, r: int) -> int:
    """l+(l+1)+...+r，O(1)"""
    return (l + r) * (r - l + 1) // 2
```

（2）平方和

```python
def sum2(n: int) -> int:
    """1^2+2^2+...+n^2，O(1)"""
    return n * (n + 1) * (2 * n + 1) // 6
```

（3）等比数列求和（模意义下）

```python
def geom_sum(a: int, r: int, n: int, mod: int) -> int:
    """a + ar + ar^2 + ... + ar^(n-1) mod p"""
    if r == 1:
        return a * n % mod
    # 公式: a * (r^n - 1) / (r - 1)
    num = (qpow(r, n, mod) - 1 + mod) % mod
    den = qpow(r - 1, mod - 2, mod)  # 费马小定理求逆元
    return a * num % mod * den % mod
```

### 13.11.2 交换求和次序

当 $\sum_i \sum_j f(i,j)$ 难以计算时，尝试交换 $\sum$ 的次序或改变枚举方式。

**常用变换**：
$$\sum_{i=1}^n \sum_{j=1}^i a_i b_j = \sum_{j=1}^n b_j \sum_{i=j}^n a_i$$

即：内层求和结果与索引范围有关时，交换次序以提取公因子。

**例题**：求 $\sum_{i=1}^n \sum_{j=1}^n \gcd(i,j)$，可转化为枚举 $d=\gcd(i,j)$：

$$\sum_{d=1}^n d \sum_{i=1}^{\lfloor n/d\rfloor} \sum_{j=1}^{\lfloor n/d\rfloor} [\gcd(i,j)=1]$$

再用莫比乌斯反演或欧拉函数化简。本质是改变求和维度——从枚举 $(i,j)$ 变为枚举 $\gcd$。

### 13.11.3 裂项相消

**思想**：将一项拆成差的形式，中间项相互抵消，只留首尾。

经典裂项：
$$\frac{1}{i(i+1)} = \frac{1}{i} - \frac{1}{i+1}$$

$$\frac{1}{i(i+k)} = \frac{1}{k}\left(\frac{1}{i} - \frac{1}{i+k}\right)$$

**应用**：$\sum_{i=1}^n \frac{1}{i(i+1)} = 1 - \frac{1}{n+1} = \frac{n}{n+1}$

### 13.11.4 常见数论和式与化简

（1）$\sum_{i=1}^n \gcd(i,n)$ 或 $\sum_{i=1}^n \sum_{j=1}^n \gcd(i,j)$：枚举 $\gcd$ + 欧拉函数。

（2）$\sum_{i=1}^n d(i)$（约数个数前缀和）$= \sum_{i=1}^n \lfloor n/i\rfloor$（直接数论分块）。

（3）$\sum_{i=1}^n \sigma(i)$（约数和前缀和）$= \sum_{i=1}^n i\cdot\lfloor n/i\rfloor$（数论分块）。

（4）$\sum_{i=1}^n \sum_{j=1}^n \operatorname{lcm}(i,j)$：$\frac{n(n+1)}{2}\sum_{d=1}^n d\cdot \varphi(d)$ 之类，需莫比乌斯反演（超出模板范围）。

### 13.11.5 调和级数枚举（倍数枚举）

$\sum_{i=1}^n \frac{n}{i} = O(n\log n)$，这是枚举倍数法的复杂度来源。

```python
# 枚举 i 的所有倍数 j=ki，总复杂度 O(n log n)
for i in range(1, n + 1):
    for j in range(i, n + 1, i):
        # j = i * k
        pass
```

常用于埃氏筛、批量求约数、莫比乌斯函数预处理等。

## 数论选型速记

| 需求 | 方法 | 复杂度 | 条件 |
|------|------|--------|------|
| 素数判定（小范围） | 试除法 | $O(\sqrt{n})$ | $n\le 10^{12}$ |
| 素数判定（大数） | Miller-Rabin | $O(k\log n)$ | 概率算法 |
| 筛素数 | 埃氏筛 / 欧拉筛 | $O(n\log\log n)$ / $O(n)$ | $n\le 10^7$ |
| 分解质因数 | 试除法 | $O(\sqrt{n})$ | $n\le 10^{12}$ |
| gcd / lcm | 欧几里得算法 | $O(\log n)$ | 任意整数 |
| 求解 ax+by=gcd | exgcd | $O(\log n)$ | 任意整数 |
| 快速幂 $a^b\bmod p$ | 二分快速幂 | $O(\log b)$ | 任意 |
| 线性递推加速 | 矩阵快速幂 | $O(m^3\log n)$ | 递推阶数 $m$ |
| 模质数逆元 | 费马小定理（快速幂） | $O(\log p)$ | $p$ 为质数 |
| 模任意数逆元 | exgcd | $O(\log m)$ | $\gcd(a,m)=1$ |
| 批量求 $1\sim N$ 逆元 | 线性递推 | $O(n)$ | 模数 $p$ 为质数 |
| 指数极大取模 | 欧拉降幂 | $O(\sqrt{m})$ | 需要 $\varphi(m)$ |
| 同余方程组 | CRT / exCRT | $O(n\log M)$ | 模数互质 / 任意 |
| 大 $n$ 小 $p$ 组合数 | Lucas 定理 | $O(p\log_p n)$ | $p$ 为质数 |
| 含 $\lfloor n/i\rfloor$ 和式 | 一维/二维数论分块 | $O(\sqrt{n})$ | 任意 $n$ |
| 等差数列/平方和/立方和 | 通项公式 | $O(1)$ | 公式直接代入 |
| 等比数列求和 | 快速幂+逆元 | $O(\log n)$ | 模意义下 |
| 含 $\gcd/\operatorname{lcm}$ 和式 | 枚举 $\gcd$ + 欧拉函数 | $O(\sqrt{n})$ 或 $O(n\log n)$ | 视具体形式 |

# 14 组合数学

> 组合数取模（$C_n^m\bmod p$）的计算方法见 **12.8 组合数取模**（预处理阶乘逆元 / Lucas 定理）。本章聚焦于如何将问题建模为组合计数。

## 14.1 基本原理

### 14.1.1 加法原理与乘法原理

| 原理 | 场景 | 运算 |
|------|------|------|
| 加法原理 | 分类完成（任选一种方式即可） | 各类方案数**相加** |
| 乘法原理 | 分步完成（每步都要做） | 各步方案数**相乘** |

### 14.1.2 排列数

从 $n$ 个不同元素中取出 $m$ 个**有序**排列（考虑顺序）。

$$A_n^m = P(n,m) = \frac{n!}{(n-m)!}$$

```python
def A(n: int, m: int) -> int:
    """排列数 A(n,m)，直接计算（m 较小时使用）"""
    if m > n: return 0
    res = 1
    for i in range(n, n - m, -1):
        res *= i
    return res
```

模意义下：调用 **12.8.1** 的 `Combinatorics` 类的 `A(n, m)` 方法。

### 14.1.3 组合数

从 $n$ 个不同元素中取出 $m$ 个**无序**组合（不考虑顺序）。

$$C_n^m = \binom{n}{m} = \frac{n!}{m!(n-m)!} = \frac{A_n^m}{m!}$$

（1）杨辉三角递推（$n\le 1000$，模任意数）

$$C_n^m = C_{n-1}^{m-1} + C_{n-1}^m$$

```python
def pascal(n: int) -> list[list[int]]:
    """杨辉三角：C[i][j] = C(i,j)"""
    C = [[0] * (n + 1) for _ in range(n + 1)]
    for i in range(n + 1):
        C[i][0] = C[i][i] = 1
        for j in range(1, i):
            C[i][j] = C[i - 1][j - 1] + C[i - 1][j]
    return C
```

（2）公式直接乘除（$m\le 20$，无需模数）

```python
def C_small(n: int, m: int) -> int:
    """直接乘除法计算 C(n,m)，适合 m 很小的情况"""
    if m > n - m:
        m = n - m  # C(n,m) = C(n, n-m)
    res = 1
    for i in range(1, m + 1):
        res = res * (n - m + i) // i
    return res
```

（3）模意义下大范围：调用 **12.8.1** 的预处理方法，$O(n)$ 预处理 + $O(1)$ 查询。

## 14.2 隔板法（Stars and Bars）

将 $n$ 个**相同**球放入 $k$ 个**不同**盒子。

| 模型 | 约束 | 公式 |
|------|------|------|
| 每盒至少 $1$ 个 | $x_i\ge 1$ | $\binom{n-1}{k-1}$ |
| 每盒至少 $0$ 个（可空） | $x_i\ge 0$ | $\binom{n+k-1}{k-1}$ |
| 每盒至少 $L$ 个 | $x_i\ge L$ | $\binom{n-kL+k-1}{k-1}$ |

> **本质**：求 $\sum_{i=1}^k x_i=n$ 的非负/正整数解组数。允许空盒时"先借 $k$ 个球"转化为正整解。

**典型场景**：多个相同元素分配到不同位置、不定方程非负整数解计数。

[P5520 [yLOI2019] 青原樱 - 洛谷](https://www.luogu.com.cn/problem/P5520) （不相邻排列，$\binom{n-m+1}{m}$）

## 14.3 二项式定理

$$(a+b)^n = \sum_{k=0}^n \binom{n}{k} a^{n-k} b^k$$

推论：
- 令 $a=b=1$：$\sum_{k=0}^n \binom{n}{k} = 2^n$（子集总数）
- 令 $a=1,b=-1$：$\sum_{k=0}^n (-1)^k\binom{n}{k} = 0$（$n\ge 1$）

## 14.4 常见组合恒等式

| 恒等式 | 公式 |
|--------|------|
| 对称性 | $\binom{n}{m}=\binom{n}{n-m}$ |
| 递推（杨辉三角） | $\binom{n}{m}=\binom{n-1}{m-1}+\binom{n-1}{m}$ |
| 吸收恒等式 | $m\binom{n}{m}=n\binom{n-1}{m-1}$ |
| 下指标求和 | $\sum_{k=0}^n \binom{n}{k}=2^n$ |
| 朱世杰恒等式（上指标求和） | $\sum_{k=m}^n \binom{k}{m}=\binom{n+1}{m+1}$ |
| 范德蒙卷积 | $\sum_{k=0}^r \binom{n}{k}\binom{m}{r-k}=\binom{n+m}{r}$ |

## 14.5 卡特兰数

### 14.5.1 公式

通项：$C_n = \frac{1}{n+1}\binom{2n}{n} = \binom{2n}{n} - \binom{2n}{n+1}$

递推：$C_0=1,\quad C_n = \frac{4n-2}{n+1}C_{n-1}$（大模数下用乘法逆元计算）

DP 递推（$O(n^2)$，不需逆元）：$C_n = \sum_{i=0}^{n-1} C_i\cdot C_{n-i-1}$

前几项：$1,1,2,5,14,42,132,429,1430,4862$

### 14.5.2 常见应用场景

| 场景 | 描述 |
|------|------|
| 合法括号序列 | $n$ 对括号的合法匹配方案数 |
| 出栈序列 | $n$ 个元素的栈混洗 / 出栈序列种数 |
| 二叉树的形态 | $n$ 个节点的不同二叉树形态数 |
| 网格不越对角线 | $n\times n$ 网格左下到右上不越过对角线的路径数 |
| 三角剖分 | 凸 $n+2$ 边形的三角形剖分方案数 |
| 圆上不相交弦 | 圆上 $2n$ 个点两两配对且弦不相交的方法数 |
| 找零问题 | $2n$ 人排队购票，$n$ 人持 5 元 $n$ 人持 10 元，初始无零钱 |

### 14.5.3 实现

```python
def catalan(n: int, mod: int) -> int:
    """卡特兰数第 n 项（模质数 p），调用组合数预处理"""
    comb = Combinatorics(2 * n, mod)
    return comb.C(2 * n, n) * qpow(n + 1, mod - 2, mod) % mod
```

[96. 不同的二叉搜索树 - 力扣（LeetCode）](https://leetcode.cn/problems/unique-binary-search-trees/)

[22. 括号生成 - 力扣（LeetCode）](https://leetcode.cn/problems/generate-parentheses/)

[1259. 不相交的握手 - 力扣（LeetCode）](https://leetcode.cn/problems/handshakes-that-dont-cross/)

[P1044 [NOIP2003 普及组] 栈 - 洛谷](https://www.luogu.com.cn/problem/P1044)

## 14.6 错位排列（Derangement）

$n$ 个元素的全错排：所有元素都不在原来位置的排列数。

递推：$D_0=1,\ D_1=0,\ D_n = (n-1)(D_{n-1}+D_{n-2})$

通项：$D_n = n!\sum_{k=0}^n \frac{(-1)^k}{k!} = \left\lfloor\frac{n!}{e} + 0.5\right\rfloor$

```python
def derangement(n: int, mod: int) -> list[int]:
    """返回 D[0]~D[n]，模 mod"""
    D = [0] * (n + 1)
    D[0] = 1
    if n >= 1: D[1] = 0
    for i in range(2, n + 1):
        D[i] = (i - 1) * (D[i - 1] + D[i - 2]) % mod
    return D
```

[P1595 信封问题 - 洛谷](https://www.luogu.com.cn/problem/P1595)

[634. 寻找数组的错位排列 - 力扣（LeetCode）](https://leetcode.cn/problems/find-the-derangement-of-an-array/)

## 14.7 斯特林数

### 14.7.1 第二类斯特林数 $S(n,k)$

将 $n$ 个**不同**元素划分为 $k$ 个**非空**子集（子集之间无序）。

递推：$S(n,k) = k\cdot S(n-1,k) + S(n-1, k-1)$

- 第 $n$ 个元素单独成一组：$S(n-1,k-1)$
- 第 $n$ 个元素放入已有的 $k$ 组之一：$k\cdot S(n-1,k)$

```python
def stirling2(n: int, k: int, mod: int) -> int:
    """第二类斯特林数 S(n,k) mod p"""
    S = [[0] * (k + 1) for _ in range(n + 1)]
    S[0][0] = 1
    for i in range(1, n + 1):
        for j in range(1, min(i, k) + 1):
            S[i][j] = (j * S[i - 1][j] + S[i - 1][j - 1]) % mod
    return S[n][k]
```

[P1655 小朋友的球 - 洛谷](https://www.luogu.com.cn/problem/P1655)

### 14.7.2 第一类斯特林数 $s(n,k)$

将 $n$ 个不同元素组成 $k$ 个**圆排列**。

递推：$s(n,k) = s(n-1,k-1) + (n-1)\cdot s(n-1,k)$

## 14.8 容斥原理

### 14.8.1 基本形式

$$\left|\bigcup_{i=1}^{n} A_i \right| = \sum_{i} |A_i| - \sum_{i<j} |A_i \cap A_j| + \sum_{i<j<k} |A_i \cap A_j \cap A_k| - \cdots$$

奇数个交**加**，偶数个交**减**。

### 14.8.2 补集技巧

「至少有一种满足」=「总方案数 $-$ 一种都不满足的方案数」

当需要排除的状态数量较少时（$k\le 20$），枚举子集容斥：

```python
def inclusion_exclusion(n: int) -> int:
    """二进制枚举子集实现容斥（k 个约束条件）"""
    ans = 0
    for mask in range(1, 1 << k):
        bits = mask.bit_count()
        ways = count_intersection(mask)  # 同时满足 mask 中所有方案的计数
        if bits & 1:
            ans += ways  # 奇数加
        else:
            ans -= ways  # 偶数减
    return total - ans  # 或直接 ans（取决于求并集还是补集）
```

[1201. 丑数 III - 力扣（LeetCode）](https://leetcode.cn/problems/ugly-number-iii/) （用容斥求 1~n 能被 a/b/c 中至少一个整除的个数）

[878. 第 N 个神奇数字 - 力扣（LeetCode）](https://leetcode.cn/problems/nth-magical-number/) （二分 + 容斥）

### 14.8.3 常见容斥模型

（1）多个互质数的倍数计数：奇数个交的 lcm 加，偶数个交的 lcm 减。

（2）错排的容斥推导：$D_n$ = 全排列 − 至少有 1 个不动点的方案（容斥后即得通项公式）。

## 14.9 鸽巢原理 / 抽屉原理

$n+1$ 个元素放入 $n$ 个集合，必有一个集合至少含 $2$ 个元素。

推广：$m$ 个元素放入 $n$ 个集合，必有一个集合至少含 $\lceil m/n\rceil$ 个元素。

**竞赛常见形式**：子序列和问题——任意 $n$ 个整数必存在一段连续子序列的和被 $n$ 整除（前缀和 + 鸽巢）。证明：$n$ 个前缀和 $\bmod n$，共 $n$ 种可能（$0\sim n-1$），若出现 $0$ 则直接整除，否则有两个同余数相减被 $n$ 整除。

## 14.10 可重复元素的排列与组合

### 14.10.1 多重排列

$n$ 个元素中，$n_1$ 个相同的类型1，$n_2$ 个相同的类型2，……（$\sum n_i=n$），排列方案数：

$$\frac{n!}{n_1!\ n_2!\ \cdots}$$

### 14.10.2 可重复组合

从 $n$ 种元素中选取 $k$ 个（每种无限供应），方案数：$\binom{n+k-1}{k}$（等价于隔板法允空）。

## 14.11 常用数列取值速查

| $n$ | 卡特兰 $C_n$ | 错排 $D_n$ | $n$ | 卡特兰 $C_n$ | 错排 $D_n$ |
|-----|-------------|-----------|-----|-------------|-----------|
| 1 | 1 | 0 | 7 | 429 | 1854 |
| 2 | 2 | 1 | 8 | 1430 | 14833 |
| 3 | 5 | 2 | 9 | 4862 | 133496 |
| 4 | 14 | 9 | 10 | 16796 | 1334961 |
| 5 | 42 | 44 | 11 | 58786 | 14684570 |
| 6 | 132 | 265 | 12 | 208012 | 176214841 |

## 组合数学选型速记

| 题面特征 | 模型 | 公式 / 方法 |
|----------|------|-------------|
| 括号匹配 / 出栈序列 / 二叉树形态 | 卡特兰数 | $C_n=\frac{1}{n+1}\binom{2n}{n}$ |
| 元素不能回原位 | 错排 | $D_n=(n-1)(D_{n-1}+D_{n-2})$ |
| 分物品，每份至少/至多 | 隔板法 | $\binom{n-1}{k-1}$ / $\binom{n+k-1}{k-1}$ |
| 「至少一个满足」条件数 ≤ 20 | 容斥原理 | 子集枚举奇数加偶数减 |
| $n+1$ 个放 $n$ 个 | 鸽巢原理 | 必有一个 ≥ 2 |
| 相同物品分不同组 | 隔板法 or 可重组合 | 视是否有空盒 |
| 不同物品分相同组（非空） | 第二类斯特林数 | $S(n,k)=kS(n-1,k)+S(n-1,k-1)$ |
| 大量 $C_n^m$ 查询 | 预处理阶乘逆元 | 见 12.8.1 |
| $n$ 极大 $m$ 小的组合数 | 直接乘积法 | $C(n,m)$ 公式乘除 |
| $p$ 不大 + $n$ 极大 | Lucas 定理 | 见 12.8.2 |

[62. 不同路径 - 力扣（LeetCode）](https://leetcode.cn/problems/unique-paths/) （网格路径计数 = $C_{m+n-2}^{m-1}$）

[357. 统计各位数字都不同的数字个数 - 力扣（LeetCode）](https://leetcode.cn/problems/count-numbers-with-unique-digits/) （排列组合）

[1641. 统计字典序元音字符串的数目 - 力扣（LeetCode）](https://leetcode.cn/problems/count-sorted-vowel-strings/) （可重组合 $\binom{n+4}{4}$）

# 15 位运算

## 15.1 基础位运算操作

| 操作 | 运算 | 说明 |
|------|------|------|
| 取第 $i$ 位 | `(x >> i) & 1` | $i$ 从 $0$ 开始 |
| 把第 $i$ 位置为 $1$ | `x \| (1 << i)` | 或运算 |
| 把第 $i$ 位置为 $0$ | `x & ~(1 << i)` | 与取反 |
| 翻转第 $i$ 位 | `x ^ (1 << i)` | 异或 |
| 获取最低位的 $1$（lowbit） | `x & -x` | 树状数组核心 |
| 消去最低位的 $1$ | `x & (x - 1)` | Brian Kernighan |
| 判断奇偶 | `x & 1` | 1 为奇数，0 为偶数 |
| 乘 $2^k$ | `x << k` | 左移 |
| 整除 $2^k$ | `x >> k` | 右移（向下取整） |

```python
x = 0b10110  # 22
# 取第 i 位
bit2 = (x >> 2) & 1  # 1（第2位）
# 把第 i 位置为 1
x |= 1 << 0          # bit0 置1 → 0b10111 (23)
# 把第 i 位置为 0
x &= ~(1 << 2)       # bit2 清零 → 0b10011 (19)
# 翻转第 i 位
x ^= 1 << 1          # bit1 翻转 → 0b10001 (17)
# lowbit：取最低位的 1
lb = x & -x          # 0b10001 → lb = 1
# 消去最低位的 1
x &= x - 1           # 0b10001 → 0b10000 (16)
```

## 15.2 常用位运算技巧

### 15.2.1 lowbit

取二进制最低位的 $1$ 所代表的值，树状数组的核心操作。

```python
def lowbit(x: int) -> int:
    """返回 x 的最低有效位（lowbit），如 lowbit(12)=lowbit(0b1100)=4"""
    return x & -x
```

[307. 区域和检索 - 数组可修改 - 力扣（LeetCode）](https://leetcode.cn/problems/range-sum-query-mutable/) （树状数组模板题）

### 15.2.2 消去最低位的1（Brian Kernighan 算法）

```python
x = 0b10100  # 20
x &= x - 1   # 消去最低位的1 → 0b10000 (16)
```

### 15.2.3 判断2的幂

$2$ 的幂满足：二进制只有 $1$ 个 $1$。

```python
def is_power_of_two(n: int) -> bool:
    return n > 0 and (n & (n - 1)) == 0
```

[231. 2 的幂 - 力扣（LeetCode）](https://leetcode.cn/problems/power-of-two/)

### 15.2.4 统计二进制中1的个数（popcount）

（1）Brian Kernighan 算法（循环消去最低位1）

```python
def popcount(x: int) -> int:
    cnt = 0
    while x:
        x &= x - 1
        cnt += 1
    return cnt
```

（2）Python 内置方法（推荐）

```python
cnt = x.bit_count()  # Python 3.8+ → int.bit_count()
```

[191. 位1的个数 - 力扣（LeetCode）](https://leetcode.cn/problems/number-of-1-bits/)

[338. 比特位计数 - 力扣（LeetCode）](https://leetcode.cn/problems/counting-bits/) （DP + lowbit：`dp[i] = dp[i >> 1] + (i & 1)`)

### 15.2.5 异或交换两数

无需临时变量交换两个整数的值。

```python
a ^= b
b ^= a
a ^= b
```

### 15.2.6 判断是否有两个连续的1

```python
# 为 True 表示没有两个连续的 1
(s & (s >> 1)) == 0
# 等价写法
(s & (s << 1)) == 0
```

### 15.2.7 加减法与位运算的关系

（1）加法拆解：$a + b = (a \oplus b) + 2 \times (a \mathbin{\&} b)$

> 异或 = 无进位加法，`(a & b) << 1` = 进位。

（2）用位运算实现加法

```python
def get_sum(a: int, b: int) -> int:
    """不用 + 号实现加法"""
    MASK = 0xFFFFFFFF
    while b:
        carry = ((a & b) << 1) & MASK
        a = (a ^ b) & MASK
        b = carry
    return a if a <= 0x7FFFFFFF else ~(a ^ MASK)
```

[371. 两整数之和 - 力扣（LeetCode）](https://leetcode.cn/problems/sum-of-two-integers/)

（3）已知和与异或，求两数：若 $S = A+B$，$X = A\oplus B$，则 $A\&B = \frac{S-X}{2}$（要求 $S-X\ge 0$ 且为偶数）。

### 15.2.8 二进制长度

```python
n = num.bit_length()  # 二进制表示的位数（不含前导零）
```

### 15.2.9 十进制长度

```python
import math
m = int(math.log10(n + 1)) + 1
```

## 15.3 集合与位运算（状态压缩）

把整数看作集合：第 $i$ 位为 $1$ 表示元素 $i$ 在集合中，最大二进制长度为 $N$。

| 集合操作 | 位运算 |
|----------|--------|
| 全集 | `(1 << N) - 1` |
| 补集 | `~A & ((1 << N) - 1)` |
| 添加元素 $i$ | `A \| (1 << i)` |
| 删除元素 $i$ | `A & ~(1 << i)` |
| 删除元素（确认在集合中） | `A ^ (1 << i)` |
| 判断元素 $i$ 是否属于集合 | `(A >> i) & 1` |
| 删除最小元素（消去最低位1） | `A & (A - 1)` |
| 差集（A 有 B 无） | `A & ~B` |
| 对称差 | `A ^ B` |
| 判断 $A \subseteq B$ | `A & B == A` |
| 交集 | `A & B` |
| 并集 | `A \| B` |

### 15.3.1 枚举所有子集

降序遍历 mask 的所有非空子集，复杂度 $O(3^n)$（子集DP常用）。

```python
sub = mask
while sub:
    # 处理子集 sub
    sub = (sub - 1) & mask
# sub == 0 时退出，空集单独处理
```

（1）预处理所有子集的和

```python
from collections import defaultdict
sum_ = defaultdict(int)
for i, x in enumerate(nums):
    for s in range(1 << i):
        sum_[(1 << i) | s] = sum_[s] + x
```

（2）枚举所有子集（完整含空集）

```python
n = len(nums)
for mask in range(1 << n):
    # mask 即一个子集，第 i 位为 1 表示选择 nums[i]
    pass
```

[78. 子集 - 力扣（LeetCode）](https://leetcode.cn/problems/subsets/)

### 15.3.2 Gosper's Hack：枚举大小恰好为 $k$ 的子集

当需要枚举恰好包含 $k$ 个 $1$ 的子集时，Gosper's Hack 在 $O(1)$ 跳到下一个等大小子集。

```python
def gospers_hack(k: int, n: int):
    """枚举 n 位中恰好有 k 个 1 的所有子集（从小到大）"""
    if k == 0:
        yield 0
        return
    subset = (1 << k) - 1          # 初始：最低 k 位全为 1
    limit = 1 << n
    while subset < limit:
        yield subset
        lb = subset & -subset       # 1. lowbit：最低位的 1
        x = subset + lb             # 2. 将最低连续 1 段进位
        # 3. 将多余的 1 移到最低位
        subset = ((subset ^ x) // lb >> 2) | x
```

[2397. 被列覆盖的最多行数 - 力扣（LeetCode）](https://leetcode.cn/problems/maximum-rows-covered-by-columns/)

[77. 组合 - 力扣（LeetCode）](https://leetcode.cn/problems/combinations/) （`k` 个 1 的子集即组合）

## 15.4 异或性质与应用

### 15.4.1 异或核心性质

| 性质 | 表达式 | 应用 |
|------|--------|------|
| 自反性 | $a \oplus a = 0$ | 重复元素抵消 |
| 恒等性 | $a \oplus 0 = a$ | 初值可用 $0$ |
| 交换律/结合律 | $a \oplus b \oplus c = c \oplus a \oplus b$ | 任意顺序 |
| 逆运算 | 若 $a \oplus x = b$，则 $x = a \oplus b$ | 等式两边同异或 |

### 15.4.2 只出现一次的数字

经典题型：数组中一个数出现奇数次，其余出现偶数次 $\rightarrow$ 全部异或。

```python
def single_number(nums: list[int]) -> int:
    res = 0
    for x in nums:
        res ^= x
    return res
```

[136. 只出现一次的数字 - 力扣（LeetCode）](https://leetcode.cn/problems/single-number/)

延伸：若有两个数各出现一次，其余出现两次，则全体异或得到 $a \oplus b$，取 lowbit 分组后分别异或。

```python
def single_number_two(nums: list[int]) -> list[int]:
    xor = 0
    for x in nums:
        xor ^= x
    lb = xor & -xor               # 取 a 与 b 不同的最低位用于分组
    a = b = 0
    for x in nums:
        if x & lb:
            a ^= x
        else:
            b ^= x
    return [a, b]
```

[260. 只出现一次的数字 III - 力扣（LeetCode）](https://leetcode.cn/problems/single-number-iii/)

### 15.4.3 前缀异或和

利用 $a \oplus a = 0$ 的抵消性质，区间 $[l, r]$ 异或和 $= pre[r+1] \oplus pre[l]$。

```python
pre = [0] * (n + 1)
for i in range(n):
    pre[i + 1] = pre[i] ^ nums[i]

# 查询闭区间 [l, r]（0基）的异或和
def query(l: int, r: int) -> int:
    return pre[r + 1] ^ pre[l]
```

[1310. 子数组异或查询 - 力扣（LeetCode）](https://leetcode.cn/problems/xor-queries-of-a-subarray/)

[2588. 统计美丽子数组数目 - 力扣（LeetCode）](https://leetcode.cn/problems/count-the-number-of-beautiful-subarrays/) （异或为 0 $\leftrightarrow$ prefix 相等）

## 15.5 拆位与试填

### 15.5.1 拆位贡献法

核心思想：AND/OR/XOR 各位独立，逐位统计每一位上 $1$ 的个数，计算该位对答案的贡献。

（1）求所有数对的异或和（每个 bit 独立统计）

```python
def pair_xor_sum(nums: list[int]) -> int:
    """所有 (i,j) 对的 nums[i]^nums[j] 之和"""
    ans, n = 0, len(nums)
    for b in range(31):
        cnt1 = sum((x >> b) & 1 for x in nums)
        cnt0 = n - cnt1
        ans += cnt1 * cnt0 * (1 << b)
    return ans
```

（2）求所有子数组按位或的不同值个数（LogTrick）

子数组越长，OR/AND 单调（OR 不降，AND 不增），因此每个位置为右端点的不同 OR/AND 值只有 $O(\log U)$ 种。

```python
def subarray_or_distinct(nums: list[int]) -> int:
    """统计所有子数组 OR 值的不同种类数"""
    seen = set()
    cur = set()  # 以当前位置为右端点的所有 OR 值
    for x in nums:
        cur = {x | v for v in cur} | {x}
        seen |= cur
    return len(seen)
```

[898. 子数组按位或操作 - 力扣（LeetCode）](https://leetcode.cn/problems/bitwise-ors-of-subarrays/)

### 15.5.2 试填法（逐位贪心）

**核心思想**：高位 $1$ 的权重大于所有低位之和（$2^k > \sum_{i=0}^{k-1} 2^i$），因此从高位向低位逐位尝试置 $1$，能用则保留。

（1）求数组中两个数的最大异或值

```python
def find_maximum_xor(nums: list[int]) -> int:
    n = max(nums).bit_length()
    res = mask = 0
    for b in range(n - 1, -1, -1):
        mask |= 1 << b
        s, tmp = set(), res | (1 << b)
        for x in nums:                          # x ^ a = tmp → a = tmp ^ x
            x &= mask
            if tmp ^ x in s:
                res = tmp
                break
            s.add(x)
    return res
```

[421. 数组中两个数的最大异或值 - 力扣（LeetCode）](https://leetcode.cn/problems/maximum-xor-of-two-numbers-in-an-array/)

（2）通用试填模板

```python
mask = res = 0
for b in range(max_bit, -1, -1):
    mask |= 1 << b
    if feasible(res | (1 << b)):  # 这一位能设为 1 吗？
        res |= 1 << b             # 能就保留
    # 不能则该位保持 0，继续下一位
```

（3）最小化剩余元素或值（含约束）

[3022. 给定操作次数内使剩余元素的或值最小 - 力扣（LeetCode）](https://leetcode.cn/problems/minimize-or-of-remaining-elements-using-operations/)

```python
def min_or_after_operations(nums: list[int], k: int) -> int:
    n = max(nums).bit_length()
    mask = res = 0
    for b in range(n, -1, -1):
        mask |= 1 << b
        cur = -1   # 全1初始（-1 的二进制补码全为1）
        cnt = 0
        for x in nums:
            cur &= x & mask
            if cur > 0:
                cnt += 1
            else:
                cur = -1  # 重置
        if cnt > k:                 # 需要 > k 段 → 必须消耗这一位
            mask &= ~(1 << b)
            res |= 1 << b
    return res
```

### 15.5.3 加法与位运算恒等式

常用恒等式帮助简化推导：

| 恒等式 | 说明 |
|--------|------|
| $a+b = (a\oplus b) + 2(a\mathbin{\&}b)$ | 加法 = 无进位加 + 进位 |
| $a\oplus b = (a\mid b) - (a\mathbin{\&}b)$ | 异或 = 或 - 与 |
| $a\mid b = (a\oplus b) + (a\mathbin{\&}b)$ | 或 = 异或 + 与 |
| $\lvert a-b\rvert \le a\oplus b \le a+b$ | 不等式放缩 |

## 15.6 状态压缩 DP

当问题涉及集合选择（$n \le 20$），可用二进制表示已选/未选状态。

（1）旅行商问题（TSP）——状态压缩 DP 模板

```python
# dp[mask][i]: 已访问城市集合为 mask，当前在城市 i 的最短路径
# 转移: dp[mask|(1<<j)][j] = min(dp[mask|(1<<j)][j], dp[mask][i] + dist[i][j])

n = len(dist)
INF = float('inf')
dp = [[INF] * n for _ in range(1 << n)]
dp[1][0] = 0  # 从城市 0 出发

for mask in range(1 << n):
    for i in range(n):
        if not (mask >> i) & 1 or dp[mask][i] == INF:
            continue
        for j in range(n):
            if (mask >> j) & 1:
                continue
            new_mask = mask | (1 << j)
            dp[new_mask][j] = min(dp[new_mask][j], dp[mask][i] + dist[i][j])

# 最终答案：走完所有城市回到起点的最短路径
ans = min(dp[(1 << n) - 1][i] + dist[i][0] for i in range(n))
```

[943. 最短超级串 - 力扣（LeetCode）](https://leetcode.cn/problems/find-the-shortest-superstring/) （TSP 变种）

（2）状态压缩判断相邻位无冲突（如不相邻座位问题）

```python
# 判断 mask 是否有相邻的 1
def no_adjacent(mask: int) -> bool:
    return (mask & (mask >> 1)) == 0

# 枚举所有合法状态
valid_states = []
for mask in range(1 << n):
    if no_adjacent(mask):
        valid_states.append(mask)
```

[1349. 参加考试的最大学生数 - 力扣（LeetCode）](https://leetcode.cn/problems/maximum-students-taking-exam/)

[526. 优美的排列 - 力扣（LeetCode）](https://leetcode.cn/problems/beautiful-arrangement/)

## 15.7 位运算避坑指南

1. **运算符优先级**：位运算优先级低于 `==`、`!=`、`<` 等比较运算符，务必加括号：`(x & 1) == 0` 而非 `x & 1 == 0`。
2. **移位溢出**：`1 << 32` 在 Python 中安全（大整数），但在 C/C++ 中是未定义行为，需用 `1LL << k`。
3. **取反陷阱**：Python 中 `~x = -x-1`（无限精度补码），想取低 $N$ 位用 `~x & ((1 << N) - 1)`。
4. **异或优先级**：`a ^ b ^ c` 从左到右结合，没问题，但和比较运算混用时务必加括号。

## 位运算选型速记

| 需求 | 方法 |
|------|------|
| 自反抵消/出现次数 | 异或 `^` |
| 枚举子集 | `sub = (sub-1) & mask` |
| 枚举 $k$ 元素子集 | Gosper's Hack |
| 逐位独立统计 | 拆位贡献法 |
| 最值 + 位限制 | 试填法（高位到低位贪心） |
| $n\le 20$ 的集合问题 | 状态压缩 DP |
| 区间异或和 | 前缀异或和 |
| 子数组 OR/AND 值种类数 | LogTrick（单调性） |

# 16 数据结构

> 栈 / 队列 / deque / 哈希表 / 堆的 Python 内置 API 见**第1章**；字典树见 **3.6**；单调栈见 **12.1**；优先队列见 **12.2**。本章聚焦于竞赛中常用的**自定义数据结构**实现。

## 16.1 并查集（Disjoint Set Union）

### 16.1.1 基础并查集

维护元素的分组关系，支持：查找所属组（`find`）、合并两组（`union`）、判断是否同组。

时间复杂度：均摊近乎 $O(1)$（路径压缩 + 按秩合并）。

```python
class DSU:
    def __init__(self, n: int):
        self.parent = list(range(n))
        self.rank = [0] * n          # 按秩合并
        self.sz = [1] * n            # 集合大小（可选）

    def find(self, x: int) -> int:
        """查找 x 的根，路径压缩"""
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x: int, y: int) -> bool:
        """合并 x 和 y，返回 False 表示已在同一集合"""
        rx, ry = self.find(x), self.find(y)
        if rx == ry:
            return False
        # 按秩合并：矮树挂高树下
        if self.rank[rx] < self.rank[ry]:
            rx, ry = ry, rx
        self.parent[ry] = rx
        if self.rank[rx] == self.rank[ry]:
            self.rank[rx] += 1
        self.sz[rx] += self.sz[ry]
        return True

    def same(self, x: int, y: int) -> bool:
        return self.find(x) == self.find(y)

    def size(self, x: int) -> int:
        return self.sz[self.find(x)]
```

[P3367 【模板】并查集 - 洛谷](https://www.luogu.com.cn/problem/P3367)

[990. 等式方程的可满足性 - 力扣（LeetCode）](https://leetcode.cn/problems/satisfiability-of-equality-equations/)

[547. 省份数量 - 力扣（LeetCode）](https://leetcode.cn/problems/number-of-provinces/)

### 16.1.2 带权并查集

在并查集边上维护**权值**（如距离、倍数关系），`find` 时同步更新。

```python
class WeightedDSU:
    """带权并查集：维护每个节点到父节点的权值"""
    def __init__(self, n: int):
        self.parent = list(range(n))
        self.weight = [0] * n   # weight[x] = x 到 parent[x] 的权值

    def find(self, x: int) -> int:
        if self.parent[x] != x:
            root = self.find(self.parent[x])
            self.weight[x] += self.weight[self.parent[x]]
            self.parent[x] = root
        return self.parent[x]

    def union(self, x: int, y: int, w: int) -> bool:
        """合并 x 和 y，满足 weight[y] - weight[x] = w"""
        rx, ry = self.find(x), self.find(y)
        if rx == ry:
            return self.weight[y] - self.weight[x] == w  # 检查一致性
        self.parent[ry] = rx
        self.weight[ry] = self.weight[x] + w - self.weight[y]
        return True

    def diff(self, x: int, y: int) -> int:
        """查询 y 到 x 的差值（需在同一集合）"""
        self.find(x), self.find(y)
        return self.weight[y] - self.weight[x]
```

[399. 除法求值 - 力扣（LeetCode）](https://leetcode.cn/problems/evaluate-division/) （倍数关系的带权并查集）

## 16.2 树状数组（Fenwick Tree / BIT）

### 16.2.1 单点修改 + 区间查询

最基础的形式，所有操作 $O(\log n)$。

```python
class BIT:
    """树状数组：单点加法 + 前缀和查询"""
    def __init__(self, n: int):
        self.n = n
        self.tree = [0] * (n + 1)

    def add(self, i: int, delta: int) -> None:
        """位置 i（1下标）加 delta"""
        while i <= self.n:
            self.tree[i] += delta
            i += i & -i

    def sum(self, i: int) -> int:
        """前缀和 [1..i]"""
        s = 0
        while i > 0:
            s += self.tree[i]
            i -= i & -i
        return s

    def query(self, l: int, r: int) -> int:
        """区间和 [l..r]（1下标闭区间）"""
        return self.sum(r) - self.sum(l - 1)
```

[P3374 【模板】树状数组 1 - 洛谷](https://www.luogu.com.cn/problem/P3374)

[307. 区域和检索 - 数组可修改 - 力扣（LeetCode）](https://leetcode.cn/problems/range-sum-query-mutable/)

### 16.2.2 差分实现区间修改 + 单点查询

维护**差分数组**的 BIT：区间 $[l,r]$ 加 $v$ → `add(l, v)` + `add(r+1, -v)`，单点 $i$ 的值 = `sum(i)`。

```python
class BITRange:
    """树状数组 区间修改 + 单点查询（差分）"""
    def __init__(self, n: int):
        self.n = n
        self.bit = BIT(n)

    def range_add(self, l: int, r: int, delta: int) -> None:
        """区间 [l,r]（1下标闭区间）加 delta"""
        self.bit.add(l, delta)
        self.bit.add(r + 1, -delta)

    def point_query(self, i: int) -> int:
        """查询位置 i 的值"""
        return self.bit.sum(i)
```

[P3368 【模板】树状数组 2 - 洛谷](https://www.luogu.com.cn/problem/P3368)

### 16.2.3 区间修改 + 区间查询（双树状数组）

需要两个 BIT 分别维护差分数组 $d_i$ 和 $i\cdot d_i$。

前缀和公式：$\sum_{i=1}^k a_i = \sum_{i=1}^k d_i\times(k+1) - \sum_{i=1}^k i\cdot d_i$

```python
class BITRangeBoth:
    """双树状数组：区间修改 + 区间查询"""
    def __init__(self, n: int):
        self.n = n
        self.d = BIT(n)     # 差分数组 d[i]
        self.id = BIT(n)    # i * d[i]

    def _add(self, i: int, delta: int) -> None:
        self.d.add(i, delta)
        self.id.add(i, i * delta)

    def range_add(self, l: int, r: int, delta: int) -> None:
        """区间 [l,r] 加 delta"""
        self._add(l, delta)
        self._add(r + 1, -delta)

    def _pref(self, k: int) -> int:
        if k <= 0: return 0
        return self.d.sum(k) * (k + 1) - self.id.sum(k)

    def range_query(self, l: int, r: int) -> int:
        """查询区间 [l,r] 的和"""
        return self._pref(r) - self._pref(l - 1)
```

[P3373 【模板】线段树 2 - 洛谷](https://www.luogu.com.cn/problem/P3373) （含乘法标记，建议改用线段树）

## 16.3 线段树（Segment Tree）

### 16.3.1 单点修改 + 区间查询

单点操作 $O(\log n)$，区间操作 $O(\log n)$。适合维护**可合并**的信息（和/最大/最小/gcd 等）。

```python
class SegTree:
    """线段树：单点修改 + 区间查询（维护区间和）"""
    def __init__(self, nums: list[int]):
        self.n = len(nums)
        self.tree = [0] * (4 * self.n)
        self._build(nums, 1, 0, self.n - 1)

    def _build(self, nums, node, l, r):
        if l == r:
            self.tree[node] = nums[l]
            return
        mid = (l + r) // 2
        self._build(nums, node * 2, l, mid)
        self._build(nums, node * 2 + 1, mid + 1, r)
        self.tree[node] = self.tree[node * 2] + self.tree[node * 2 + 1]

    def update(self, idx: int, val: int, node=1, l=0, r=None):
        """单点修改：nums[idx] = val"""
        if r is None:
            r = self.n - 1
        if l == r:
            self.tree[node] = val
            return
        mid = (l + r) // 2
        if idx <= mid:
            self.update(idx, val, node * 2, l, mid)
        else:
            self.update(idx, val, node * 2 + 1, mid + 1, r)
        self.tree[node] = self.tree[node * 2] + self.tree[node * 2 + 1]

    def query(self, ql: int, qr: int, node=1, l=0, r=None) -> int:
        """区间查询 [ql, qr] 的和"""
        if r is None:
            r = self.n - 1
        if ql <= l and r <= qr:
            return self.tree[node]
        mid = (l + r) // 2
        ans = 0
        if ql <= mid:
            ans += self.query(ql, qr, node * 2, l, mid)
        if qr > mid:
            ans += self.query(ql, qr, node * 2 + 1, mid + 1, r)
        return ans
```

### 16.3.2 区间修改 + 区间查询（Lazy Tag）

```python
class SegTreeLazy:
    """线段树：区间加法 + 区间和查询（lazy 标记）"""
    def __init__(self, nums: list[int]):
        self.n = len(nums)
        self.tree = [0] * (4 * self.n)
        self.lazy = [0] * (4 * self.n)
        self._build(nums, 1, 0, self.n - 1)

    def _build(self, nums, node, l, r):
        if l == r:
            self.tree[node] = nums[l]
            return
        mid = (l + r) // 2
        self._build(nums, node * 2, l, mid)
        self._build(nums, node * 2 + 1, mid + 1, r)
        self.tree[node] = self.tree[node * 2] + self.tree[node * 2 + 1]

    def _push_down(self, node, l, r):
        if self.lazy[node] == 0:
            return
        mid = (l + r) // 2
        val = self.lazy[node]
        lc, rc = node * 2, node * 2 + 1
        self.tree[lc] += val * (mid - l + 1)
        self.tree[rc] += val * (r - mid)
        self.lazy[lc] += val
        self.lazy[rc] += val
        self.lazy[node] = 0

    def range_add(self, ql: int, qr: int, val: int, node=1, l=0, r=None):
        """区间 [ql, qr] 加 val"""
        if r is None:
            r = self.n - 1
        if ql <= l and r <= qr:
            self.tree[node] += val * (r - l + 1)
            self.lazy[node] += val
            return
        self._push_down(node, l, r)
        mid = (l + r) // 2
        if ql <= mid:
            self.range_add(ql, qr, val, node * 2, l, mid)
        if qr > mid:
            self.range_add(ql, qr, val, node * 2 + 1, mid + 1, r)
        self.tree[node] = self.tree[node * 2] + self.tree[node * 2 + 1]

    def query(self, ql: int, qr: int, node=1, l=0, r=None) -> int:
        """区间 [ql, qr] 的和"""
        if r is None:
            r = self.n - 1
        if ql <= l and r <= qr:
            return self.tree[node]
        self._push_down(node, l, r)
        mid = (l + r) // 2
        ans = 0
        if ql <= mid:
            ans += self.query(ql, qr, node * 2, l, mid)
        if qr > mid:
            ans += self.query(ql, qr, node * 2 + 1, mid + 1, r)
        return ans
```

[P3372 【模板】线段树 1 - 洛谷](https://www.luogu.com.cn/problem/P3372)

### 16.3.3 线段树常见变种

| 变种 | 特点 | 场景 |
|------|------|------|
| 动态开点 | 不预分配 4N，用到再创建节点 | 值域 $10^9$ 但操作少 |
| 值域线段树（权值线段树） | 桶线段树，维护值域 | 求第 K 小 / 排名 |
| 线段树与树状数组对比 | BIT 代码短、常数小 | 能 BIT 则 BIT |

[699. 掉落的方块 - 力扣（LeetCode）](https://leetcode.cn/problems/falling-squares/) （动态开点 / 坐标压缩）

## 16.4 ST 表（Sparse Table）

静态区间最值查询（RMQ），$O(n\log n)$ 预处理，$O(1)$ 查询。**不支持修改**。

```python
import math

class SparseTable:
    """ST 表：静态 RMQ（最大值），O(n log n) 预处理，O(1) 查询"""
    def __init__(self, nums: list[int]):
        self.n = len(nums)
        self.log = [0] * (self.n + 1)
        for i in range(2, self.n + 1):
            self.log[i] = self.log[i // 2] + 1
        K = self.log[self.n] + 1
        self.st = [[0] * K for _ in range(self.n)]
        for i in range(self.n):
            self.st[i][0] = nums[i]
        for j in range(1, K):
            for i in range(self.n - (1 << j) + 1):
                self.st[i][j] = max(self.st[i][j - 1],
                                    self.st[i + (1 << (j - 1))][j - 1])

    def query(self, l: int, r: int) -> int:
        """查询闭区间 [l, r]（0下标）的最大值"""
        k = self.log[r - l + 1]
        return max(self.st[l][k], self.st[r - (1 << k) + 1][k])
```

[P3865 【模板】ST 表 - 洛谷](https://www.luogu.com.cn/problem/P3865)

[239. 滑动窗口最大值 - 力扣（LeetCode）](https://leetcode.cn/problems/sliding-window-maximum/) （也可用单调队列，见 11.1）

## 16.5 对顶堆（维护动态中位数）

用最大堆 + 最小堆维护数据流的中位数，$O(\log n)$ 插入，$O(1)$ 查询。

```python
import heapq

class MedianFinder:
    """对顶堆：维护动态中位数"""
    def __init__(self):
        self.lo = []   # 最大堆（存较小的一半，Python 用负数模拟）
        self.hi = []   # 最小堆（存较大的一半）

    def add(self, num: int) -> None:
        """插入一个数，O(log n)"""
        heapq.heappush(self.lo, -num)
        # 平衡：lo 的最大值移到 hi
        heapq.heappush(self.hi, -heapq.heappop(self.lo))
        # 保证 lo 不少于 hi（奇数时 lo 多一个）
        if len(self.lo) < len(self.hi):
            heapq.heappush(self.lo, -heapq.heappop(self.hi))

    def median(self) -> float:
        """返回当前中位数，O(1)"""
        if len(self.lo) > len(self.hi):
            return -self.lo[0]
        return (-self.lo[0] + self.hi[0]) / 2
```

[295. 数据流的中位数 - 力扣（LeetCode）](https://leetcode.cn/problems/find-median-from-data-stream/)

[480. 滑动窗口中位数 - 力扣（LeetCode）](https://leetcode.cn/problems/sliding-window-median/) （对顶堆 + 延迟删除）

## 数据结构选型速记

| 需求 | 数据结构 | 复杂度 |
|------|----------|--------|
| 维护分组 + 合并 + 查根 | 并查集 | 均摊 $O(\alpha(n))$ |
| 维护有关系的分组 | 带权并查集 | 均摊 $O(\alpha(n))$ |
| 单点改 + 前缀和 / 区间和 | 树状数组 | $O(\log n)$ |
| 区间改 + 单点查 | 树状数组（差分） | $O(\log n)$ |
| 区间改 + 区间查 | 双树状数组 / 线段树 Lazy | $O(\log n)$ |
| 范围操作灵活多样 | 线段树 | $O(\log n)$ |
| 静态区间最值（不可修改） | ST 表 | 预处理 $O(n\log n)$，查询 $O(1)$ |
| 动态中位数 | 对顶堆 | $O(\log n)$ 插入，$O(1)$ 查询 |
| 动态第 K 大 / 排名 | 值域线段树 / 平衡树 | 超出模板范围 |

# 17 图论

> **图遍历**（DFS/BFS 基础模板）见**第17章**；**树上问题**（LCA、树的直径、树上差分、树DP等）见**第20章**；**并查集**见 **16.1**（Kruskal 依赖并查集）。

## 17.1 图的存储

### 17.1.1 邻接表（最常用）

```python
# n 个节点编号 0~n-1 或 1~n
g = [[] for _ in range(n + 1)]  # g[u] = [(v, w), ...]

def add_edge(u: int, v: int, w: int = 1) -> None:
    g[u].append((v, w))
    # 无向图加下面一行：
    # g[v].append((u, w))
```

### 17.1.2 邻接矩阵

```python
INF = float('inf')
d = [[INF] * n for _ in range(n)]
for i in range(n):
    d[i][i] = 0
# 加边：d[u][v] = min(d[u][v], w)  # 重边取最小
```

适用场景：Floyd 全源最短路、稠密图（$m\approx n^2$）。

### 17.1.3 边列表

```python
edges = []  # [(u, v, w), ...]
edges.append((u, v, w))
```

适用场景：Kruskal 最小生成树（只需对边排序）。

## 17.2 拓扑排序

Kahn 算法（BFS + 入度）：每次选择入度为 $0$ 的节点，移除其所有出边。若最终输出节点数 $< n$，则存在环。

```python
from collections import deque

def topo_sort(n: int, g: list[list[int]]) -> list[int]:
    """Kahn 拓扑排序，1下标，返回拓扑序（存在环则返回空列表）"""
    indeg = [0] * (n + 1)
    for u in range(1, n + 1):
        for v in g[u]:
            indeg[v] += 1
    q = deque(i for i in range(1, n + 1) if indeg[i] == 0)
    res = []
    while q:
        u = q.popleft()
        res.append(u)
        for v in g[u]:
            indeg[v] -= 1
            if indeg[v] == 0:
                q.append(v)
    return res if len(res) == n else []
```

**应用**：DAG 上的 DP（最长路、方案数）、判环、任务调度。

[B3644 【模板】拓扑排序 / 家谱树 - 洛谷](https://www.luogu.com.cn/problem/B3644)

[207. 课程表 - 力扣（LeetCode）](https://leetcode.cn/problems/course-schedule/)

## 17.3 最短路

### 17.3.1 Dijkstra（堆优化）

适用：**非负权边**单源最短路。$O(m\log n)$。

```python
import heapq

def dijkstra(n: int, g: list[list[tuple]], start: int) -> list[int]:
    """返回 start 到各点的最短距离，不可达为 INF"""
    INF = float('inf')
    dist = [INF] * (n + 1)
    dist[start] = 0
    pq = [(0, start)]
    vis = [False] * (n + 1)
    while pq:
        d, u = heapq.heappop(pq)
        if vis[u]:
            continue
        vis[u] = True
        for v, w in g[u]:
            nd = d + w
            if nd < dist[v]:
                dist[v] = nd
                heapq.heappush(pq, (nd, v))
    return dist
```

[P4779 【模板】单源最短路径（标准版） - 洛谷](https://www.luogu.com.cn/problem/P4779)

[743. 网络延迟时间 - 力扣（LeetCode）](https://leetcode.cn/problems/network-delay-time/)

### 17.3.2 SPFA（队列优化 Bellman-Ford）

适用：**允许负权边**，可判负环。平均 $O(m)$，最坏 $O(nm)$。

```python
from collections import deque

def spfa(n: int, g: list[list[tuple]], start: int) -> list[int]:
    """SPFA 单源最短路，返回 (dist, has_neg_cycle)"""
    INF = float('inf')
    dist = [INF] * (n + 1)
    dist[start] = 0
    cnt = [0] * (n + 1)       # 最短路径经过的边数
    inq = [False] * (n + 1)   # 是否在队列中
    q = deque([start])
    inq[start] = True
    while q:
        u = q.popleft()
        inq[u] = False
        for v, w in g[u]:
            nd = dist[u] + w
            if nd < dist[v]:
                dist[v] = nd
                cnt[v] = cnt[u] + 1
                if cnt[v] >= n:
                    return dist, True  # 存在负环
                if not inq[v]:
                    q.append(v)
                    inq[v] = True
    return dist, False
```

[P3385 【模板】负环 - 洛谷](https://www.luogu.com.cn/problem/P3385)

### 17.3.3 Floyd 全源最短路

适用：$n\le 500$ 的稠密图，求任意两点最短路、传递闭包。$O(n^3)$。

```python
def floyd(n: int, d: list[list[int]]) -> None:
    """原地 Floyd，d[i][j] 初始为边权（不可达用 INF，d[i][i]=0）"""
    for k in range(1, n + 1):
        for i in range(1, n + 1):
            for j in range(1, n + 1):
                if d[i][k] + d[k][j] < d[i][j]:
                    d[i][j] = d[i][k] + d[k][j]
```

**最小环**：Floyd 枚举前 $k-1$ 个点时，$\min(\operatorname{dist}[i][j] + d[i][k] + d[k][j])$ 即为经过 $i,j,k$ 的最小环。

[P6175 【模板】无向图最小环 - 洛谷](https://www.luogu.com.cn/problem/P6175)

### 17.3.4 最短路算法选型

| 算法 | 时间复杂度 | 负权 | 用途 |
|------|-----------|------|------|
| Dijkstra（堆优化） | $O(m\log n)$ | ✗ | 正权单源首选 |
| SPFA | 平均 $O(m)$，最坏 $O(nm)$ | ✓ | 负权 / 判负环 |
| Floyd | $O(n^3)$ | ✓ | 全源 / 传递闭包 / 最小环 |

## 17.4 最小生成树（MST）

### 17.4.1 Kruskal 算法

边排序 + 并查集，$O(m\log m)$，适合稀疏图。

```python
class DSU:
    def __init__(self, n): self.parent = list(range(n + 1))
    def find(self, x):
        if self.parent[x] != x: self.parent[x] = self.find(self.parent[x])
        return self.parent[x]
    def union(self, x, y):
        rx, ry = self.find(x), self.find(y)
        if rx == ry: return False
        self.parent[rx] = ry
        return True

def kruskal(n: int, edges: list[tuple]) -> tuple[int, list]:
    """edges: [(u, v, w), ...] 1下标，返回 (总权值, MST边列表)，不连通返回 -1"""
    edges_sorted = sorted(edges, key=lambda e: e[2])
    dsu = DSU(n)
    mst_weight = 0
    mst_edges = []
    for u, v, w in edges_sorted:
        if dsu.union(u, v):
            mst_weight += w
            mst_edges.append((u, v, w))
            if len(mst_edges) == n - 1:
                return mst_weight, mst_edges
    return -1, []  # 图不连通
```

[P3366 【模板】最小生成树 - 洛谷](https://www.luogu.com.cn/problem/P3366)

[1584. 连接所有点的最小费用 - 力扣（LeetCode）](https://leetcode.cn/problems/min-cost-to-connect-all-points/)

### 17.4.2 Prim 算法

$O(n^2)$ 朴素（适合稠密图），$O(m\log n)$ 堆优化（代码不如 Kruskal 短，竞赛不常用）。

## 17.5 强连通分量与连通性（Tarjan）

### 17.5.1 SCC 强连通分量（有向图缩点）

Tarjan 算法：`dfn[u]` 时间戳，`low[u]` 能回溯的最早祖先。`dfn[u] == low[u]` 时弹出栈形成 SCC。

```python
import sys
sys.setrecursionlimit(10 ** 6)

def tarjan_scc(n: int, g: list[list[int]]) -> list[int]:
    """返回 scc_id[1..n] 每个节点所属 SCC 编号；SCC 按拓扑逆序编号"""
    dfn = [0] * (n + 1)
    low = [0] * (n + 1)
    scc_id = [0] * (n + 1)
    stk = []
    instk = [False] * (n + 1)
    timestamp = scc_cnt = 0

    def dfs(u):
        nonlocal timestamp, scc_cnt
        timestamp += 1
        dfn[u] = low[u] = timestamp
        stk.append(u)
        instk[u] = True
        for v in g[u]:
            if not dfn[v]:
                dfs(v)
                low[u] = min(low[u], low[v])
            elif instk[v]:
                low[u] = min(low[u], dfn[v])
        if dfn[u] == low[u]:
            scc_cnt += 1
            while True:
                v = stk.pop()
                instk[v] = False
                scc_id[v] = scc_cnt
                if v == u:
                    break

    for i in range(1, n + 1):
        if not dfn[i]:
            dfs(i)
    return scc_id  # scc_cnt = 强连通分量个数
```

[P3387 【模板】缩点 - 洛谷](https://www.luogu.com.cn/problem/P3387) （SCC缩点后DAG最长路DP）

### 17.5.2 割点（无向图）

```python
def tarjan_cut_vertex(n: int, g: list[list[int]]) -> list[int]:
    """返回所有割点列表（编号 1..n）"""
    dfn, low = [0] * (n + 1), [0] * (n + 1)
    cut = [False] * (n + 1)
    timestamp = 0

    def dfs(u, root):
        nonlocal timestamp
        timestamp += 1
        dfn[u] = low[u] = timestamp
        child = 0
        for v in g[u]:
            if not dfn[v]:
                child += 1
                dfs(v, root)
                low[u] = min(low[u], low[v])
                if low[v] >= dfn[u] and u != root:
                    cut[u] = True
            else:
                low[u] = min(low[u], dfn[v])
        if u == root and child >= 2:
            cut[u] = True

    for i in range(1, n + 1):
        if not dfn[i]:
            dfs(i, i)
    return [i for i in range(1, n + 1) if cut[i]]
```

割点判定：非根 $u$ 存在子节点 $v$ 满足 `low[v] >= dfn[u]`；根则要求 DFS 子树 $\ge 2$。

[P3388 【模板】割点（割顶） - 洛谷](https://www.luogu.com.cn/problem/P3388)

### 17.5.3 桥 / 割边（无向图）

```python
def tarjan_bridge(n: int, g: list[list[tuple]]) -> list[tuple]:
    """g[u] = [(v, edge_id), ...]，返回所有桥列表 [(u, v), ...]"""
    dfn, low = [0] * (n + 1), [0] * (n + 1)
    bridges = []
    timestamp = 0

    def dfs(u, fa):
        nonlocal timestamp
        timestamp += 1
        dfn[u] = low[u] = timestamp
        for v, eid in g[u]:
            if v == fa:
                continue
            if not dfn[v]:
                dfs(v, u)
                low[u] = min(low[u], low[v])
                if low[v] > dfn[u]:
                    bridges.append((u, v))
            else:
                low[u] = min(low[u], dfn[v])

    for i in range(1, n + 1):
        if not dfn[i]:
            dfs(i, 0)
    return bridges
```

桥判定：`low[v] > dfn[u]`（严格大于），即子节点没有回边能到达 $u$ 及以上。

[P1656 炸铁路 - 洛谷](https://www.luogu.com.cn/problem/P1656)

### 17.5.4 Tarjan 三种判定对照

| 问题 | 图类型 | 判定条件 |
|------|--------|----------|
| SCC | 有向图 | `dfn[u] == low[u]` → 弹栈形成 SCC |
| 割点 | 无向图 | `low[v] >= dfn[u]`（非根），根特判子树数 $\ge 2$ |
| 桥 | 无向图 | `low[v] > dfn[u]`（严格大于） |

## 17.6 二分图

### 17.6.1 染色法判定二分图

DFS 黑白染色，若相邻节点同色则不是二分图。

```python
def is_bipartite(n: int, g: list[list[int]]) -> bool:
    """判定图是否为二分图（可能不连通）"""
    color = [0] * (n + 1)  # 0=未染色, 1=黑, 2=白
    def dfs(u, c):
        color[u] = c
        for v in g[u]:
            if color[v] == 0:
                if not dfs(v, 3 - c):
                    return False
            elif color[v] == c:
                return False
        return True
    for i in range(1, n + 1):
        if color[i] == 0:
            if not dfs(i, 1):
                return False
    return True
```

[785. 判断二分图 - 力扣（LeetCode）](https://leetcode.cn/problems/is-graph-bipartite/)

[P1330 封锁阳光大学 - 洛谷](https://www.luogu.com.cn/problem/P1330)

### 17.6.2 匈牙利算法（二分图最大匹配）

$O(nm)$ 寻找最大匹配数。

```python
def hungarian(n_left: int, n_right: int, g: list[list[int]]) -> int:
    """g[u] 为左部节点 u（1下标）能匹配的右部节点列表
    返回最大匹配数"""
    match = [0] * (n_right + 1)  # 右部节点 → 左部节点

    def dfs(u, vis):
        for v in g[u]:
            if not vis[v]:
                vis[v] = True
                if match[v] == 0 or dfs(match[v], vis):
                    match[v] = u
                    return True
        return False

    ans = 0
    for u in range(1, n_left + 1):
        vis = [False] * (n_right + 1)
        if dfs(u, vis):
            ans += 1
    return ans
```

[P3386 【模板】二分图最大匹配 - 洛谷](https://www.luogu.com.cn/problem/P3386)

[LCR 106. 判断二分图（原题785） - 力扣（LeetCode）](https://leetcode.cn/problems/vEAB3K/)

## 17.7 欧拉路径 / 欧拉回路

### 17.7.1 判定条件

| 图类型 | 欧拉回路 | 欧拉路径（非回路） |
|--------|----------|-------------------|
| 无向图 | 所有点度数为偶数 | 恰 2 个点度数为奇数（起终点） |
| 有向图 | 所有点入度 = 出度 | 起点出=入+1，终点入=出+1，其余入=出 |

### 17.7.2 Hierholzer 算法

DFS 删边，回溯入栈，逆序输出。$O(m\log m)$（排序开销）。

```python
import sys
sys.setrecursionlimit(10 ** 6)

def euler_path(n: int, g: list[list[int]]) -> list[int]:
    """有向图字典序最小欧拉路径，无路径返回 []"""
    indeg, outdeg = [0] * (n + 1), [0] * (n + 1)
    for u in range(1, n + 1):
        for v in g[u]:
            outdeg[u] += 1
            indeg[v] += 1

    start, st_cnt, ed_cnt = 1, 0, 0
    for i in range(1, n + 1):
        diff = outdeg[i] - indeg[i]
        if abs(diff) > 1: return []
        if diff == 1: start = i; st_cnt += 1
        elif diff == -1: ed_cnt += 1
    if not ((st_cnt == 0 and ed_cnt == 0) or (st_cnt == 1 and ed_cnt == 1)):
        return []

    for i in range(1, n + 1):
        g[i].sort()  # 字典序最小

    cur = [0] * (n + 1)
    ans = []

    def dfs(u):
        while cur[u] < len(g[u]):
            v = g[u][cur[u]]
            cur[u] += 1
            dfs(v)
        ans.append(u)

    dfs(start)
    return ans[::-1]
```

[P7771 【模板】欧拉路径 - 洛谷](https://www.luogu.com.cn/problem/P7771)

[332. 重新安排行程 - 力扣（LeetCode）](https://leetcode.cn/problems/reconstruct-itinerary/)

## 17.8 2-SAT

$n$ 个布尔变量，每条限制形如 $(x_i \lor x_j)$ 或 $(x_i \lor \neg x_j)$ 等，问是否存在满足所有限制的赋值。

**建图**：每个变量拆为 $x$（真）和 $\neg x$（假）两个点。对约束 $a\lor b$，连 $\neg a\to b$ 和 $\neg b\to a$（逆否命题）。

**判定**：若 $x$ 和 $\neg x$ 在同一 SCC 则无解。否则对 SCC 拓扑逆序（即 `scc_id` 较小的 SCC）赋真。

```python
def two_sat(n: int, clauses: list[tuple]) -> list[int] | None:
    """n 个变量 1下标，clauses 每个为 (a, na, b, nb)，na/nb=0表变量本身 1表取反
    限制 (a^na ∨ b^nb)。返回赋值列表 ans[1..n] 或 None（无解）"""
    # 节点编号：1..n 为 x, n+1..2n 为 ¬x
    N = 2 * n
    g = [[] for _ in range(N + 1)]

    def node(x, neg):
        return x + neg * n

    for a, na, b, nb in clauses:
        u, v = node(a, na), node(b, nb)
        u_not, v_not = node(a, 1 - na), node(b, 1 - nb)
        g[u_not].append(v)    # ¬a → b
        g[v_not].append(u)    # ¬b → a

    scc_id = tarjan_scc(N, g)  # 调用 16.5.1 的 tarjan
    ans = [0] * (n + 1)
    for i in range(1, n + 1):
        if scc_id[i] == scc_id[i + n]:
            return None  # x 与 ¬x 同 SCC，无解
        ans[i] = 1 if scc_id[i] < scc_id[i + n] else 0  # scc_id 小的为真
    return ans
```

> $x_i$ 必定为真：加 `(i, 0, i, 0)` 即 $x_i\lor x_i\implies x_i$ 必须为真。

[P4782 【模板】2-SAT 问题 - 洛谷](https://www.luogu.com.cn/problem/P4782)

## 图论选型速记

| 需求 | 算法 | 复杂度 | 条件 |
|------|------|--------|------|
| 无环排序 / 判环 | 拓扑排序（Kahn BFS） | $O(n+m)$ | DAG |
| 正权单源最短路 | Dijkstra（堆优化） | $O(m\log n)$ | 无负权 |
| 负权单源 / 判负环 | SPFA | 平均 $O(m)$，最坏 $O(nm)$ | 允许负权 |
| 全源最短路 / 传递闭包 | Floyd | $O(n^3)$ | $n\le 500$ |
| 最小生成树（稀疏图） | Kruskal + 并查集 | $O(m\log m)$ | 无向连通图 |
| 有向图缩点 / SCC | Tarjan | $O(n+m)$ | 有向图 |
| 无向图割点 | Tarjan | $O(n+m)$ | 无向图 |
| 无向图桥 | Tarjan | $O(n+m)$ | 无向图 |
| 二分图判定 | 染色 DFS/BFS | $O(n+m)$ | 任意 |
| 二分图最大匹配 | 匈牙利 | $O(nm)$ | 二分图 |
| 欧拉路径 / 回路 | Hierholzer | $O(m\log m)$ | 度判定 |
| 布尔变量约束可满足 | 2-SAT（Tarjan SCC） | $O(n+m)$ | 每条限制 ≤2 变量 |

## 17.9 环计数与最小环

### 17.9.1 判环

（1）有向图判环：拓扑排序后若输出节点数 $< n$ 则存在环（见 16.2）；或 DFS 三色标记（0未访问/1栈中/2已处理）。

```python
def has_cycle_directed(n: int, g: list[list[int]]) -> bool:
    """有向图判环，三色标记 DFS"""
    state = [0] * (n + 1)  # 0=未访问, 1=栈中, 2=已完成

    def dfs(u):
        state[u] = 1
        for v in g[u]:
            if state[v] == 1:
                return True  # 遇到栈中节点 → 有环
            if state[v] == 0 and dfs(v):
                return True
        state[u] = 2
        return False

    for i in range(1, n + 1):
        if state[i] == 0 and dfs(i):
            return True
    return False
```

（2）无向图判环：DFS 中若遇到非父节点的已访问节点则有环（或维护并查集每条边）。

```python
def has_cycle_undirected(n: int, g: list[list[int]]) -> bool:
    """无向图判环，DFS 记录父节点"""
    vis = [False] * (n + 1)
    def dfs(u, fa):
        vis[u] = True
        for v in g[u]:
            if v == fa: continue
            if vis[v]: return True
            if dfs(v, u): return True
        return False
    for i in range(1, n + 1):
        if not vis[i] and dfs(i, 0):
            return True
    return False
```

### 17.9.2 最小环

（1）Floyd 法（无向图最小环，$O(n^3)$）

在 Floyd 枚举 $k$ 之前，$\operatorname{dist}[i][j]$ 只经过 $<k$ 的中间点，此时 $\operatorname{dist}[i][j] + w[i][k] + w[k][j]$ 形成经过 $i,j,k$ 的环。

```python
def min_cycle_floyd(n: int, w: list[list[int]]) -> int:
    """无向图最小环，w 为邻接矩阵（INF 表示无边），返回最小环长度，无环返回 INF"""
    INF = float('inf')
    dist = [row[:] for row in w]  # 复制邻接矩阵
    ans = INF
    for k in range(1, n + 1):
        for i in range(1, k):
            for j in range(i + 1, k):
                if dist[i][j] != INF and w[i][k] != INF and w[k][j] != INF:
                    ans = min(ans, dist[i][j] + w[i][k] + w[k][j])
        for i in range(1, n + 1):
            for j in range(1, n + 1):
                if dist[i][k] + dist[k][j] < dist[i][j]:
                    dist[i][j] = dist[i][k] + dist[k][j]
    return ans
```

[P6175 【模板】无向图最小环 - 洛谷](https://www.luogu.com.cn/problem/P6175)

（2）BFS 法（无权图 / 边权相同的图，$O(n(n+m))$）

枚举每个点作 BFS 根，找到最早回到根的非树边。

### 17.9.3 三元环计数（无向图）

$O(m\sqrt{m})$：将无向边定向为度小→度大（同度则编号小→大），形成 DAG 后枚举。

```python
def count_triangles(n: int, edges: list[tuple]) -> int:
    """无向图三元环计数，edges: [(u, v), ...] 1下标"""
    deg = [0] * (n + 1)
    for u, v in edges:
        deg[u] += 1; deg[v] += 1
    g = [[] for _ in range(n + 1)]
    for u, v in edges:
        if deg[u] > deg[v] or (deg[u] == deg[v] and u > v):
            u, v = v, u
        g[u].append(v)  # 定向：小度→大度
    vis = [0] * (n + 1)
    ans = 0
    for u in range(1, n + 1):
        for v in g[u]:
            vis[v] = u  # 标记 u 可到达的邻居
        for v in g[u]:
            for w in g[v]:
                if vis[w] == u:
                    ans += 1
    return ans
```

[P1989 无向图三元环计数 - 洛谷](https://www.luogu.com.cn/problem/P1989)

## 17.10 图的着色问题

### 17.10.1 二分图 2-染色

见 **16.6.1**（染色判定二分图）。二分图等价于 2-可染色图。

### 17.10.2 贪心染色

对于一般图的顶点染色，贪心算法保证使用不超过 $\Delta+1$ 种颜色（$\Delta$ 为最大度数）。虽然色数问题 NP-Hard，但贪心染色在竞赛中偶尔用到（按度降序染色更优）。

```python
def greedy_coloring(n: int, g: list[list[int]]) -> list[int]:
    """贪心染色，返回 color[1..n]，颜色从 1 开始编号"""
    color = [0] * (n + 1)
    # 按度降序排序可减少颜色使用
    order = sorted(range(1, n + 1), key=lambda x: -len(g[x]))
    for u in order:
        used = set()
        for v in g[u]:
            if color[v]:
                used.add(color[v])
        c = 1
        while c in used:
            c += 1
        color[u] = c
    return color
```

> 竞赛中遇到着色问题通常转化为二分图 2-染色（判定类）或转成其他模型，要求精确最小色数的原题很少。

## 17.11 图上随机游走问题

图上随机游走涉及马尔可夫链、期望/概率 DP，常见于：

- **DAG 上的概率 DP**：从起点走到终点的期望步数/概率（按拓扑逆序 DP），参见拓扑排序 + DP。
- **无向图随机游走**：从 $u$ 走到 $v$ 的期望步数/概率，可建立线性方程组用高斯消元求解（超出模板范围）。

```python
def dag_expectation(n: int, g: list[list[int]], rev_g: list[list[int]]) -> list[float]:
    """DAG 上随机游走：从各点出发到终点 n 的期望步数
    rev_g 为反向图（拓扑序方便 DP）"""
    topo = topo_sort(n, g)  # 调用 16.2 拓扑排序
    E = [0.0] * (n + 1)
    for u in reversed(topo):
        if u == n: continue
        deg = len(g[u])
        if deg == 0: continue
        for v in g[u]:
            E[u] += (E[v] + 1) / deg
    return E
```

> 更复杂的随机游走（带权、带吸收态、非 DAG）需高斯消元或高斯-赛德尔迭代，超出本模板范围。近似技巧：若期望步数极大，可设精度阈值迭代直至收敛。

## 17.12 平面图

平面图是能画在平面上且边不相交的图。

### 欧拉公式

对于连通平面图：$V - E + F = 2$（$V$ 顶点数，$E$ 边数，$F$ 面数，包括外部无穷面）。

**推论**（无重边无自环的简单连通平面图）：
- $E \le 3V - 6$（每个面至少 3 条边）
- 若不存在三角形（二分平面图）：$E \le 2V - 4$
- $\min\deg \le 5$（平面图必有度数 ≤5 的顶点）

### 平面图判定

判定任意图是否为平面图是多项式可解的（Boyer-Myrvold 算法 $O(n)$），但代码极复杂，竞赛中几乎不直接考。通常利用库拉托夫斯基定理的推论（不含 $K_5$ 或 $K_{3,3}$ 细分）结合约束条件判断。

**竞赛常见用法**：利用平面图的 $E\le 3V-6$ 性质进行剪枝或复杂度分析。

## 17.13 图的匹配问题（一般图）

- **二分图最大匹配**：见 **16.6.2** 匈牙利算法（$O(nm)$），也可用网络流 Dinic 做到 $O(m\sqrt{n})$。
- **二分图最大权匹配**：KM 算法（$O(n^3)$），超过模板范围。
- **一般图最大匹配**：带花树算法（Blossom Algorithm，$O(n^3)$），代码复杂，仅 ICPC 级别出现。
- **一般图最大权匹配**：更难，Edmonds 带花树变种，不展开。

> 竞赛中「匹配」相关题目 90% 以上是二分图匹配。若遇到一般图匹配，建议直接使用网络流 / 带花树的现成模板库（不纳入本模板范围）。

## 图论专题补充速记

| 需求 | 方法 | 复杂度 | 说明 |
|------|------|--------|------|
| 有向图判环 | 拓扑排序 / 三色 DFS | $O(n+m)$ | 拓扑输出 $<n$ 有环 |
| 无向图最小环 | Floyd 法 | $O(n^3)$ | $n\le 500$ |
| 三元环计数 | 定向+枚举 | $O(m\sqrt{m})$ | 度小→度大定向 |
| 图染色（判定 2-色） | 染色 DFS（见 16.6.1） | $O(n+m)$ | 二分图判定 |
| 图染色（任意图） | 贪心染色 | $O(n+m)$ | $\Delta+1$ 色，非最优 |
| DAG 随机游走期望 | 拓扑逆序 DP | $O(n+m)$ | DAG |
| 平面图边数上界 | 欧拉公式 $E\le 3V-6$ | $O(1)$ | 简单连通图 |
| 一般图最大匹配 | 带花树 | $O(n^3)$ | 超出模板范围 |

# 18 树上问题

> 树的 DFS/BFS 基础遍历见**第17章**。本章聚焦于树结构的**专用算法**。

## 18.1 树的存储与基础

树是 $n$ 个点 $n-1$ 条边的无向连通无环图，同邻接表存储。

```python
g = [[] for _ in range(n + 1)]  # 1下标
for _ in range(n - 1):
    u, v = map(int, input().split())
    g[u].append(v)
    g[v].append(u)
```

**树的 DFS 序与子树大小**（树DP的基石）：

```python
parent = [0] * (n + 1)
depth = [0] * (n + 1)
sz = [0] * (n + 1)     # 子树大小
tin = [0] * (n + 1)    # 进入时间戳
tout = [0] * (n + 1)   # 离开时间戳
timer = 0

def dfs(u, fa):
    global timer
    timer += 1
    tin[u] = timer
    parent[u] = fa
    depth[u] = depth[fa] + 1
    sz[u] = 1
    for v in g[u]:
        if v == fa: continue
        dfs(v, u)
        sz[u] += sz[v]
    tout[u] = timer
```

> 节点 $v$ 在 $u$ 的子树中 $\iff$ `tin[u] <= tin[v] <= tout[u]`。

## 18.2 树的直径

### 18.2.1 两次 DFS/BFS（正权边）

```python
def tree_diameter(n: int, g: list[list[tuple]]) -> tuple:
    """返回 (直径长度, 端点A, 端点B)，g[u]=[(v, w), ...]"""

    def bfs(start):
        dist = [-1] * (n + 1)
        dist[start] = 0
        q = [start]
        far = start
        for u in q:
            for v, w in g[u]:
                if dist[v] == -1:
                    dist[v] = dist[u] + w
                    q.append(v)
                    if dist[v] > dist[far]:
                        far = v
        return far, dist[far]

    a, _ = bfs(1)       # 第一次：任取一点找到最远点 a
    b, d = bfs(a)       # 第二次：从 a 出发找到最远点 b
    return d, a, b
```

### 18.2.2 树形 DP（可处理负权边）

```python
def tree_diameter_dp(n: int, g: list[list[tuple]]) -> int:
    """树形 DP 求直径（只求长度），g[u]=[(v, w), ...]"""
    ans = 0
    parent = [0] * (n + 1)
    order = []  # BFS 拓扑序
    q = [1]
    for u in q:
        order.append(u)
        for v, _ in g[u]:
            if v != parent[u]:
                parent[v] = u
                q.append(v)

    down = [0] * (n + 1)  # 向下最长路径
    for u in reversed(order):
        mx1 = mx2 = 0
        for v, w in g[u]:
            if v == parent[u]: continue
            d = down[v] + w
            if d > mx1:
                mx1, mx2 = d, mx1
            elif d > mx2:
                mx2 = d
        ans = max(ans, mx1 + mx2)
        down[u] = mx1
    return ans
```

[P3304 [SDOI2013] 直径 - 洛谷](https://www.luogu.com.cn/problem/P3304)

[543. 二叉树的直径 - 力扣（LeetCode）](https://leetcode.cn/problems/diameter-of-binary-tree/)

## 18.3 树的重心

重心：删除该点后，剩余连通块大小的最大值最小。

**性质**：以重心为根，所有子树大小 $\le n/2$；重心最多两个且相邻；所有点到重心的距离和最小。

```python
def find_centroids(n: int, g: list[list[int]]) -> list[int]:
    """返回树的所有重心（1下标），最多两个"""
    sz = [0] * (n + 1)
    mx = [0] * (n + 1)  # 删除该点后最大连通块大小
    centroids = []

    def dfs(u, fa):
        sz[u] = 1
        for v in g[u]:
            if v == fa: continue
            dfs(v, u)
            sz[u] += sz[v]
            mx[u] = max(mx[u], sz[v])
        mx[u] = max(mx[u], n - sz[u])
        if mx[u] <= n // 2:
            centroids.append(u)

    dfs(1, 0)
    return centroids
```

[P1395 会议 - 洛谷](https://www.luogu.com.cn/problem/P1395) （重心 + 距离和）

[310. 最小高度树 - 力扣（LeetCode）](https://leetcode.cn/problems/minimum-height-trees/) （换根DP求重心）

## 18.4 最近公共祖先（LCA）

### 18.4.1 树上倍增法

预处理 $O(n\log n)$，单次查询 $O(\log n)$。`fa[u][j]` 表示 $u$ 向上 $2^j$ 步的祖先。

```python
import sys
sys.setrecursionlimit(10 ** 6)

class LCA:
    """树上倍增法求 LCA，1下标"""
    def __init__(self, n: int, g: list[list[int]], root: int = 1):
        self.n = n
        self.LOG = n.bit_length()
        self.depth = [0] * (n + 1)
        self.fa = [[0] * (self.LOG + 1) for _ in range(n + 1)]

        def dfs(u, p):
            self.fa[u][0] = p
            for j in range(1, self.LOG + 1):
                self.fa[u][j] = self.fa[self.fa[u][j - 1]][j - 1]
            for v in g[u]:
                if v == p: continue
                self.depth[v] = self.depth[u] + 1
                dfs(v, u)

        dfs(root, 0)

    def lca(self, u: int, v: int) -> int:
        """返回 u 和 v 的 LCA"""
        if self.depth[u] < self.depth[v]:
            u, v = v, u
        # 提升 u 到与 v 同深度
        diff = self.depth[u] - self.depth[v]
        for j in range(self.LOG + 1):
            if diff >> j & 1:
                u = self.fa[u][j]
        if u == v:
            return u
        # 一起向上跳
        for j in range(self.LOG, -1, -1):
            if self.fa[u][j] != self.fa[v][j]:
                u = self.fa[u][j]
                v = self.fa[v][j]
        return self.fa[u][0]

    def dist(self, u: int, v: int) -> int:
        """树上两点距离（无权）"""
        w = self.lca(u, v)
        return self.depth[u] + self.depth[v] - 2 * self.depth[w]

    def kth_ancestor(self, u: int, k: int) -> int:
        """u 向上 k 步的祖先（不存在返回 0）"""
        for j in range(self.LOG + 1):
            if k >> j & 1:
                u = self.fa[u][j]
                if u == 0: return 0
        return u

    def on_path(self, u: int, v: int, x: int) -> bool:
        """判断 x 是否在 u-v 的简单路径上"""
        w = self.lca(u, v)
        return self.dist(u, x) + self.dist(x, v) == self.dist(u, v)
```

[P3379 【模板】最近公共祖先（LCA） - 洛谷](https://www.luogu.com.cn/problem/P3379)

[236. 二叉树的最近公共祖先 - 力扣（LeetCode）](https://leetcode.cn/problems/lowest-common-ancestor-of-a-binary-tree/)

### 18.4.2 Tarjan 离线求 LCA

$O(n+m)$ 处理所有查询（$m$ 为查询数），DFS + 并查集，适合批量查询。离线算法，不展开完整代码。

## 18.5 树上差分

### 18.5.1 点差分（路径上所有点 +d）

对路径 $u\leftrightarrow v$ 上的**所有点**加 $d$：

| 操作 | 位置 |
|------|------|
| `w[u] += d` | 路径起点 |
| `w[v] += d` | 路径终点 |
| `w[lca] -= d` | LCA 处抵消 |
| `w[parent[lca]] -= d` | LCA 的父亲处抵消 |

还原：DFS 一趟求子树和，`w[u] = Σ w[子节点]`。

### 18.5.2 边差分（路径上所有边 +d）

将边的权值**下放到子节点**，对路径 $u\leftrightarrow v$ 上的**所有边**加 $d$：

| 操作 | 位置 |
|------|------|
| `w[u] += d` | 路径起点 |
| `w[v] += d` | 路径终点 |
| `w[lca] -= 2d` | LCA 处双倍抵消 |

还原：同点差分，DFS 求子树和。

```python
def tree_diff_point(n: int, g: list[list[int]], ops: list[tuple]) -> list[int]:
    """点差分：ops = [(u, v, d), ...] 对 u-v 路径上所有点加 d"""
    lca_solver = LCA(n, g)
    w = [0] * (n + 1)
    for u, v, d in ops:
        l = lca_solver.lca(u, v)
        w[u] += d
        w[v] += d
        w[l] -= d
        if lca_solver.fa[l][0] != 0:
            w[lca_solver.fa[l][0]] -= d
    # DFS 求子树和
    diff = [0] * (n + 1)
    def dfs(u, fa):
        diff[u] = w[u]
        for v in g[u]:
            if v == fa: continue
            diff[u] += dfs(v, u)
        return diff[u]
    dfs(1, 0)
    return diff
```

[P3128 [USACO15DEC] Max Flow P - 洛谷](https://www.luogu.com.cn/problem/P3128)

[P3258 [JLOI2014] 松鼠的新家 - 洛谷](https://www.luogu.com.cn/problem/P3258)

## 18.6 树形 DP

### 18.6.1 最大独立集

相邻节点不能同时选，求最大权值和。

```python
def max_independent_set(n: int, g: list[list[int]], w: list[int] = None) -> int:
    """树的最大独立集权值和，w[i] 为节点权值（默认1=选个数最大化）"""
    if w is None: w = [1] * (n + 1)
    dp0 = [0] * (n + 1)  # 不选 u
    dp1 = [0] * (n + 1)  # 选 u

    # 自底向上 DP（BFS 拓扑逆序）
    parent = [0] * (n + 1)
    order = []
    q = [1]
    for u in q:
        order.append(u)
        for v in g[u]:
            if v != parent[u]:
                parent[v] = u
                q.append(v)

    for u in reversed(order):
        dp1[u] = w[u]
        for v in g[u]:
            if v == parent[u]: continue
            dp0[u] += max(dp0[v], dp1[v])
            dp1[u] += dp0[v]
    return max(dp0[1], dp1[1])
```

[P1352 没有上司的舞会 - 洛谷](https://www.luogu.com.cn/problem/P1352)

[337. 打家劫舍 III - 力扣（LeetCode）](https://leetcode.cn/problems/house-robber-iii/)

### 18.6.2 树的最小点覆盖

每条边至少有一个端点被选，求最少点数。

$$dp[u][0] = \sum dp[v][1],\quad dp[u][1] = 1 + \sum \min(dp[v][0], dp[v][1])$$

[P2016 战略游戏 - 洛谷](https://www.luogu.com.cn/problem/P2016)

### 18.6.3 树上背包

```python
def tree_knapsack(n: int, m: int, g: list[list[int]],
                  cost: list[int], value: list[int]) -> int:
    """选课问题（P2014）：n 个节点选 m 个的最大价值"""
    dp = [[0] * (m + 1) for _ in range(n + 1)]
    def dfs(u, fa):
        dp[u][1] = value[u]
        for v in g[u]:
            if v == fa: continue
            dfs(v, u)
            # 倒序合并子树背包
            for j in range(m, 0, -1):
                for k in range(j):
                    dp[u][j] = max(dp[u][j], dp[u][j - k] + dp[v][k])
    dfs(1, 0)
    return dp[1][m]
```

[P2014 [CTSC1997] 选课 - 洛谷](https://www.luogu.com.cn/problem/P2014)

### 18.6.4 树形 DP 常见模型速查

| 模型 | 状态转移 | 经典题目 |
|------|---------|---------|
| 最大独立集 | `dp0[u]=Σmax(dp0[v],dp1[v])`, `dp1[u]=w[u]+Σdp0[v]` | P1352 |
| 最小点覆盖 | `dp0[u]=Σdp1[v]`, `dp1[u]=1+Σmin(dp0[v],dp1[v])` | P2016 |
| 最小支配集 | `dp0/1/2` 三状态 | — |
| 树上背包选 $m$ 个 | 分组背包合并子树 | P2014 |
| 树的直径 | 最长+次长向下路径 | §18.2.2 |

## 18.7 换根 DP

第一次 DFS 求以 1 为根的答案；第二次 DFS **换根**，将父节点变为子节点，$O(1)$ 更新答案。

### 18.7.1 换根求每个点的树高

```python
def tree_height_reroot(n: int, g: list[list[int]]) -> list[int]:
    """返回每个点为根时的树高"""
    parent = [0] * (n + 1)
    order = []
    q = [1]
    for u in q:
        order.append(u)
        for v in g[u]:
            if v != parent[u]:
                parent[v] = u; q.append(v)

    down1 = [0] * (n + 1)  # 向下最长
    down2 = [0] * (n + 1)  # 向下次长
    up = [0] * (n + 1)     # 向上最长

    for u in reversed(order):
        for v in g[u]:
            if v == parent[u]: continue
            h = down1[v] + 1
            if h > down1[u]:
                down1[u], down2[u] = h, down1[u]
            elif h > down2[u]:
                down2[u] = h

    for u in order:
        for v in g[u]:
            if v == parent[u]: continue
            best = down1[u]
            if down1[u] == down1[v] + 1:
                best = down2[u]
            up[v] = max(up[u], best) + 1

    return [max(down1[i], up[i]) for i in range(1, n + 1)]
```

### 18.7.2 换根求每个点到所有点的距离和

经典公式：若父节点 $u$ 已知答案，子节点 $v$ 的答案为：
$$dp[v] = dp[u] + (n - 2\cdot\operatorname{sz}[v])\times w_{uv}$$

```python
def tree_sum_dist_reroot(n: int, g: list[list[tuple]]) -> list[int]:
    """返回每个点到其他所有点的距离和，g[u]=[(v, w), ...]"""
    sz = [0] * (n + 1)
    dp = [0] * (n + 1)

    def dfs1(u, fa):
        sz[u] = 1
        for v, w in g[u]:
            if v == fa: continue
            dfs1(v, u)
            sz[u] += sz[v]
            dp[u] += dp[v] + w * sz[v]

    def dfs2(u, fa):
        for v, w in g[u]:
            if v == fa: continue
            dp[v] = dp[u] + (n - 2 * sz[v]) * w
            dfs2(v, u)

    dfs1(1, 0)
    dfs2(1, 0)
    return dp
```

[834. 树中距离之和 - 力扣（LeetCode）](https://leetcode.cn/problems/sum-of-distances-in-tree/)

[P3478 [POI2008] STA-Station - 洛谷](https://www.luogu.com.cn/problem/P3478)

### 18.7.3 换根通用框架

```python
class Rerooting:
    """通用换根DP框架：实现 e/op/compose 三个函数即可"""
    def __init__(self, n, g):
        self.n, self.g = n, g

    def solve(self, e, op, compose, root=1):
        """e(u): 叶节点初始值; op(a,b): 合并; compose(val,u,v): val向上传递"""
        n, g = self.n, self.g
        parent = [0] * (n + 1)
        order = [root]
        for u in order:
            for v in g[u]:
                if v != parent[u]:
                    parent[v] = u; order.append(v)

        dp = [e(i) for i in range(n + 1)]
        # 自底向上
        for u in reversed(order):
            res = e(u)
            for v in g[u]:
                if v == parent[u]: continue
                res = op(res, compose(dp[v], u, v))
            dp[u] = res

        # 自顶向下
        ans = dp[:]
        for u in order:
            pre = [e(u)] * (len(g[u]) + 1)
            for i, v in enumerate(g[u]):
                pre[i + 1] = op(pre[i], compose(dp[v], u, v) if v != parent[u] else e(u))
            suf = e(u)
            for i, v in enumerate(reversed(g[u])):
                cur = g[u][len(g[u]) - 1 - i]
                if cur != parent[u]:
                    dp[cur] = compose(op(pre[len(g[u]) - 1 - i], suf), u, cur)
                suf = op(suf, compose(dp[cur], u, cur) if cur != parent[u] else e(u))
            ans[u] = op(pre[-1], suf)
        return ans
```

## 18.8 树链剖分（简述）

**重链剖分**：将树划分为 $\log n$ 条重链，每条重链的 DFS 序连续，用线段树维护路径/子树操作。$O(\log^2 n)$ 路径查询/修改。

核心步骤：①第一趟 DFS 求重儿子 `son[u]`；②第二趟 DFS 按重链优先分配 DFS 序 `dfn[u]` 和链顶 `top[u]`。

代码量约 150 行（含线段树），不展开完整实现。

[P3384 【模板】树链剖分 - 洛谷](https://www.luogu.com.cn/problem/P3384)

## 18.9 其他树上专题简述

### 18.9.1 树上倍增

已融入 LCA（§18.4）：`fa[u][j]` 表 + 第 $k$ 祖先查询、路径最值查询（维护 `mx[u][j]` 等）。核心思想一致，不再独立展开。

### 18.9.2 树上分治（点分治 / 边分治）

用于解决大规模树上路径统计问题（如「距离 $\le K$ 的点对数」），$O(n\log n)$。找到重心后分治处理跨重心路径。代码复杂，不展开详情。

[P3806 【模板】点分治 1 - 洛谷](https://www.luogu.com.cn/problem/P3806)

### 18.9.3 树上异或 / 前缀异或

树上两节点路径异或和 = `pre_xor[u] ^ pre_xor[v] ^ w[lca]`（点权）或 `pre_xor[u] ^ pre_xor[v]`（边权下放后）。

### 18.9.4 树哈希

用于判断树同构。一种哈希方式：`hash[u] = 1 + Σ hash[v] * prime[sz[v]]`，与子树大小和结构有关。竞赛中碰到概率较低，不展开。

## 树上问题选型速记

| 需求 | 方法 | 复杂度 |
|------|------|--------|
| 树直径（正权） | 两次 BFS/DFS | $O(n)$ |
| 树直径（含负权） | 树形 DP（最长+次长） | $O(n)$ |
| 树重心 | DFS + 子树大小 | $O(n)$ |
| LCA（在线单次） | 倍增法 | 预处理 $O(n\log n)$，查询 $O(\log n)$ |
| LCA（离线批量） | Tarjan + 并查集 | $O(n+m)$ |
| 第 $k$ 祖先 | 倍增法 | $O(\log n)$ |
| 路径两点距离 | LCA + 深度差公式 | $O(\log n)$ |
| 路径上所有点 +d | 点差分 | 差分 $O(1)$，还原 $O(n)$ |
| 路径上所有边 +d | 边差分 | 差分 $O(1)$，还原 $O(n)$ |
| 树DP（独立集/覆盖/背包） | 自底向上 DP | $O(n)$ / $O(nm)$ |
| 以每个点为根求答案 | 换根 DP | $O(n)$ |
| 路径/子树修改查询 | 树链剖分 + 线段树 | $O(\log^2 n)$ |
| 树上路径统计 | 点分治 | $O(n\log n)$ |

# 19 动态规划

动态规划（DP）是算法竞赛中最核心的题型之一。核心思想：**最优子结构** + **重叠子问题**，通过状态转移将大问题分解为小问题。

> **前置参考**：记忆化搜索（DFS + 缓存）见 **11.3**；状压 DP 位运算基础见 **15.6**；树形 DP / 换根 DP 见 **18.6-18.7**。

---

## DP 设计方法论

1. **定义状态**：`dp[i]` 或 `dp[i][j]` 表示什么含义？
2. **找转移方程**：当前状态由哪些前驱状态推导？
3. **确定边界**：初始值 / 非法状态标记。
4. **确定遍历顺序**：自顶向下（记忆化）还是自底向上（迭代）？
5. **输出答案**：`dp[n]` / `max(dp)` / `dp[0][n-1]` 等。

**常见状态设计维度**：位置 $i$、已选数量 $j$、容量 $c$、区间 $[l,r]$、集合 $mask$、数字位数 $pos$、概率/期望。

---

## 19.1 线性 DP

状态转移沿一维或低维数组线性推进，是 DP 最基础的形态。

### 19.1.1 最长上升子序列（LIS）

**$O(n^2)$ 基础版**：
```python
def lis_naive(a: list[int]) -> int:
    """最长严格上升子序列长度，O(n²)"""
    n = len(a)
    dp = [1] * n
    for i in range(n):
        for j in range(i):
            if a[j] < a[i]:
                dp[i] = max(dp[i], dp[j] + 1)
    return max(dp)
```

**$O(n \log n)$ 贪心 + 二分优化**（竞赛标准写法）：
```python
import bisect

def lis(a: list[int]) -> int:
    """最长严格上升子序列长度，O(n log n)"""
    tails = []
    for x in a:
        i = bisect.bisect_left(tails, x)  # 严格上升用 left，不降用 right
        if i == len(tails):
            tails.append(x)
        else:
            tails[i] = x
    return len(tails)
```

> **Dilworth 定理**：链的最少划分数 = 最长反链长度。例如"最少非上升子序列覆盖 = 最长上升子序列长度"。

[P1020 导弹拦截 - 洛谷](https://www.luogu.com.cn/problem/P1020) （LIS + Dilworth）

[300. 最长递增子序列 - 力扣（LeetCode）](https://leetcode.cn/problems/longest-increasing-subsequence/)

[P1439 【模板】最长公共子序列 - 洛谷](https://www.luogu.com.cn/problem/P1439) （排列 LCS 转 LIS，$O(n\log n)$）

### 19.1.2 最长公共子序列（LCS）

```python
def lcs(s1: str, s2: str) -> int:
    """最长公共子序列长度，O(n*m)"""
    n, m = len(s1), len(s2)
    dp = [[0] * (m + 1) for _ in range(n + 1)]
    for i in range(1, n + 1):
        for j in range(1, m + 1):
            if s1[i - 1] == s2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])
    return dp[n][m]
```

> 若 $s_1$ 是 $1..n$ 的排列、$s_2$ 也是排列，则 LCS 可转为 LIS 做到 $O(n\log n)$。

[1143. 最长公共子序列 - 力扣（LeetCode）](https://leetcode.cn/problems/longest-common-subsequence/)

### 19.1.3 编辑距离（Levenshtein）

```python
def edit_distance(a: str, b: str) -> int:
    """将 a 转换为 b 的最少操作次数（插入/删除/替换）"""
    n, m = len(a), len(b)
    dp = [[0] * (m + 1) for _ in range(n + 1)]
    for i in range(n + 1):
        dp[i][0] = i
    for j in range(m + 1):
        dp[0][j] = j
    for i in range(1, n + 1):
        for j in range(1, m + 1):
            if a[i - 1] == b[j - 1]:
                dp[i][j] = dp[i - 1][j - 1]
            else:
                dp[i][j] = 1 + min(dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1])
    return dp[n][m]
```

[72. 编辑距离 - 力扣（LeetCode）](https://leetcode.cn/problems/edit-distance/)

[P2758 编辑距离 - 洛谷](https://www.luogu.com.cn/problem/P2758)

### 19.1.4 最大子段和（Kadane）

```python
def max_subarray(a: list[int]) -> int:
    """最大连续子段和，O(n)"""
    cur = ans = a[0]
    for x in a[1:]:
        cur = max(x, cur + x)
        ans = max(ans, cur)
    return ans

def max_subarray_with_range(a: list[int]) -> tuple[int, int, int]:
    """返回 (最大和, 左端点, 右端点)，0-indexed"""
    ans, cur = a[0], a[0]
    l = r = 0       # 当前答案区间
    start = 0       # 当前子段起点
    for i in range(1, len(a)):
        if cur < 0:
            cur = a[i]
            start = i
        else:
            cur += a[i]
        if cur > ans:
            ans, l, r = cur, start, i
    return ans, l, r
```

[53. 最大子数组和 - 力扣（LeetCode）](https://leetcode.cn/problems/maximum-subarray/)

[P1115 最大子段和 - 洛谷](https://www.luogu.com.cn/problem/P1115)

### 19.1.5 打家劫舍 / 不相邻选取

```python
def rob(nums: list[int]) -> int:
    """不能选相邻元素的最大和"""
    if not nums: return 0
    if len(nums) == 1: return nums[0]
    prev2 = nums[0]          # dp[i-2]
    prev1 = max(nums[0], nums[1])  # dp[i-1]
    for i in range(2, len(nums)):
        cur = max(prev1, prev2 + nums[i])
        prev2, prev1 = prev1, cur
    return prev1
```

**环形打家劫舍**：分别计算 `rob(nums[1:])` 和 `rob(nums[:-1])` 取 max。

[198. 打家劫舍 - 力扣（LeetCode）](https://leetcode.cn/problems/house-robber/)

[213. 打家劫舍 II - 力扣（LeetCode）](https://leetcode.cn/problems/house-robber-ii/) （环形）

### 19.1.6 线性 DP 常见题型速查

| 题型 | 状态设计 | 复杂度 |
|------|---------|--------|
| LIS | `dp[i]` 以 i 结尾 | $O(n^2)$ / $O(n\log n)$ |
| LCS | `dp[i][j]` 前缀匹配 | $O(nm)$ |
| 编辑距离 | `dp[i][j]` 前缀转换 | $O(nm)$ |
| 最大子段和 | `dp[i]` 以 i 结尾的最大和 | $O(n)$ |
| 不相邻选取 | `dp[i][0/1]` 选/不选 i | $O(n)$ |
| 划分问题 | `dp[i]` 前 i 个的最优划分 | $O(n^2)$ / $O(n)$ |

---

## 19.2 背包 DP

$n$ 个物品，背包容量 $W$，求最大价值或方案数。

### 19.2.1 0-1 背包

每个物品最多选一次。

```python
def knapsack_01(weights: list[int], values: list[int], W: int) -> int:
    """0-1背包最大价值，一维优化版"""
    dp = [0] * (W + 1)
    for w, v in zip(weights, values):
        for j in range(W, w - 1, -1):  # 逆序保证每个物品只选一次
            dp[j] = max(dp[j], dp[j - w] + v)
    return dp[W]
```

**0-1 背包求方案数**：
```python
def knapsack_01_count(weights: list[int], W: int, MOD: int = 10**9 + 7) -> int:
    """恰好装满容量 W 的方案数"""
    dp = [0] * (W + 1)
    dp[0] = 1
    for w in weights:
        for j in range(W, w - 1, -1):
            dp[j] = (dp[j] + dp[j - w]) % MOD
    return dp[W]
```

**0-1 背包求具体方案**（字典序最小）：
```python
def knapsack_01_solution(weights: list[int], values: list[int], W: int) -> list[int]:
    """返回所选物品编号（1-indexed），字典序最小"""
    n = len(weights)
    dp = [[0] * (W + 1) for _ in range(n + 1)]
    for i in range(n - 1, -1, -1):  # 倒序DP
        for j in range(W + 1):
            dp[i][j] = dp[i + 1][j]
            if j >= weights[i]:
                dp[i][j] = max(dp[i][j], dp[i + 1][j - weights[i]] + values[i])
    ans = []
    j = W
    for i in range(n):              # 正序回溯得字典序最小
        if j >= weights[i] and dp[i][j] == dp[i + 1][j - weights[i]] + values[i]:
            ans.append(i + 1)
            j -= weights[i]
    return ans
```

[P1048 [NOIP2005 普及组] 采药 - 洛谷](https://www.luogu.com.cn/problem/P1048)

### 19.2.2 完全背包

每个物品可选无限次。

```python
def knapsack_complete(weights: list[int], values: list[int], W: int) -> int:
    """完全背包最大价值"""
    dp = [0] * (W + 1)
    for w, v in zip(weights, values):
        for j in range(w, W + 1):  # 正序允许重复使用
            dp[j] = max(dp[j], dp[j - w] + v)
    return dp[W]
```

[P1616 疯狂的采药 - 洛谷](https://www.luogu.com.cn/problem/P1616)

[322. 零钱兑换 - 力扣（LeetCode）](https://leetcode.cn/problems/coin-change/) （完全背包求最小硬币数）

[518. 零钱兑换 II - 力扣（LeetCode）](https://leetcode.cn/problems/coin-change-ii/) （完全背包求方案数）

### 19.2.3 多重背包（二进制优化）

每个物品有 $cnt_i$ 个。将 $cnt_i$ 按 $1,2,4,\dots,剩余$ 拆成 $\approx \log cnt_i$ 组，转为 0-1 背包。

```python
def knapsack_multiple(weights: list[int], values: list[int],
                      counts: list[int], W: int) -> int:
    """多重背包（二进制拆分），O(W * Σlog cnt_i)"""
    items = []
    for w, v, c in zip(weights, values, counts):
        k = 1
        while k <= c:
            items.append((w * k, v * k))
            c -= k
            k <<= 1
        if c > 0:
            items.append((w * c, v * c))

    dp = [0] * (W + 1)
    for w, v in items:
        for j in range(W, w - 1, -1):
            dp[j] = max(dp[j], dp[j - w] + v)
    return dp[W]
```

> 多重背包也可用**单调队列优化**做到 $O(nW)$，实现见 **19.8.2**。

[P1776 宝物筛选 - 洛谷](https://www.luogu.com.cn/problem/P1776)

### 19.2.4 分组背包

$k$ 组物品，**每组最多选一个**。

```python
def knapsack_group(groups: list[list[tuple[int, int]]], W: int) -> int:
    """分组背包，groups[g] = [(w, v), ...]，每组最多选一个"""
    dp = [0] * (W + 1)
    for group in groups:
        for j in range(W, -1, -1):        # 容量逆序
            for w, v in group:             # 组内枚举（顺序任意）
                if j >= w:
                    dp[j] = max(dp[j], dp[j - w] + v)
    return dp[W]
```

[P1757 通天之分组背包 - 洛谷](https://www.luogu.com.cn/problem/P1757)

### 19.2.5 混合背包 & 二维费用

**混合背包**：根据物品类型（01 / 完全 / 多重）选择逆序/正序遍历。

**二维费用背包**：多一维容量。`dp[j][k]` 表示容量1为 j、容量2为 k 的最大价值。
```python
def knapsack_2d(w1: list[int], w2: list[int], values: list[int],
                W1: int, W2: int) -> int:
    """二维费用 0-1 背包"""
    dp = [[0] * (W2 + 1) for _ in range(W1 + 1)]
    for a, b, v in zip(w1, w2, values):
        for j in range(W1, a - 1, -1):
            for k in range(W2, b - 1, -1):
                dp[j][k] = max(dp[j][k], dp[j - a][k - b] + v)
    return dp[W1][W2]
```

[P1833 樱花 - 洛谷](https://www.luogu.com.cn/problem/P1833) （混合背包）

[P1855 榨取kkksc03 - 洛谷](https://www.luogu.com.cn/problem/P1855) （二维费用背包）

### 19.2.6 有依赖的背包

选子物品必须先选父物品。常用方法：对每个子树做树上背包（分组背包合并），或将依赖转成"主件+附件组合"。

[P1064 [NOIP2006 提高组] 金明的预算方案 - 洛谷](https://www.luogu.com.cn/problem/P1064) （主附件依赖）

[P2014 [CTSC1997] 选课 - 洛谷](https://www.luogu.com.cn/problem/P2014) （树上背包，见 **18.6.3**）

### 19.2.7 背包问题选型速记

| 背包类型 | 遍历顺序 | 核心技巧 |
|---------|---------|---------|
| 0-1 背包 | 容量**逆序** | 保证每物只用一次 |
| 完全背包 | 容量**正序** | 允许重复选用 |
| 多重背包 | 二进制拆分 → 0-1 | 拆成 $\log cnt$ 组 |
| 分组背包 | 容量逆序 → 组内枚举 | 每组至多选一个 |
| 二维费用 | 两维均逆序 | 添加第二维容量 |
| 有依赖 | 树上分组背包 / 组合枚举 | 选子必选父 |

---

## 19.3 区间 DP

状态为区间 $[l, r]$，按长度从小到大递推。经典转移：枚举分割点 $k$。

### 19.3.1 石子合并（线性 & 环形）

```python
def stone_merge(a: list[int]) -> int:
    """线性石子合并最小代价，O(n³)"""
    n = len(a)
    pref = [0] * (n + 1)
    for i in range(n):
        pref[i + 1] = pref[i] + a[i]

    INF = 10 ** 18
    dp = [[INF] * n for _ in range(n)]
    for i in range(n):
        dp[i][i] = 0

    for length in range(2, n + 1):
        for l in range(n - length + 1):
            r = l + length - 1
            cost = pref[r + 1] - pref[l]
            for k in range(l, r):
                dp[l][r] = min(dp[l][r], dp[l][k] + dp[k + 1][r] + cost)
    return dp[0][n - 1]
```

**环形石子合并**：将数组复制一份（`a + a`），做长度为 $2n$ 的区间 DP，取所有长度为 $n$ 的区间答案的最值。

```python
def stone_merge_circle(a: list[int]) -> int:
    """环形石子合并最小代价"""
    a2 = a + a
    n = len(a)
    m = 2 * n
    pref = [0] * (m + 1)
    for i in range(m):
        pref[i + 1] = pref[i] + a2[i]

    INF = 10 ** 18
    dp = [[INF] * m for _ in range(m)]
    for i in range(m):
        dp[i][i] = 0

    for length in range(2, n + 1):     # 只算到 n
        for l in range(m - length + 1):
            r = l + length - 1
            cost = pref[r + 1] - pref[l]
            for k in range(l, r):
                dp[l][r] = min(dp[l][r], dp[l][k] + dp[k + 1][r] + cost)

    return min(dp[i][i + n - 1] for i in range(n))
```

[P1775 石子合并（弱化版） - 洛谷](https://www.luogu.com.cn/problem/P1775) （线性）

[P1880 [NOI1995] 石子合并 - 洛谷](https://www.luogu.com.cn/problem/P1880) （环形）

### 19.3.2 矩阵链乘法

```python
def matrix_chain_order(dims: list[int]) -> int:
    """dims = [p0, p1, ..., pn]，矩阵 Ai 尺寸为 dims[i-1]×dims[i]，求最少乘法次数"""
    n = len(dims) - 1
    INF = 10 ** 18
    dp = [[INF] * n for _ in range(n)]
    for i in range(n):
        dp[i][i] = 0

    for length in range(2, n + 1):
        for l in range(n - length + 1):
            r = l + length - 1
            for k in range(l, r):
                cost = dims[l] * dims[k + 1] * dims[r + 1]
                dp[l][r] = min(dp[l][r], dp[l][k] + dp[k + 1][r] + cost)
    return dp[0][n - 1]
```

[P1063 [NOIP2006 提高组] 能量项链 - 洛谷](https://www.luogu.com.cn/problem/P1063) （矩阵链乘变形）

### 19.3.3 最长回文子序列

```python
def longest_palindrome_subseq(s: str) -> int:
    """最长回文子序列长度"""
    n = len(s)
    dp = [[0] * n for _ in range(n)]
    for i in range(n):
        dp[i][i] = 1
    for length in range(2, n + 1):
        for l in range(n - length + 1):
            r = l + length - 1
            if s[l] == s[r]:
                dp[l][r] = dp[l + 1][r - 1] + 2
            else:
                dp[l][r] = max(dp[l + 1][r], dp[l][r - 1])
    return dp[0][n - 1]
```

[516. 最长回文子序列 - 力扣（LeetCode）](https://leetcode.cn/problems/longest-palindromic-subsequence/)

### 19.3.4 涂色 / 染色问题

```python
def paint_min_times(s: str) -> int:
    """P4170 涂色：每次可把区间涂成同一颜色，求最少涂色次数"""
    n = len(s)
    INF = 10 ** 18
    dp = [[INF] * n for _ in range(n)]
    for i in range(n):
        dp[i][i] = 1
    for length in range(2, n + 1):
        for l in range(n - length + 1):
            r = l + length - 1
            if s[l] == s[r]:
                dp[l][r] = min(dp[l + 1][r], dp[l][r - 1])
            else:
                for k in range(l, r):
                    dp[l][r] = min(dp[l][r], dp[l][k] + dp[k + 1][r])
    return dp[0][n - 1]
```

[P4170 [CQOI2007] 涂色 - 洛谷](https://www.luogu.com.cn/problem/P4170)

### 19.3.5 区间 DP 常用技巧

| 技巧 | 说明 | 例题 |
|------|------|------|
| 破环成链 | 数组复制一份，滑窗取最值 | P1880 石子合并 |
| 枚举分割点 | $dp[l][r] = \min(dp[l][k] + dp[k+1][r] + cost)$ | 石子合并/矩阵链乘 |
| 两端删除/添加 | $dp[l][r]$ 由 $dp[l+1][r]$ 和 $dp[l][r-1]$ 转移 | 回文/涂色 |
| 记录决策点 | `opt[l][r]` 用于四边形不等式优化 | **19.8.3** |

---

## 19.4 树形 DP

在树上做 DP，通常自底向上（后序遍历），父节点聚合子节点信息。

> **完整实现见 18.6（树形DP）和 18.7（换根DP）**，此处仅列常见模型速查。

| 模型 | 状态 | 转移要点 | 例题 |
|------|------|---------|------|
| 最大独立集 | `dp[u][0/1]` 不选/选 u | `dp0[u]=Σmax(dp0[v],dp1[v])`, `dp1[u]=w[u]+Σdp0[v]` | P1352 |
| 最小点覆盖 | `dp[u][0/1]` | `dp0[u]=Σdp1[v]`, `dp1[u]=1+Σmin` | P2016 |
| 树上背包 | `dp[u][j]` 子树选 j 个 | 分组背包合并子树 | P2014 |
| 树的直径 | 最长+次长向下路径 | `f[u]+f[v]+w` 更新答案 | **18.2.2** |
| 换根 DP | 第一次定根 + 第二次换根 | `e/op/compose` 框架 | **18.7** |

---

## 19.5 状压 DP

用二进制 `mask` 表示集合的选取状态，$n \le 20$ 时可行。

> **基础模板（TSP、子集枚举、Gosper's Hack）见 14.6**，此处补充棋盘覆盖和子集DP。

### 19.5.1 棋盘覆盖（轮廓线思想）

```python
def chessboard_cover(n: int, m: int, valid: callable) -> int:
    """n行m列棋盘状压DP框架
    valid(s1, s2): 判断行状态 s1 和 s2 是否兼容
    """
    MOD = 10 ** 9 + 7
    states = [s for s in range(1 << m) if ok_row(s)]  # 行内合法状态

    # 预处理相邻行转移
    trans = {s: [] for s in states}
    for s1 in states:
        for s2 in states:
            if valid(s1, s2):
                trans[s1].append(s2)

    dp = {s: 1 for s in states}  # 第一行
    for _ in range(1, n):
        ndp = {s: 0 for s in states}
        for s2 in states:
            for s1 in trans[s2]:
                ndp[s2] = (ndp[s2] + dp[s1]) % MOD
        dp = ndp
    return sum(dp.values()) % MOD


def ok_row(mask: int) -> bool:
    """判断单行内无相邻1（以P1896互不侵犯为例）"""
    return (mask & (mask >> 1)) == 0
```

[P1896 [SCOI2005] 互不侵犯 - 洛谷](https://www.luogu.com.cn/problem/P1896)

[P1879 [USACO06NOV] Corn Fields G - 洛谷](https://www.luogu.com.cn/problem/P1879)

[P2704 [NOI2001] 炮兵阵地 - 洛谷](https://www.luogu.com.cn/problem/P2704)

### 19.5.2 枚举子集 DP

常见模式：`dp[mask]` 由 `dp[mask ^ sub]` 转移，枚举 `mask` 的所有子集，总复杂度 $O(3^n)$。

```python
def subset_dp(n: int, cost: list[int]) -> int:
    """将 n 个元素划分成若干组，每组代价为 cost[mask]，求最小总代价"""
    INF = 10 ** 18
    dp = [INF] * (1 << n)
    dp[0] = 0
    for mask in range(1, 1 << n):
        sub = mask
        while sub:
            if dp[mask ^ sub] != INF:
                dp[mask] = min(dp[mask], dp[mask ^ sub] + cost[sub])
            sub = (sub - 1) & mask
    return dp[(1 << n) - 1]
```

[P3052 [USACO12MAR] Cows in a Skyscraper G - 洛谷](https://www.luogu.com.cn/problem/P3052)

### 19.5.3 状压 DP 常见模型

| 模型 | 状态含义 | 复杂度 | 例题 |
|------|---------|--------|------|
| TSP / 哈密顿路径 | `dp[mask][i]` 已访问集合+当前位置 | $O(n^2 2^n)$ | P1433 |
| 棋盘覆盖 | `dp[row][mask]` 当前行的放置状态 | $O(n \cdot 4^m)$ | P1896 |
| 枚举子集分组 | `dp[mask]` 已分配集合 | $O(3^n)$ | P3052 |
| 期望状压 | 逆推，`dp[mask]` 当前集合到终点的期望 | $O(2^n)$ | P2473 |

---

## 19.6 数位 DP

统计 $[1, n]$（或 $[l, r]$）内满足数字位性质的数量。核心：**记忆化搜索 + `tight` / `lead_zero` 标记**。

### 19.6.1 通用模板

```python
from functools import lru_cache

def digit_dp(n: int) -> int:
    """统计 [1, n] 内满足条件的数的个数"""
    s = str(n)

    @lru_cache(None)
    def dfs(pos: int, tight: bool, lead_zero: bool, *extra) -> int:
        """
        pos: 当前处理到的位（0-indexed from 左端）
        tight: 前面填的数字是否和 n 的前缀完全相同
        lead_zero: 是否还有前导零
        extra: 题目相关的额外状态（如前一位数字等）
        """
        if pos == len(s):
            return 1 if not lead_zero else 0  # 排除数字 0
        limit = int(s[pos]) if tight else 9
        ans = 0
        for d in range(limit + 1):
            nxt_tight = tight and (d == limit)
            nxt_lead = lead_zero and (d == 0)
            # 根据题目条件剪枝/转移 extra
            if 满足条件:
                ans += dfs(pos + 1, nxt_tight, nxt_lead, *new_extra)
        return ans

    return dfs(0, True, True)
```

> **处理 $[l, r]$ 区间**：`solve(r) - solve(l - 1)` 前缀和思想。

### 19.6.2 经典例题：不含 49

```python
from functools import lru_cache

def count_no_49(n: int) -> int:
    """统计 [0, n] 中十进制表示不含连续 '49' 的数的个数"""
    s = str(n)

    @lru_cache(None)
    def dfs(pos: int, tight: bool, prev_is_4: bool) -> int:
        if pos == len(s):
            return 1
        limit = int(s[pos]) if tight else 9
        ans = 0
        for d in range(limit + 1):
            if prev_is_4 and d == 9:
                continue
            ans += dfs(pos + 1, tight and (d == limit), d == 4)
        return ans

    return dfs(0, True, False)
```

[P2657 [SCOI2009] windy 数 - 洛谷](https://www.luogu.com.cn/problem/P2657) （相邻数字差 $\ge 2$）

[260. 只出现一次的数字 III 相关 - 力扣（LeetCode）](https://leetcode.cn/problems/single-number-iii/) （位运算）

[P4124 [CQOI2016] 手机号码 - 洛谷](https://www.luogu.com.cn/problem/P4124) （多状态数位DP）

### 19.6.3 数位 DP 常见状态维度

| 维度 | 含义 | 典型题目 |
|------|------|---------|
| `pos` | 当前位下标 | 所有题 |
| `tight` | 是否顶到上界 | 所有题 |
| `lead_zero` | 是否前导零 | 不含前导零的统计 |
| `prev` | 上一位填了什么 | windy 数 |
| `sum_mod` | 各位和 / 模值 | 能被某数整除 |
| `cnt` | 某数字出现次数 | 数字统计 |
| `mask` | 0-9 哪些数字出现过 | 数字集合类 |
| `is_4 / is_9` | 特定前缀标记 | P4124 |

---

## 19.7 概率 DP / 期望 DP

### 19.7.1 核心性质

**期望的线性性**：$E[X+Y] = E[X] + E[Y]$，即使 $X$ 和 $Y$ 不独立也成立。

**两种推法**：
- **正推（概率DP）**：从起点推概率分布，用 $P(\text{到状态})$ 辅助求期望
- **逆推（期望DP）**：从终点倒推，$E[u] = \sum P_{u\to v} \cdot (E[v] + w_{u\to v})$

### 19.7.2 DAG 上的期望 DP

```python
from collections import deque

def dag_expected_path(n: int, edges: list[tuple[int, int, int]],
                      start: int, end: int) -> float:
    """DAG 上从 start 到 end 的期望路径长度（正推）。
    edges = [(u, v, w), ...]，保证 u < v（拓扑序）或手动拓扑排序"""
    g = [[] for _ in range(n + 1)]
    indeg = [0] * (n + 1)
    outdeg = [0] * (n + 1)
    for u, v, w in edges:
        g[u].append((v, w))
        indeg[v] += 1
        outdeg[u] += 1

    prob = [0.0] * (n + 1)  # 到达该点的概率
    exp = [0.0] * (n + 1)   # 到达该点的期望长度
    prob[start] = 1.0

    q = deque([i for i in range(1, n + 1) if indeg[i] == 0])
    while q:
        u = q.popleft()
        if outdeg[u] == 0:
            continue
        for v, w in g[u]:
            p = 1.0 / outdeg[u]
            prob[v] += prob[u] * p
            exp[v] += p * (exp[u] + prob[u] * w)
            indeg[v] -= 1
            if indeg[v] == 0:
                q.append(v)
    return exp[end]
```

[P4316 绿豆蛙的归宿 - 洛谷](https://www.luogu.com.cn/problem/P4316)

### 19.7.3 自环转移处理

当 DP 方程中左右同时出现 $E[i]$（如优惠券收集问题），需要移项化简。

**优惠券收集问题**（期望次数）：
$$E = n \cdot \sum_{i=1}^{n} \frac{1}{i} = n \cdot H_n$$

```python
def coupon_collector_expected(n: int) -> float:
    """收集 n 种优惠券的期望购买次数 = n * H_n"""
    return n * sum(1.0 / i for i in range(1, n + 1))
```

**一般自环处理**：若 $E[i] = a + b \cdot E[i] + c \cdot E[j]$，则移项得 $E[i] = \frac{a + c \cdot E[j]}{1 - b}$。

[P1291 [SHOI2002] 百事世界杯之旅 - 洛谷](https://www.luogu.com.cn/problem/P1291)

### 19.7.4 期望转概率技巧

$$E[X] = \sum_{i=1}^{\infty} P(X \ge i)$$

适用于求"最大值 / 连续成功次数"等的期望，将期望转为概率后缀和。

### 19.7.5 概率/期望 DP 常见题型

| 题型 | 方法 | 例题 |
|------|------|------|
| DAG 期望路径 | 正推概率 + 期望，拓扑序 | P4316 |
| 优惠券收集 | 自环移项 / 调和数公式 | P1291 |
| 掷骰子/硬币 | 概率DP + 条件转移 | — |
| 有后效性期望 | 高斯消元解方程 | — |
| 期望状压 | 逆推枚举后继状态 | P2473 |
| 游戏胜负概率 | 马尔可夫链 + DP | — |

[P1850 [NOIP2016 提高组] 换教室 - 洛谷](https://www.luogu.com.cn/problem/P1850) （期望 DP + Floyd 预处理）

[P3802 小魔女帕琪 - 洛谷](https://www.luogu.com.cn/problem/P3802) （组合概率 + 期望线性性）

[837. 新 21 点 - 力扣（LeetCode）](https://leetcode.cn/problems/new-21-game/) （概率 DP + 滑动窗口）

---

## 19.8 DP 优化

### 19.8.1 滚动数组

当 `dp[i][*]` 仅依赖 `dp[i-1][*]` 时，可用两行交替或一维逆序。

```python
# 两行交替
prev, cur = [0] * (W + 1), [0] * (W + 1)
for i in range(1, n + 1):
    for j in range(W + 1):
        cur[j] = max(prev[j], prev[j - w] + v if j >= w else 0)
    prev, cur = cur, prev  # 交换引用
```

0-1 背包的一维逆序（见 **19.2.1**）本质上就是滚动了物品维度。

### 19.8.2 单调队列优化 DP

当转移形如 $dp[i] = \max_{j \in [i-k, i-1]} \{ dp[j] + A_j \} + B_i$ 且窗口随 $i$ 滑动时适用。

**经典场景**：多重背包 $O(nW)$、滑动窗口最大值转移。

```python
from collections import deque

def knapsack_multiple_monoqueue(weights: list[int], values: list[int],
                                 counts: list[int], W: int) -> int:
    """多重背包单调队列优化，O(n*W)"""
    dp = [0] * (W + 1)
    for w, v, c in zip(weights, values, counts):
        ndp = dp[:]
        for r in range(w):  # 按模 w 余数分组
            q = deque()     # 存储 (候选值, 位置)
            for j in range(r, W + 1, w):
                # 当前物品的价值贡献
                cur = dp[j] - (j // w) * v
                # 弹出队尾劣于 cur 的候选
                while q and q[-1][0] <= cur:
                    q.pop()
                q.append((cur, j))
                # 弹出超出 c 个物品范围的队首
                while q and (j - q[0][1]) // w > c:
                    q.popleft()
                ndp[j] = max(ndp[j], q[0][0] + (j // w) * v)
        dp = ndp
    return dp[W]
```

**通用滑动窗口 DP 框架**：
```python
from collections import deque

def sliding_window_dp(n: int, k: int, a: list[int]) -> list[int]:
    """dp[i] = max(dp[j]) + a[i], 其中 j ∈ [i-k, i-1]"""
    dp = [0] * n
    q = deque()  # 存储下标，维护 dp 值递减
    for i in range(n):
        while q and q[0] < i - k:
            q.popleft()  # 过期
        if q:
            dp[i] = dp[q[0]] + a[i]
        else:
            dp[i] = a[i]
        while q and dp[q[-1]] <= dp[i]:
            q.pop()  # 维护单调递减
        q.append(i)
    return dp
```

[P1886 滑动窗口 /【模板】单调队列 - 洛谷](https://www.luogu.com.cn/problem/P1886)

[P1776 宝物筛选 - 洛谷](https://www.luogu.com.cn/problem/P1776) （多重背包单调队列优化）

### 19.8.3 斜率优化 DP（简述）

当转移可化为 $dp[i] = \min\{ Y_j - K_i \cdot X_j \} + C_i$ 形式时，维护**下凸壳**（求 min）或**上凸壳**（求 max），用单调队列维护凸包。$O(n)$。

经典入门题：[P3195 [HNOI2008] 玩具装箱 - 洛谷](https://www.luogu.com.cn/problem/P3195)。

> 斜率优化在 CSP/NOIP 中偶有涉及，省选及以上常见。实现注意浮点精度，建议用交叉相乘比较斜率。

### 19.8.4 四边形不等式优化（简述）

若权值函数 $w(l,r)$ 满足四边形不等式，则区间 DP 的最优决策点 $opt[l][r]$ 满足 $opt[l][r-1] \le opt[l][r] \le opt[l+1][r]$，可将 $O(n^3)$ 降为 $O(n^2)$。

经典题目：[P4767 [IOI2000] 邮局 - 洛谷](https://www.luogu.com.cn/problem/P4767)、[P1912 [NOI2009] 诗人小G - 洛谷](https://www.luogu.com.cn/problem/P1912)。

### 19.8.5 其他优化技巧

| 技巧 | 适用场景 | 说明 |
|------|---------|------|
| 记忆化搜索 | 状态顺序不清晰 | `functools.lru_cache`，见 **11.3** |
| 二进制拆分 | 多重背包 | 将 $c$ 拆成 $\log c$ 组 0-1，见 **19.2.3** |
| 差分优化 | 区间整体加 | 用于 DP 转移中的区间操作 |
| 数据结构优化 | 区间最值查询转移 | 线段树 / BIT 维护 DP 值 |
| CDQ 分治 | 偏序 + DP | 一维排序、二维分治、三维数据结构 |

---

## DP 选型速记

| 需求 | DP 类型 | 复杂度 | 关键技巧 |
|------|--------|--------|---------|
| 序列最优子结构 | 线性 DP | $O(n)$ ~ $O(n^2)$ | 定状态+找转移 |
| 选或不选组合最优 | 背包 DP | $O(nW)$ | 逆序/正序遍历 |
| 相邻/合并问题 | 区间 DP | $O(n^3)$ | 枚举长度+分割点 |
| 树上的最优化 | 树形 DP | $O(n)$ | 后序聚合，见 **18.6** |
| $n \le 20$ 集合选择 | 状压 DP | $O(2^n)$ ~ $O(3^n)$ | 位运算，见 **15.6** |
| 数字位性质统计 | 数位 DP | $O(\text{位数} \times \text{状态})$ | 记忆化 + tight/lead_zero |
| 随机过程的期望 | 概率/期望 DP | $O(n)$ ~ $O(n^2)$ | 正推/逆推，期望线性性 |
| 滑动窗口最值转移 | 单调队列优化 | $O(n)$ | deque 维护单调性 |
| 凸壳形式转移 | 斜率优化 | $O(n)$ | 维护凸包，交叉相乘 |
| 区间DP决策单调 | 四边形不等式 | $O(n^2)$ | `opt[l][r-1] ≤ opt[l][r] ≤ opt[l+1][r]` |

# 20 博弈论

博弈论研究多个决策者之间的策略互动。算法竞赛中主要考察**公平组合游戏**（Impartial Combinatorial Game, ICG）：两名玩家轮流操作，可操作集合仅取决于当前局面，与玩家身份无关，无法操作者输。

> **核心思想**：判定局面是必胜态（N-position）还是必败态（P-position），以及构造必胜策略。

---

## 20.1 基本概念

### P 态与 N 态

| 状态 | 定义 | 判定 |
|------|------|------|
| **P-position**（必败态） | 上一步玩家必胜（Previous player wins） | 所有后继都是 N 态 |
| **N-position**（必胜态） | 下一步玩家必胜（Next player wins） | 存在至少一个后继是 P 态 |

**递推规则**：
1. 终态（无法操作）是 P 态。
2. 若当前状态存在**至少一个后继**是 P 态 → 当前为 N 态（可以走到必败态交给对手）。
3. 若当前状态**所有后继**都是 N 态 → 当前为 P 态（无论如何走都给对手必胜态）。

### 公平组合游戏（ICG）的性质

- 两人轮流操作，可执行的操作与玩家身份无关
- 无法操作者输（Normal Play）
- 有限步内必然结束
- 信息完全公开（无随机、无隐藏信息）

> **反博弈（Misère Play）**：无法操作者**赢**。常见 Nim 变种，结论见 **19.4**。

---

## 20.2 巴什博弈（Bash Game）

**规则**：一堆 $n$ 个石子，每次取 $[1, m]$ 个，取光者胜。

**结论**：$n \bmod (m+1) = 0$ 时先手必败，否则先手必胜。

```python
def bash_game(n: int, m: int) -> bool:
    """返回 True 表示先手必胜"""
    return n % (m + 1) != 0
```

**策略**：若先手必胜，第一次取 $n \bmod (m+1)$ 个，此后每次取 $(m+1) - \text{对手上次取的数量}$，保持剩余石子数是 $m+1$ 的倍数。

```python
def bash_first_move(n: int, m: int) -> int:
    """先手必胜时返回第一次应取数量，必败返回 -1"""
    r = n % (m + 1)
    return r if r != 0 else -1
```

**变种**：取最后一个输（反巴什博弈）→ $n \bmod (m+1) = 1$ 时先手必败（$n=1$ 特判）。

[P3150 pb的游戏（1） - 洛谷](https://www.luogu.com.cn/problem/P3150)

[292. Nim 游戏 - 力扣（LeetCode）](https://leetcode.cn/problems/nim-game/) （$m$ 不限的巴什）

---

## 20.3 尼姆博弈（Nim Game）

**规则**：$n$ 堆石子，第 $i$ 堆有 $a_i$ 个。每次任选一堆取任意数量（$\ge 1$），取光者胜。

**Bouton 定理**：$X = a_1 \oplus a_2 \oplus \cdots \oplus a_n \neq 0$ 时先手必胜。

```python
def nim_game(piles: list[int]) -> bool:
    """返回 True 表示先手必胜"""
    xor_sum = 0
    for x in piles:
        xor_sum ^= x
    return xor_sum != 0
```

**构造第一步取法**（字典序最小）：
```python
def nim_first_move(piles: list[int]) -> tuple[int, int] | None:
    """返回 (取的数量, 从第几堆取，1-indexed)，若必败返回 None"""
    xor_sum = 0
    for x in piles:
        xor_sum ^= x
    if xor_sum == 0:
        return None  # 必败
    for i, a in enumerate(piles):
        target = a ^ xor_sum
        if target < a:
            return (a - target, i + 1)
    return None  # 理论上不会到这里
```

**变形**：每次必须取至少 1 个且至多 $k$ 个 → 每堆的 SG 值为 $a_i \bmod (k+1)$，总异或即可。

[P2197 【模板】Nim 游戏 - 洛谷](https://www.luogu.com.cn/problem/P2197)

---

## 20.4 反尼姆博弈（Anti-Nim / Misère Nim）

**规则**：同 Nim，但**取光者输**。

**SJ 定理**：设所有堆石子数的异或和为 $X$，所有堆的数量是否全为 1：
- 若**所有堆都为 1**：堆数为**偶数**则先手必胜
- 否则：$X \neq 0$ 则先手必胜

```python
def anti_nim(piles: list[int]) -> bool:
    """Misère Nim：取光者输，返回 True 表示先手必胜"""
    all_one = all(x == 1 for x in piles)
    xor_sum = 0
    for x in piles:
        xor_sum ^= x
    if all_one:
        return len(piles) % 2 == 0
    return xor_sum != 0
```

> **SJ 定理**可以推广到更一般的 Anti-SG 游戏：若所有子游戏 SG 值 $\le 1$（即只有 0 或 1），则总 SG 为 0 且子游戏 SG=1 的个数为偶数时先手必胜；否则总 SG $\neq$ 0 时先手必胜。

---

## 20.5 阶梯 Nim（Staircase Nim）

**规则**：$n$ 级台阶，每级有一些石子。每次将第 $i$ 级（$i \ge 1$）的任意数量石子移到第 $i-1$ 级。移到**地面**（第 0 级）的石子不能再移动。无法操作者输。

**结论**：只看**奇数级台阶**上石子数的异或和。

```python
def staircase_nim(stairs: list[int]) -> bool:
    """stairs[1..n] 为每级石子数，stairs[0] 是地面（忽略）"""
    xor_sum = 0
    for i in range(1, len(stairs)):
        if i & 1:            # 只看奇数级
            xor_sum ^= stairs[i]
    return xor_sum != 0
```

**为什么只看奇数级？** 偶数级石子移到奇数级等价于"丢弃"（对手可以再移到偶数级），不影响必胜必败判定。

**经典转化**：棋子左移问题（如 POJ 1704 Georgia and Bob）。将相邻棋子的空格数视为石子堆，转化为阶梯 Nim。

[P3480 [POI2009] KAM-Pebbles - 洛谷](https://www.luogu.com.cn/problem/P3480)

---

## 20.6 NimK（Moore's Nim）

**规则**：同 Nim，但每次**至多可从 $k$ 堆**中各取任意数量。

**结论**：将所有 $a_i$ 写成二进制，若**每一位上 1 的个数**都是 $k+1$ 的倍数，则先手必败。

```python
def nim_k(piles: list[int], k: int) -> bool:
    """每次最多从 k 堆取，返回 True 表示先手必胜"""
    if not piles:
        return False
    max_bit = max(piles).bit_length()
    for bit in range(max_bit):
        cnt = sum(1 for x in piles if (x >> bit) & 1)
        if cnt % (k + 1) != 0:
            return True
    return False
```

> $k=1$ 时退化为普通 Nim（每位 1 的个数为偶数是 $k+1=2$ 的倍数）。

---

## 20.7 威佐夫博弈（Wythoff Game）

**规则**：两堆石子 $(a, b)$。每次可从任一堆取任意数量，或从**两堆同时取相同数量**。取光者胜。

**结论**：设 $a \le b$，令 $k = b - a$，若 $a = \lfloor k \cdot \phi \rfloor$（$\phi = \frac{1+\sqrt{5}}{2}$ 为黄金分割比），则先手必败。

```python
import math

def wythoff(a: int, b: int) -> bool:
    """返回 True 表示先手必胜"""
    if a > b:
        a, b = b, a
    k = b - a
    phi = (1 + math.sqrt(5)) / 2
    return a != int(k * phi)
```

**精度注意**：$k$ 较大时浮点误差可能影响结果。高精度版：

```python
import decimal
decimal.getcontext().prec = 50

def wythoff_precise(a: int, b: int) -> bool:
    """高精度威佐夫，适用于大数"""
    if a > b:
        a, b = b, a
    k = b - a
    sqrt5 = decimal.Decimal(5).sqrt()
    phi = (1 + sqrt5) / 2
    return a != int(decimal.Decimal(k) * phi)
```

**必败态序列**（奇异局势）：$(0,0), (1,2), (3,5), (4,7), (6,10), (8,13), \dots$

[P2252 [SHOI2002] 取石子游戏 |【模板】威佐夫博弈 - 洛谷](https://www.luogu.com.cn/problem/P2252)

---

## 20.8 斐波那契博弈（Fibonacci Game）

**规则**：一堆 $n$ 个石子。先手第 1 次不能取完（即不能取 $n$）；之后每次取的数量 $\le$ 对手上次取的数量 $\times 2$。取光者胜。

**结论**：$n$ 是斐波那契数 $\implies$ 先手必败；否则先手必胜（第一次取最小斐波那契分量）。

**齐肯多夫定理**（Zeckendorf）：任何正整数可唯一表示为不连续的斐波那契数之和。

```python
def fibonacci_game(n: int) -> int:
    """先手必胜返回第一次应取数量，必败返回 -1"""
    # 生成不超过 n 的斐波那契数列
    fib = [1, 2]
    while fib[-1] < n:
        fib.append(fib[-1] + fib[-2])
    if fib[-1] == n:       # n 本身是斐波那契数
        return -1           # 先手必败
    # 取最小的斐波那契拆分分量
    for f in reversed(fib):
        if f <= n:
            n -= f
        if n == 0:
            return f
    return -1
```

---

## 20.9 SG 函数（Sprague-Grundy）

SG 函数是公平组合博弈的**通用解法**，将任意局面映射为一个非负整数。

### 20.9.1 定义

$$\text{SG}(x) = \operatorname{mex}\{\text{SG}(y) \mid y \text{ 是 } x \text{ 的后继状态}\}$$

其中 $\operatorname{mex}(S)$ = 不在集合 $S$ 中的最小非负整数。

**性质**：
- SG $= 0$ $\iff$ P-position（必败态）
- SG $> 0$ $\iff$ N-position（必胜态）
- SG 值上界通常不超过后继状态数

### 20.9.2 SG 打表模板

```python
def compute_sg(n: int, moves: list[int]) -> list[int]:
    """计算 0..n 的 SG 值，moves 为可选的取石子数量集合"""
    sg = [0] * (n + 1)
    for i in range(1, n + 1):
        appeared = set()
        for m in moves:
            if i >= m:
                appeared.add(sg[i - m])
        g = 0
        while g in appeared:
            g += 1
        sg[i] = g
    return sg
```

**示例**：巴什博弈（$m=3$）的 SG 序列：`[0, 1, 2, 3, 0, 1, 2, 3, 0, ...]` → `sg[i] = i % 4`。

### 20.9.3 DAG 上的 SG（记忆化搜索）

当状态转移不是简单线性时，用 DFS 计算 SG。

```python
import sys
sys.setrecursionlimit(10 ** 6)

def dag_sg(u: int, g: list[list[int]], memo: list[int]) -> int:
    """DAG 上节点 u 的 SG 值"""
    if memo[u] != -1:
        return memo[u]
    appeared = set()
    for v in g[u]:
        appeared.add(dag_sg(v, g, memo))
    sg_val = 0
    while sg_val in appeared:
        sg_val += 1
    memo[u] = sg_val
    return sg_val
```

### 20.9.4 SG 定理

**总游戏的 SG 值 = 各子游戏 SG 值的异或和。**

$$\text{SG}(G) = \text{SG}(G_1) \oplus \text{SG}(G_2) \oplus \cdots \oplus \text{SG}(G_k)$$

总 SG $\neq 0$ → 先手必胜。这是 Nim 博弈的推广——Nim 中每堆的 SG 值就是石子数本身。

```python
def solve_sg_game(states: list[int], moves: list[int]) -> bool:
    """多子游戏：先手必胜？states 为各子游戏的状态值"""
    sg = compute_sg(max(states), moves)
    xor_sum = 0
    for s in states:
        xor_sum ^= sg[s]
    return xor_sum != 0
```

---

## 20.10 SG 定理的经典应用

### 20.10.1 树上删边游戏

**规则**：给定一棵树，轮流删除一条边，不连通的部分丢弃，无法操作者输。

**结论**：$\text{SG}(u) = \bigoplus_{v \in \text{children}(u)} (\text{SG}(v) + 1)$

```python
def tree_colon_principle(g: list[list[int]], u: int = 1, parent: int = 0) -> int:
    """树上删边游戏的 SG 值，g 为邻接表（1-indexed）"""
    sg = 0
    for v in g[u]:
        if v != parent:
            sg ^= (tree_colon_principle(g, v, u) + 1)
    return sg
```

> 根节点 SG $\neq 0$ → 先手必胜。此结论称为 **Colon 原理**。

[P8647 [USACO13JAN] Game on Tree G - 洛谷](https://www.luogu.com.cn/problem/P8647)

### 20.10.2 翻硬币游戏

**规则**：一排硬币（正/反），每次翻转一个区间，目标全正。每个硬币独立。

**结论**：每个反面硬币的位置 $i$ 视为一个大小为 $i$ 的 Nim 堆（或只考虑每个连续反面段的 SG），总异或即可。

> 翻硬币问题通常可以转化为**每个正面硬币为独立的 Nim 堆**，将局面 SG 转化为各硬币 SG 的异或。

### 20.10.3 分割游戏（劈石子）

每次将一堆石子分成两堆（或更多），各堆 SG 值异或后求 mex。

```python
def split_game_sg(n: int) -> list[int]:
    """每次将一堆分成两堆（非空），求 0..n 的 SG 值"""
    sg = [0] * (n + 1)
    for i in range(1, n + 1):
        appeared = set()
        for a in range(1, i):      # 分成 a 和 i-a 两堆
            b = i - a
            appeared.add(sg[a] ^ sg[b])
        g = 0
        while g in appeared:
            g += 1
        sg[i] = g
    return sg
```

---

## 20.11 其他博弈模型

### 20.11.1 对称博弈

若局面具有对称性，先手可模仿对手操作保持对称 → 先手必胜（除非初始即终态）。

**经典题**：圆环上放石子、棋盘上走子。策略：先手占据对称中心，此后模仿对手。

### 20.11.2 有向图游戏（DG 游戏）

局面用有向图表示，节点是状态，边是可到达的后继。SG 函数直接适用于任意 DAG（或带环但需特殊处理的图）。

### 20.11.3 减法游戏

一堆 $n$ 个石子，每次可取数量来自集合 $S = \{s_1, s_2, \dots\}$。

SG 递推：`sg[i] = mex{sg[i-s] | s ∈ S, i ≥ s}`。当 $S$ 较小时可打表找循环节。

### 20.11.4 Anti-SG（反公平组合游戏）

无法操作者**赢**。此时需要 **SJ 定理**（见 **19.4**）来判定：

设 $\text{SG}$ 为总 SG 值，若所有子游戏的 SG $\le 1$：
- $\text{SG} = 0$ 且 SG=1 的子游戏个数为**偶数** → 先手胜
- 否则 $\text{SG} \neq 0$ → 先手胜

### 20.11.5 环形博弈 / 两堆取石子变种

常见变种：每次只能从某一堆取，或同时从两堆取但有不同的限制。无法直接用 SG 时，**打表找规律**是竞赛中最实用的方法。

---

## 博弈论选型速记

| 博弈类型 | 判定条件 | 复杂度 |
|---------|---------|--------|
| 巴什博弈 | $n \bmod (m+1) \neq 0$ | $O(1)$ |
| Nim | $\oplus a_i \neq 0$ | $O(n)$ |
| Anti-Nim (Misère) | SJ 定理（全 1 则看奇偶，否则看异或） | $O(n)$ |
| 阶梯 Nim | 只看奇数阶异或 | $O(n)$ |
| NimK | 每位 1 的个数不全是 $k+1$ 的倍数 | $O(n \log \max)$ |
| 威佐夫博弈 | $a \neq \lfloor (b-a) \cdot \phi \rfloor$ | $O(1)$ |
| 斐波那契博弈 | $n$ 非斐波那契数 | $O(\log n)$ |
| 一般 ICG | SG 函数 + SG 定理（子游戏异或） | 取决于状态数 |
| 树上删边 | $\text{SG}(u)=\oplus(\text{SG}(v)+1)$ | $O(n)$ |
| 翻硬币 | 每个硬币独立子游戏 → 异或 | $O(n)$ |
| 有向图博弈 | DAG 上 SG 记忆化搜索 | $O(n+m)$ |

> **竞赛建议**：遇到博弈题，优先尝试**小数据打表找规律**；若发现规律（如周期性、奇偶性），则可直接推导结论；若无明显规律，再套用 SG 函数。

# 21 计算几何

计算几何在竞赛中常见于中等难度以上题目。核心是**向量运算**（点积/叉积）以及基于此的几何关系判定。

> **精度问题**：计算几何大量使用浮点数，务必注意 EPS 的设置和比较方式。常用 `EPS = 1e-9` 或 `1e-12`。

---

## 21.1 基础几何对象

### 21.1.1 Point / Vector 类

```python
import math

class Point:
    __slots__ = ('x', 'y')
    def __init__(self, x: float = 0, y: float = 0):
        self.x = x
        self.y = y

    # ----- 基本运算 -----
    def __add__(self, other): return Point(self.x + other.x, self.y + other.y)
    def __sub__(self, other): return Point(self.x - other.x, self.y - other.y)
    def __mul__(self, k: float): return Point(self.x * k, self.y * k)
    def __truediv__(self, k: float): return Point(self.x / k, self.y / k)
    def __neg__(self): return Point(-self.x, -self.y)
    def __eq__(self, other): return abs(self.x - other.x) < EPS and abs(self.y - other.y) < EPS

    # ----- 向量运算 -----
    def dot(self, other) -> float:
        """点积 / 内积：a·b = |a||b|cosθ"""
        return self.x * other.x + self.y * other.y

    def cross(self, other) -> float:
        """叉积 / 外积：a×b = |a||b|sinθ (>0 逆时针, <0 顺时针, =0 共线)"""
        return self.x * other.y - self.y * other.x

    def length_sq(self) -> float:
        """模长的平方"""
        return self.x * self.x + self.y * self.y

    def length(self) -> float:
        """模长"""
        return math.hypot(self.x, self.y)

    def angle(self) -> float:
        """极角（与 x 轴正方向的夹角，(-π, π]）"""
        return math.atan2(self.y, self.x)

    def rotate(self, rad: float):
        """逆时针旋转 rad 弧度"""
        c, s = math.cos(rad), math.sin(rad)
        return Point(self.x * c - self.y * s, self.x * s + self.y * c)

    def normalize(self):
        """单位向量（方向相同，长度为 1）"""
        return self / self.length()

    def __repr__(self):
        return f"Point({self.x:.6f}, {self.y:.6f})"

EPS = 1e-9

def sgn(x: float) -> int:
    """符号函数：>0 返回 1，<0 返回 -1，=0 返回 0"""
    if x > EPS: return 1
    if x < -EPS: return -1
    return 0
```

**惯用命名**：后续模板中 `Vector = Point`，两者共用上述类。

### 21.1.2 常用辅助函数

```python
def dist_sq(a: Point, b: Point) -> float:
    """两点距离的平方"""
    return (a - b).length_sq()

def dist(a: Point, b: Point) -> float:
    """两点距离"""
    return (a - b).length()

def angle_between(a: Point, b: Point) -> float:
    """向量 a 到 b 的有向角（-π, π]"""
    return math.atan2(a.cross(b), a.dot(b))

def area2(a: Point, b: Point, c: Point) -> float:
    """三角形有向面积的 2 倍（ab × ac），>0 表示 ABC 逆时针"""
    return (b - a).cross(c - a)
```

---

## 21.2 线段与直线

### 21.2.1 点与线段的位置关系

```python
def on_segment(p: Point, a: Point, b: Point) -> bool:
    """p 是否在线段 ab 上（含端点）"""
    return sgn((a - p).cross(b - p)) == 0 and sgn((a - p).dot(b - p)) <= 0

def point_line_dist(p: Point, a: Point, b: Point) -> float:
    """点到线段 ab 所在直线的距离"""
    return abs((b - a).cross(p - a)) / (b - a).length()

def point_segment_dist(p: Point, a: Point, b: Point) -> float:
    """点到线段 ab 的最短距离"""
    if sgn((p - a).dot(b - a)) < 0:
        return dist(p, a)
    if sgn((p - b).dot(a - b)) < 0:
        return dist(p, b)
    return point_line_dist(p, a, b)
```

### 21.2.2 线段相交判定

```python
def segment_intersect(a: Point, b: Point, c: Point, d: Point) -> bool:
    """线段 ab 与 cd 是否相交（含端点）—— 跨立实验"""
    def _cross(o, p, q):
        return (p - o).cross(q - o)

    c1 = sgn(_cross(a, b, c))
    c2 = sgn(_cross(a, b, d))
    c3 = sgn(_cross(c, d, a))
    c4 = sgn(_cross(c, d, b))

    if c1 * c2 < 0 and c3 * c4 < 0:
        return True  # 严格相交
    # 共线情况（端点在线段上）
    if c1 == 0 and on_segment(c, a, b): return True
    if c2 == 0 and on_segment(d, a, b): return True
    if c3 == 0 and on_segment(a, c, d): return True
    if c4 == 0 and on_segment(b, c, d): return True
    return False

def segment_intersection_point(a: Point, b: Point, c: Point, d: Point) -> Point | None:
    """线段 ab 与 cd 的交点（严格相交，不重合）"""
    s1 = (b - a).cross(c - a)
    s2 = (b - a).cross(d - a)
    if sgn(s1 - s2) == 0:
        return None  # 平行或共线
    t = s1 / (s1 - s2)
    return c + (d - c) * t
```

[P1355 神秘大三角 - 洛谷](https://www.luogu.com.cn/problem/P1355) （点在三角形内）

### 21.2.3 极角排序

```python
from functools import cmp_to_key

def polar_cmp(p: Point, q: Point):
    """以原点为基准的极角比较（上半平面在前，按叉积排序）"""
    # 按所在半平面分：上半平面(含x轴正半轴)优先
    half_p = 1 if p.y > 0 or (p.y == 0 and p.x >= 0) else 0
    half_q = 1 if q.y > 0 or (q.y == 0 and q.x >= 0) else 0
    if half_p != half_q:
        return -1 if half_p > half_q else 1
    c = p.cross(q)
    if sgn(c) != 0:
        return -1 if c > 0 else 1
    # 共线：短的在前
    return -1 if p.length_sq() < q.length_sq() else 1
```

---

## 21.3 多边形

### 21.3.1 多边形面积

```python
def polygon_area(p: list[Point]) -> float:
    """任意多边形面积（顶点按顺序给出），顺时针/逆时针均可，返回绝对值"""
    n = len(p)
    s = 0.0
    for i in range(n):
        s += p[i].cross(p[(i + 1) % n])
    return abs(s) * 0.5
```

### 21.3.2 点在多边形内判定（射线法）

```python
def point_in_polygon(pt: Point, poly: list[Point]) -> int:
    """射线法判定点在多边形内：-1=外部, 0=边界上, 1=内部"""
    n = len(poly)
    cnt = 0
    for i in range(n):
        a, b = poly[i], poly[(i + 1) % n]
        if on_segment(pt, a, b):
            return 0  # 在边界上
        # 从 pt 向右发射水平射线，判断是否与边 ab 相交
        if a.y > b.y:
            a, b = b, a
        if sgn(pt.y - a.y) <= 0 or sgn(pt.y - b.y) > 0:
            continue
        cross_val = (b - a).cross(pt - a)
        if sgn(cross_val) > 0:  # 边在射线左侧（保证只算一次）
            cnt += 1
    return 1 if cnt & 1 else -1
```

[P1355 神秘大三角 - 洛谷](https://www.luogu.com.cn/problem/P1355)

### 21.3.3 多边形重心

```python
def polygon_centroid(poly: list[Point]) -> Point:
    """多边形重心（均匀密度）"""
    n = len(poly)
    area2_total = 0.0
    cx, cy = 0.0, 0.0
    for i in range(n):
        a, b = poly[i], poly[(i + 1) % n]
        cross_val = a.cross(b)
        area2_total += cross_val
        cx += (a.x + b.x) * cross_val
        cy += (a.y + b.y) * cross_val
    if sgn(area2_total) == 0:
        return Point(0, 0)
    return Point(cx / (3 * area2_total), cy / (3 * area2_total))
```

---

## 21.4 凸包（Convex Hull）

### 21.4.1 Andrew 单调链算法（$O(n \log n)$）

Graham Scan 的优化版，无需求极角，按坐标排序后分别求上下凸壳。

```python
def convex_hull(points: list[Point]) -> list[Point]:
    """Andrew 算法求凸包，返回逆时针排列的凸包顶点，不含共线中间点"""
    pts = sorted(points, key=lambda p: (p.x, p.y))
    pts = [p for i, p in enumerate(pts)
           if i == 0 or sgn((p - pts[i - 1]).length_sq()) != 0]  # 去重

    if len(pts) <= 2:
        return pts

    n = len(pts)
    stk = [0] * (n * 2)
    top = 0

    # 下凸壳
    for i in range(n):
        while top >= 2 and sgn((pts[stk[top - 1]] - pts[stk[top - 2]])
                                 .cross(pts[i] - pts[stk[top - 2]])) <= 0:
            top -= 1
        stk[top] = i
        top += 1

    # 上凸壳
    up_start = top
    for i in range(n - 2, -1, -1):
        while top > up_start and sgn((pts[stk[top - 1]] - pts[stk[top - 2]])
                                      .cross(pts[i] - pts[stk[top - 2]])) <= 0:
            top -= 1
        stk[top] = i
        top += 1

    # top-1 个点（最后一点与第一个重复）
    return [pts[stk[i]] for i in range(top - 1)]

def convex_hull_incl_collinear(points: list[Point]) -> list[Point]:
    """Andrew 求凸包（包含共线点，即保留凸包边上的所有点）"""
    pts = sorted(points, key=lambda p: (p.x, p.y))
    pts = [p for i, p in enumerate(pts)
           if i == 0 or sgn((p - pts[i - 1]).length_sq()) != 0]
    if len(pts) <= 2:
        return pts

    n = len(pts)
    stk = [0] * (n * 2)
    top = 0

    for i in range(n):
        while top >= 2 and sgn((pts[stk[top - 1]] - pts[stk[top - 2]])
                                 .cross(pts[i] - pts[stk[top - 2]])) < 0:
            top -= 1
        stk[top] = i
        top += 1

    up_start = top
    for i in range(n - 2, -1, -1):
        while top > up_start and sgn((pts[stk[top - 1]] - pts[stk[top - 2]])
                                      .cross(pts[i] - pts[stk[top - 2]])) < 0:
            top -= 1
        stk[top] = i
        top += 1

    return [pts[stk[i]] for i in range(top - 1)]
```

[P2742 [USACO5.1] 圈奶牛 Fencing the Cows /【模板】二维凸包 - 洛谷](https://www.luogu.com.cn/problem/P2742)

### 21.4.2 凸包直径（旋转卡壳）

```python
def rotating_calipers(hull: list[Point]) -> tuple[float, int, int]:
    """旋转卡壳求凸包直径（最远点对距离平方 + 点对下标）"""
    n = len(hull)
    if n <= 1:
        return 0.0, 0, 0
    if n == 2:
        return dist_sq(hull[0], hull[1]), 0, 1

    ans = 0.0
    bi, bj = 0, 0
    j = 1
    for i in range(n):
        # 旋转 j 直到面积不再增加
        while True:
            area_cur = (hull[(i + 1) % n] - hull[i]).cross(
                       hull[(j + 1) % n] - hull[j])
            if sgn(area_cur) > 0:
                j = (j + 1) % n
            else:
                break
        d = dist_sq(hull[i], hull[j])
        if d > ans:
            ans, bi, bj = d, i, j
        d = dist_sq(hull[(i + 1) % n], hull[j])
        if d > ans:
            ans, bi, bj = d, (i + 1) % n, j
    return ans, bi, bj
```

[P1452 [USACO03FALL] Beauty Contest G /【模板】旋转卡壳 - 洛谷](https://www.luogu.com.cn/problem/P1452)

---

## 21.5 半平面交（Half-Plane Intersection）

给定若干半平面（形如"点向线左侧区域"），求交集的凸多边形。

### 21.5.1 有向直线表示

```python
class Line:
    __slots__ = ('p', 'v')
    def __init__(self, p: Point, v: Point):
        self.p = p    # 直线上一点
        self.v = v    # 方向向量（v 的左侧为半平面）

    def angle(self) -> float:
        return self.v.angle()
```

### 21.5.2 S&I 算法（Sort & Intersect，$O(n \log n)$）

```python
def halfplane_intersection(lines: list[Line]) -> list[Point]:
    """半平面交，返回交集多边形的顶点（逆时针）；若为空返回 []"""
    # 按极角排序
    lines.sort(key=lambda l: l.angle())
    # 去重（同方向保留最靠左的）
    unique = []
    for l in lines:
        if unique and sgn(l.v.cross(unique[-1].v)) == 0:
            # 同方向，保留更左的
            if sgn(unique[-1].v.cross(l.p - unique[-1].p)) < 0:
                unique[-1] = l
        else:
            unique.append(l)

    n = len(unique)
    if n < 3:
        return []

    # 两直线求交点
    def line_intersection(a: Line, b: Line) -> Point:
        u = a.p - b.p
        t = b.v.cross(u) / a.v.cross(b.v)
        return a.p + a.v * t

    # 判断点是否在直线左侧
    def on_left(l: Line, p: Point) -> bool:
        return sgn(l.v.cross(p - l.p)) >= 0

    # 双端队列维护
    q = [Line(Point(), Point()) for _ in range(n)]
    head, tail = 0, -1
    for i in range(n):
        while head < tail and not on_left(unique[i],
               line_intersection(q[tail - 1], q[tail])):
            tail -= 1
        while head < tail and not on_left(unique[i],
               line_intersection(q[head], q[head + 1])):
            head += 1
        tail += 1
        q[tail] = unique[i]

    # 收尾检查
    while head < tail and not on_left(q[head],
           line_intersection(q[tail - 1], q[tail])):
        tail -= 1
    while head < tail and not on_left(q[tail],
           line_intersection(q[head], q[head + 1])):
        head += 1

    if tail - head + 1 < 3:
        return []

    # 计算交点
    res = []
    for i in range(head, tail):
        res.append(line_intersection(q[i], q[i + 1]))
    res.append(line_intersection(q[tail], q[head]))
    return res
```

[P4196 [CQOI2006] 凸多边形 /【模板】半平面交 - 洛谷](https://www.luogu.com.cn/problem/P4196)

[P3194 [HNOI2008] 水平可见直线 - 洛谷](https://www.luogu.com.cn/problem/P3194)

---

## 21.6 最小圆覆盖

用**随机增量法**，期望 $O(n)$ 求出覆盖所有点的最小圆。

```python
import random

def min_circle_cover(points: list[Point]) -> tuple[Point, float]:
    """返回 (圆心, 半径)，覆盖所有点的最小圆"""
    pts = points[:]
    random.shuffle(pts)
    n = len(pts)

    c = Point(0, 0)
    r = 0.0

    def circle_from_2(a: Point, b: Point) -> tuple[Point, float]:
        """两点定圆（以中点为圆心）"""
        c = (a + b) * 0.5
        return c, dist(a, c)

    def circle_from_3(a: Point, b: Point, c2: Point) -> tuple[Point, float]:
        """三点定圆（外接圆）"""
        # 垂直平分线交点
        ab_mid = (a + b) * 0.5
        ab_dir = (b - a).rotate(math.pi / 2)  # 垂直向量
        bc_mid = (b + c2) * 0.5
        bc_dir = (c2 - b).rotate(math.pi / 2)

        # 解两直线交点
        l1 = Line(ab_mid, ab_dir)
        l2 = Line(bc_mid, bc_dir)

        u = l1.p - l2.p
        t = l2.v.cross(u) / l1.v.cross(l2.v)
        center = l1.p + l1.v * t
        return center, dist(a, center)

    for i in range(n):
        if dist(pts[i], c) <= r + EPS:
            continue
        # 当前点在圆外，更新为以 i 为圆心
        c = pts[i]
        r = 0.0
        for j in range(i):
            if dist(pts[j], c) <= r + EPS:
                continue
            c, r = circle_from_2(pts[i], pts[j])
            for k in range(j):
                if dist(pts[k], c) <= r + EPS:
                    continue
                c, r = circle_from_3(pts[i], pts[j], pts[k])
    return c, r
```

[P1742 最小圆覆盖 - 洛谷](https://www.luogu.com.cn/problem/P1742)

---

## 21.7 最近点对（平面分治）

$O(n \log n)$ 分治求最近点对。

```python
def closest_pair(points: list[Point]) -> float:
    """返回最近点对的距离平方（浮点距离可开方）"""
    pts_sorted = sorted(points, key=lambda p: p.x)

    def merge(l: int, r: int) -> float:
        if r - l <= 1:
            return float('inf')
        if r - l == 2:
            return dist_sq(pts_sorted[l], pts_sorted[l + 1])

        mid = (l + r) // 2
        mid_x = pts_sorted[mid].x
        d = min(merge(l, mid), merge(mid, r))

        # 收集中间的带状区域
        strip = []
        for i in range(l, r):
            if (pts_sorted[i].x - mid_x) * (pts_sorted[i].x - mid_x) < d:
                strip.append(pts_sorted[i])

        # 按 y 排序后，每个点最多检查其后 7 个点
        strip.sort(key=lambda p: p.y)
        for i in range(len(strip)):
            for j in range(i + 1, len(strip)):
                if (strip[j].y - strip[i].y) * (strip[j].y - strip[i].y) >= d:
                    break
                d = min(d, dist_sq(strip[i], strip[j]))
        return d

    ans = merge(0, len(pts_sorted))
    return ans
```

[P1257 平面上的最接近点对 - 洛谷](https://www.luogu.com.cn/problem/P1257)

[P1429 平面最近点对（加强版） - 洛谷](https://www.luogu.com.cn/problem/P1429)

---

## 21.8 圆相关

### 21.8.1 圆与直线的交点

```python
def circle_line_intersection(c: Point, r: float, a: Point, b: Point) -> list[Point]:
    """圆与直线 ab 的交点，返回 0/1/2 个点"""
    pr = point_line_dist(c, a, b)
    if pr > r + EPS:
        return []
    # 垂足
    ab_vec = b - a
    foot = a + ab_vec * ((c - a).dot(ab_vec) / ab_vec.length_sq())
    if abs(pr - r) < EPS:
        return [foot]
    # 沿直线方向偏移
    d = math.sqrt(r * r - pr * pr)
    dir_vec = ab_vec.normalize() * d
    return [foot - dir_vec, foot + dir_vec]
```

### 21.8.2 两圆交点

```python
def circle_circle_intersection(c1: Point, r1: float,
                               c2: Point, r2: float) -> list[Point]:
    """两圆交点，返回 0/1/2 个点"""
    d = dist(c1, c2)
    if d > r1 + r2 + EPS or d < abs(r1 - r2) - EPS:
        return []  # 外离或内含
    if d < EPS and abs(r1 - r2) < EPS:
        return []  # 重合（无穷多交点）

    # 向量从 c1 指向 c2
    v = c2 - c1
    # 垂足到 c1 的距离
    a = (r1 * r1 - r2 * r2 + d * d) / (2 * d)
    mid = c1 + v * (a / d)

    if abs(d - r1 - r2) < EPS or abs(d - abs(r1 - r2)) < EPS:
        return [mid]  # 外切或内切

    h = math.sqrt(max(0, r1 * r1 - a * a))
    perp = Point(-v.y, v.x) * (h / d)
    return [mid - perp, mid + perp]
```

### 21.8.3 两圆公切线（外/内）

竞赛中较罕用，核心是相似三角形计算切点。可参见 P4042 等题，点到为止。

---

## 21.9 三角形相关

```python
def triangle_area(a: Point, b: Point, c: Point) -> float:
    """三角形面积"""
    return abs((b - a).cross(c - a)) * 0.5

def circumcenter(a: Point, b: Point, c: Point) -> Point:
    """三角形外心（外接圆圆心）"""
    d = 2 * (a.x * (b.y - c.y) + b.x * (c.y - a.y) + c.x * (a.y - b.y))
    if sgn(d) == 0:
        return Point(float('inf'), float('inf'))  # 三点共线
    ux = ((a.x * a.x + a.y * a.y) * (b.y - c.y) +
          (b.x * b.x + b.y * b.y) * (c.y - a.y) +
          (c.x * c.x + c.y * c.y) * (a.y - b.y)) / d
    uy = ((a.x * a.x + a.y * a.y) * (c.x - b.x) +
          (b.x * b.x + b.y * b.y) * (a.x - c.x) +
          (c.x * c.x + c.y * c.y) * (b.x - a.x)) / d
    return Point(ux, uy)

def incenter(a: Point, b: Point, c: Point) -> Point:
    """三角形内心（内切圆圆心）"""
    la = dist(b, c)
    lb = dist(a, c)
    lc = dist(a, b)
    p = la + lb + lc
    if sgn(p) == 0:
        return a
    return Point((la * a.x + lb * b.x + lc * c.x) / p,
                 (la * a.y + lb * b.y + lc * c.y) / p)
```

[P2181 对角线 - 洛谷](https://www.luogu.com.cn/problem/P2181) （凸多边形对角线交点计数）

---

## 21.10 计算几何常用技巧

| 技巧 | 说明 |
|------|------|
| **精度控制** | 用 `sgn()` 函数统一比较，避免直接用 `<` 或 `==` |
| **整数代替浮点** | 叉积/点积尽量保留整数（面积×2）以避免精度损失 |
| **随机打乱** | 最小圆覆盖、三维凸包等随机增量法需先 `random.shuffle` |
| **去重** | 凸包/半平面交前对输入去重，避免退化 |
| **共线处理** | 叉积为 0 时根据需求保留或删除中间点 |
| **极角排序** | 先按半平面分组（上半平面优先），再用叉积比较 |
| **分治思想** | 最近点对、最远点对的扫描线/分治法 |

---

## 计算几何选型速记

| 需求 | 方法 | 复杂度 |
|------|------|--------|
| 面积 | 叉积求和 / 2 | $O(n)$ |
| 点在多边形内 | 射线法 | $O(n)$ |
| 二维凸包 | Andrew 单调链 | $O(n \log n)$ |
| 凸包直径/最远点对 | 旋转卡壳 | $O(n)$ |
| 半平面交 | S&I 算法（排序+双端队列） | $O(n \log n)$ |
| 最小圆覆盖 | 随机增量法 | 期望 $O(n)$ |
| 最近点对 | 分治法 | $O(n \log n)$ |
| 线段相交 | 跨立实验 | $O(1)$ |
| 三角形外心/内心 | 公式直接计算 | $O(1)$ |
| 两圆交点 | 余弦定理 + 向量 | $O(1)$ |
| 闵可夫斯基和 | 凸包合并 | $O(n+m)$ |

> **竞赛定位**：计算几何在 CSP/NOIP 中出现频率较低，但在省选和 ICPC 中常见。入门优先掌握**叉积、凸包、点在多边形内**三板斧，再学半平面交和最小圆覆盖。