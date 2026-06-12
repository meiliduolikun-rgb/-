# 外部排序代码解释与答辩准备

这份文档用于明天和老师讨论代码。核心目标不是背代码，而是证明自己理解：

```text
大文件不能一次读入内存
-> 分块读取
-> 每块并行排序
-> 写入临时有序文件
-> 用 heap 多路归并
-> 生成同目录下的 .sorted 文件
```

---

## 1. 任务要求理解

题目要求：

```text
给定一个无头二进制文件，里面连续存放 32 位整数。
文件可能大于内存。
程序输入：文件名 + 允许同时加载进内存的数字数量。
输出：同目录下的新排序文件。
排序应使用所有可用 CPU 核心。
复杂度不超过 n * log(n)。
```

我的程序使用的是外部排序：

1. 不能把整个文件读进内存。
2. 所以先把文件切成小块。
3. 每个小块可以放进内存，于是块内排序。
4. 每个排好序的小块写成临时文件。
5. 最后把所有有序临时文件归并成一个完整有序文件。

俄语总结：

```text
Моя программа реализует внешнюю сортировку. Сначала файл разбивается на блоки,
каждый блок сортируется параллельно через multiprocessing.Pool, потом
отсортированные временные файлы сливаются через heapq.
```

---

## 2. 为什么使用 `<I`

代码中：

```python
INT_SIZE = 4
INT_FORMAT = "<I"
```

`INT_SIZE = 4` 是因为：

```text
32 bits = 4 bytes
```

`"<I"` 分为两部分：

```text
<  表示 little-endian，小端序
I  表示 unsigned 32-bit integer，无符号 32 位整数
```

我使用大写 `I` 的原因：

老师给的数据都是非负整数，并且存在大于 signed int32 最大值的数。

signed int32 最大值是：

```text
2147483647
```

我的测试数据最后有：

```text
4294935288
```

如果用 `<i`，这些大数会被解释成负数，排序结果会错。

可对老师说：

```text
Я использовал формат <I, потому что в данных преподавателя числа неотрицательные,
и среди них есть значения больше максимума signed int32. Если использовать <i,
такие числа будут интерпретированы как отрицательные, и порядок сортировки будет неверным.
```

如果老师说题目没有明确 unsigned：

```text
Если бы по условию явно требовались signed 32-bit integers, я бы заменил формат
на <i>. Но для выданных данных корректен именно <I>.
```

---

## 3. 函数逐段解释

### 3.1 `get_result_name`

```python
def get_result_name(file_name):
    directory = os.path.dirname(os.path.abspath(file_name))
    name = os.path.basename(file_name)
    return os.path.join(directory, name + ".sorted")
```

作用：生成结果文件路径。

如果输入：

```text
D:\data\numbers.bin
```

返回：

```text
D:\data\numbers.bin.sorted
```

逐行解释：

```python
directory = os.path.dirname(os.path.abspath(file_name))
```

先用 `abspath` 得到绝对路径，再用 `dirname` 取出目录。

```python
name = os.path.basename(file_name)
```

取出文件名，不包含目录。

```python
return os.path.join(directory, name + ".sorted")
```

把目录和 `原文件名.sorted` 拼接起来。

可能问题：

```text
为什么不用 file_name + ".sorted"？
```

回答：

```text
为了保证结果文件一定在原文件同一目录下。os.path.join 可以跨平台安全拼接路径。
```

---

### 3.2 `check_file`

```python
def check_file(file_name, max_numbers):
    if max_numbers < 2:
        raise ValueError("max_numbers must be at least 2")

    if not os.path.isfile(file_name):
        raise FileNotFoundError(file_name)

    file_size = os.path.getsize(file_name)
    if file_size % INT_SIZE != 0:
        raise ValueError("file size must be a multiple of 4 bytes")
```

作用：排序前检查输入是否合法。

检查三件事：

1. `max_numbers >= 2`
2. 文件存在
3. 文件大小是 4 字节的倍数

为什么 `max_numbers` 至少是 2：

归并阶段至少要能一次合并两个文件。如果 `max_numbers = 1`，那么：

```python
merge_limit = 1
```

一次只能合并一个文件，文件数量不会减少，可能死循环。

可能问题：

```text
题目没有说 max_numbers 不能是 1，为什么你限制至少为 2？
```

回答：

```text
Для многоэтапного слияния нужно иметь возможность объединять хотя бы два файла.
Если max_numbers = 1, merge_limit тоже будет 1, и количество файлов не будет уменьшаться.
Поэтому для моей реализации требуется max_numbers >= 2.
```

为什么检查文件大小：

一个 32 位整数占 4 字节。如果文件大小不是 4 的倍数，最后会有不完整数字，无法正确解析。

---

### 3.3 `read_numbers`

```python
def read_numbers(f, number_count):
    data = f.read(number_count * INT_SIZE)
    numbers = []

    for i in range(0, len(data), INT_SIZE):
        number = struct.unpack(INT_FORMAT, data[i:i + INT_SIZE])[0]
        numbers.append(number)

    return numbers
```

作用：从二进制文件中读取指定数量的整数。

```python
data = f.read(number_count * INT_SIZE)
```

读取 `number_count * 4` 个字节。

```python
for i in range(0, len(data), INT_SIZE):
```

每 4 字节处理一次。

```python
struct.unpack(INT_FORMAT, data[i:i + INT_SIZE])[0]
```

把 4 字节按 `<I` 解释成一个整数。

为什么 `[0]`：

`struct.unpack` 返回元组，例如：

```python
(5,)
```

所以用 `[0]` 取出数字。

可能问题：

```text
这里是不是同时有 bytes 和 list，占用双倍内存？
```

回答：

```text
是的，Python 实现中会有额外开销。当前程序按照题目给出的“数字数量”控制，
不是精确控制真实 RAM 字节。如果要严格按字节控制，可以用 numpy.ndarray 或 array。
```

---

### 3.4 `write_numbers`

```python
def write_numbers(f, numbers):
    for number in numbers:
        data = struct.pack(INT_FORMAT, number)
        f.write(data)
```

作用：把 Python 整数列表写回二进制文件。

```python
struct.pack(INT_FORMAT, number)
```

把整数转换成 4 字节。

```python
f.write(data)
```

写入文件。

注意：不写空格、逗号、换行，因为题目要求数字连续存放。

可能问题：

```text
为什么不用文本写入？
```

回答：

```text
题目要求二进制文件，数字按 32 位整数连续存放，所以必须写 bytes，不是字符串。
```

---

### 3.5 `sort_part`

```python
def sort_part(task):
    # Sort one chunk
    part_number, file_name, start_number, number_count, temp_dir = task

    with open(file_name, "rb") as f:
        f.seek(start_number * INT_SIZE)
        numbers = read_numbers(f, number_count)

    numbers.sort()

    part_file = os.path.join(temp_dir, "part_" + str(part_number) + ".bin")
    with open(part_file, "wb") as f:
        write_numbers(f, numbers)

    return part_file
```

作用：排序一个文件块。

任务参数 `task` 包含：

```text
part_number   块编号
file_name     原文件名
start_number  从第几个数字开始
number_count  读取多少个数字
temp_dir      临时目录
```

核心逻辑：

```text
打开原文件
-> seek 到指定位置
-> 读取一块数字
-> 在内存中排序
-> 写入临时文件
-> 返回临时文件路径
```

为什么 `seek(start_number * INT_SIZE)`：

`start_number` 是数字编号，但 `seek` 需要字节位置。

```text
字节位置 = 数字位置 * 4
```

为什么返回临时文件路径，而不是返回排序后的列表：

如果返回列表，主进程会收集所有块的数据，可能再次超过内存。返回文件路径更省内存。

可能问题：

```text
多个进程同时读同一个文件会不会冲突？
```

回答：

```text
不会。每个进程自己 open 文件，有独立文件指针，只读不同位置，不修改原文件。
```

---

### 3.6 `split_file`

```python
def split_file(file_name, max_numbers, temp_dir):
    part_files = []
    part_number = 0
    start_number = 0
    file_size = os.path.getsize(file_name)
    total_numbers = file_size // INT_SIZE

    process_count = min(cpu_count(), max_numbers)
    part_size = max(1, max_numbers // process_count)

    with Pool(process_count) as pool:
        while start_number < total_numbers:
            tasks = []

            for _ in range(process_count):
                if start_number >= total_numbers:
                    break

                number_count = min(part_size, total_numbers - start_number)
                tasks.append((part_number, file_name, start_number, number_count, temp_dir))
                part_number += 1
                start_number += number_count

            part_files.extend(pool.map(sort_part, tasks))

    return part_files
```

作用：把原文件分块，并用多进程排序每个块。

```python
total_numbers = file_size // INT_SIZE
```

计算文件里有多少个整数。

```python
process_count = min(cpu_count(), max_numbers)
```

决定进程数。

`process_count` 是工作进程数量。通常等于 CPU 核心数，但不能超过 `max_numbers`，因为每个进程至少要处理一个数字。

```python
part_size = max(1, max_numbers // process_count)
```

每个进程一次处理多少个数字。

内存控制逻辑：

```text
process_count * part_size <= max_numbers
```

所以一批并行任务中，按数字数量计算，不超过限制。

```python
pool.map(sort_part, tasks)
```

把一批任务分发给进程池并行执行。

可能问题：

```text
为什么不用 Manager？
```

回答：

```text
Manager 用于多个进程共享可变对象。我的程序没有共享可变对象。
每个进程处理自己的文件片段，写自己的临时文件，只返回文件名，所以不需要 Manager。
```

可能问题：

```text
排序真的使用所有 CPU 核心吗？
```

回答：

```text
如果 max_numbers 足够大，process_count = cpu_count()，排序块会使用所有核心。
如果 max_numbers 小于核心数，为了不超过内存限制，会减少进程数。
```

---

### 3.7 `read_one_number`

```python
def read_one_number(f):
    data = f.read(INT_SIZE)
    if not data:
        return None
    return struct.unpack(INT_FORMAT, data)[0]
```

作用：从当前文件位置读取一个整数。

如果文件结束，返回 `None`。

为什么不用 `0` 表示结束：

因为 `0` 是合法数字，不能用它表示文件结束。

这个函数用于归并阶段，每次只从一个临时文件读一个当前数字。

可改进：

```python
def read_one_number(f):
    data = f.read(INT_SIZE)
    if not data:
        return None
    if len(data) != INT_SIZE:
        raise ValueError("broken binary file")
    return struct.unpack(INT_FORMAT, data)[0]
```

---

### 3.8 `merge_group`

```python
def merge_group(part_files, result_file):
    files = [open(name, "rb") for name in part_files]
    heap = []

    try:
        for file_index, f in enumerate(files):
            number = read_one_number(f)
            if number is not None:
                heapq.heappush(heap, (number, file_index))

        with open(result_file, "wb") as out:
            while heap:
                number, file_index = heapq.heappop(heap)
                out.write(struct.pack(INT_FORMAT, number))

                next_number = read_one_number(files[file_index])
                if next_number is not None:
                    heapq.heappush(heap, (next_number, file_index))
    finally:
        for f in files:
            f.close()
```

作用：把一组已经有序的临时文件合并成一个有序文件。

为什么要归并：

第一次排序只保证每个块内部有序，不保证不同块之间全局有序。

例子：

```text
part_0: [1, 3, 7, 9]
part_1: [2, 4, 6, 8]
```

不能直接连接，否则得到：

```text
[1, 3, 7, 9, 2, 4, 6, 8]
```

必须每次从各文件当前数字中取最小值。

为什么 heap 里存：

```python
(number, file_index)
```

因为取出最小值后，需要知道它来自哪个文件，然后只从那个文件读取下一个数字。

为什么每个文件只读一个数字：

每个临时文件内部已经有序，所以当前候选最小值只可能是每个文件当前第一个未输出数字。

可能问题：

```text
如果两个数字相等怎么办？
```

回答：

```text
heap 会先比较 number，如果 number 相同再比较 file_index。相同数字谁先输出都不影响排序正确性。
```

---

### 3.9 `merge_files`

```python
def merge_files(part_files, result_file, temp_dir, max_numbers):
    current_files = part_files
    # Limit files per merge round to prevent handle exhaustion
    merge_limit = min(MERGE_LIMIT, max_numbers)
    round_number = 0

    while len(current_files) > merge_limit:
        next_files = []

        for i in range(0, len(current_files), merge_limit):
            group = current_files[i:i + merge_limit]
            group_number = len(next_files)
            temp_file = os.path.join(
                temp_dir,
                "merge_" + str(round_number) + "_" + str(group_number) + ".bin"
            )

            merge_group(group, temp_file)
            next_files.append(temp_file)

        current_files = next_files
        round_number += 1

    merge_group(current_files, result_file)
```

作用：控制多轮归并。

为什么不能一次合并所有临时文件：

临时文件可能非常多。如果一次全部打开，可能超过操作系统文件句柄限制。

所以使用：

```python
MERGE_LIMIT = 64
merge_limit = min(MERGE_LIMIT, max_numbers)
```

一次最多合并 64 个文件，同时也不超过 `max_numbers`。

为什么考虑 `max_numbers`：

归并时每个文件会在 heap 中保留一个当前数字。如果一次合并的文件数超过 `max_numbers`，就超过了题目允许同时加载的数字数量。

可能问题：

```text
为什么不删除上一轮中间文件？
```

回答：

```text
旧临时文件会在 TemporaryDirectory 结束时统一删除。题目说磁盘空间足够，所以功能上可以接受。
如果要优化，可以在每轮归并后删除已经用完的旧临时文件。
```

---

### 3.10 `sort_file`

```python
def sort_file(file_name, max_numbers):
    check_file(file_name, max_numbers)
    result_file = get_result_name(file_name)
    directory = os.path.dirname(os.path.abspath(file_name))

    with tempfile.TemporaryDirectory(dir=directory) as temp_dir:
        part_files = split_file(file_name, max_numbers, temp_dir)
        merge_files(part_files, result_file, temp_dir, max_numbers)

    return result_file
```

作用：主排序流程。

流程：

```text
检查输入
-> 生成输出文件名
-> 创建临时目录
-> 分块并行排序
-> 多轮归并
-> 自动删除临时目录
-> 返回结果文件路径
```

为什么临时目录放在原文件目录：

```python
tempfile.TemporaryDirectory(dir=directory)
```

这样临时文件和结果文件都在原文件所在位置，权限和磁盘空间更一致。

可能问题：

```text
如果 result_file 已经存在会怎样？
```

回答：

```text
当前版本会覆盖已有 .sorted 文件。题目没有禁止覆盖。
如果要求更安全，可以在 sort_file 里添加 FileExistsError 检查。
```

可修改：

```python
if os.path.exists(result_file):
    raise FileExistsError(result_file)
```

---

### 3.11 `get_args`

```python
def get_args():
    parser = argparse.ArgumentParser()
    parser.add_argument("file_name")
    parser.add_argument("max_numbers", type=int)
    return parser.parse_args()
```

作用：读取命令行参数。

程序运行方式：

```powershell
python main.py random_numbers.bin 1000000
```

`file_name` 得到：

```text
random_numbers.bin
```

`max_numbers` 得到整数：

```text
1000000
```

`parse_args()` 来自：

```python
parser = argparse.ArgumentParser()
```

`parser` 是参数解析器对象，`parse_args()` 是它的方法。

---

### 3.12 主入口

```python
if __name__ == "__main__":
    args = get_args()
    result = sort_file(args.file_name, args.max_numbers)
    print("result file:", result)
```

作用：当文件被直接运行时，执行程序。

为什么需要：

```python
if __name__ == "__main__":
```

因为使用了 `multiprocessing`。在 Windows 上，子进程会重新导入主文件。如果没有这个保护，可能递归创建进程。

可对老师说：

```text
Это особенно важно для multiprocessing в Windows. Без этого дочерние процессы
могут повторно выполнить код создания Pool.
```

---

## 4. 复杂度分析

设总数字数是 `n`。

第一阶段：分块排序。

每块大小约为 `m`，每块排序复杂度：

```text
O(m log m)
```

所有块合计：

```text
O(n log m)
```

因为 `m <= n`，所以：

```text
O(n log m) <= O(n log n)
```

第二阶段：heap 多路归并。

每个数字会进入 heap 和离开 heap 一次。

如果 heap 大小是 `k`：

```text
O(n log k)
```

因为 `k <= n`，所以：

```text
O(n log k) <= O(n log n)
```

总复杂度不超过：

```text
O(n log n)
```

---

## 5. 内存控制分析

排序阶段：

```python
process_count = min(cpu_count(), max_numbers)
part_size = max(1, max_numbers // process_count)
```

每批最多：

```text
process_count * part_size <= max_numbers
```

按“数字数量”控制不超过题目限制。

归并阶段：

每个文件只读一个当前数字放入 heap：

```text
heap 中数字数量 <= merge_limit <= max_numbers
```

严格问题：

Python 的 `int` 对象不只 4 字节，而且 `read_numbers` 中同时有 `bytes` 和 `list[int]`。

回答：

```text
当前版本严格控制的是题目参数所说的“数字数量”，不是真实 RAM 字节。
如果要按真实字节控制，应使用固定类型数组，例如 numpy.ndarray("<u4") 或 array。
```

---

## 6. 如果老师要求严格按 RAM 字节控制，怎么改

思路：用固定类型数组代替 Python `list[int]`。

如果允许 `numpy`：

```python
import numpy as np

INT_SIZE = 4
DTYPE = np.dtype("<u4")
```

读取：

```python
def read_numbers(f, number_count):
    return np.fromfile(f, dtype=DTYPE, count=number_count)
```

写入：

```python
def write_numbers(f, numbers):
    numbers.astype(DTYPE, copy=False).tofile(f)
```

排序：

```python
numbers.sort()
```

这样每个数字实际占 4 字节。

答辩说法：

```text
Если требуется строгий контроль именно по байтам оперативной памяти, лучше заменить
Python list[int] на массив фиксированного типа, например numpy.ndarray с типом <u4.
Тогда одно число занимает ровно 4 байта.
```

---

## 7. 如果老师要求并行归并，怎么改

当前并行的是块排序阶段，归并阶段是顺序的。

要并行归并，主要改 `merge_files`。

添加辅助函数：

```python
def merge_group_task(task):
    group, temp_file = task
    merge_group(group, temp_file)
    return temp_file
```

把每一轮中的多个 group 做成任务，用 `Pool.map` 并行：

```python
tasks = []

for i in range(0, len(current_files), merge_limit):
    group = current_files[i:i + merge_limit]
    group_number = len(tasks)
    temp_file = os.path.join(
        temp_dir,
        "merge_" + str(round_number) + "_" + str(group_number) + ".bin"
    )
    tasks.append((group, temp_file))

process_count = min(
    cpu_count(),
    len(tasks),
    max(1, max_numbers // merge_limit)
)

with Pool(process_count) as pool:
    next_files = pool.map(merge_group_task, tasks)
```

注意：

不能简单开很多归并进程，因为每个 `merge_group` 都有自己的 heap。

如果同时有多个归并进程：

```text
总 heap 数字数量 = 进程数 * merge_limit
```

所以要限制：

```text
process_count * merge_limit <= max_numbers
```

答辩说法：

```text
Можно распараллелить слияние по группам, но нужно ограничить количество
параллельных merge-процессов, потому что каждый merge_group хранит heap.
```

---

## 8. 可能被老师问的问题与回答

### 问：为什么你的代码看起来很整齐，像 AI？

答：

```text
Я понимаю, почему код может выглядеть аккуратно. Я специально разбил программу
на маленькие функции, чтобы отдельно проверить каждый этап: проверка файла,
чтение чисел, сортировка блока, слияние. Основная идея взята из лекции про
multiprocessing.Pool.
```

中文：

我把代码拆成小函数是为了方便检查每个步骤，不是为了装饰。主要思想来自课件里的 `Pool`。

---

### 问：为什么使用 `Pool`？

答：

课件中 `Pool` 用于多个进程执行同一个函数处理不同数据。

我的程序中：

```python
pool.map(sort_part, tasks)
```

就是多个进程同时执行 `sort_part`，每个进程处理一个文件块。

---

### 问：为什么不用 `Manager`？

答：

```text
Manager нужен для общей изменяемой структуры данных. В моей программе процессы
не изменяют общий список или общий объект. Каждый процесс читает свой диапазон
и пишет свой временный файл.
```

---

### 问：你的归并为什么正确？

答：

每个临时文件内部已经有序。每个文件剩余部分的最小值就是当前第一个未输出数字。

全局最小值一定在这些当前数字中。

所以每次从 heap 中取最小值，写入结果，再从对应文件读下一个数字，最终得到全局有序文件。

---

### 问：为什么不是直接连接所有 part 文件？

答：

因为每个 part 只是内部有序，不保证不同 part 之间有序。

例如：

```text
part_0: [1, 3, 7, 9]
part_1: [2, 4, 6, 8]
```

直接连接会得到：

```text
[1, 3, 7, 9, 2, 4, 6, 8]
```

这不是全局排序。

---

### 问：如果文件很大，有很多 part 文件怎么办？

答：

用多轮归并：

```python
merge_limit = min(MERGE_LIMIT, max_numbers)
```

每次只合并有限数量的文件，避免打开太多文件。

---

### 问：你的程序能在 D 盘运行吗？

答：

可以。程序根据输入文件路径自动确定目录：

```python
os.path.dirname(os.path.abspath(file_name))
```

如果输入在 D 盘，结果和临时目录也会在 D 盘对应目录。

---

### 问：如果输出文件已经存在？

答：

当前程序会覆盖。题目没有禁止。如果要避免覆盖，可以加：

```python
if os.path.exists(result_file):
    raise FileExistsError(result_file)
```

---

### 问：如果输入文件为空？

答：

空文件大小是 0，是 4 的倍数。程序会生成空的 `.sorted` 文件。这是合理的。

---

## 9. 现场运行展示

在 VS Code 终端进入最终提交目录：

```powershell
cd D:\ФКИ-МАГ\python2\python_1\final_submission
```

运行排序：

```powershell
python main.py random_numbers.bin 1000000
```

成功输出：

```text
result file: D:\ФКИ-МАГ\python2\python_1\final_submission\random_numbers.bin.sorted
```

运行验证：

```powershell
python check_sorted.py random_numbers.bin.sorted
```

示例输出：

```text
count: 98304
sorted: True
first 10: [49305, 94064, 107153, 107351, 115708, 174274, 196138, 198154, 221372, 225537]
last 10: [4294380502, 4294416116, 4294425544, 4294508171, 4294593537, 4294630868, 4294784526, 4294887438, 4294913682, 4294935288]
```

可以指出：

```text
sorted: True
```

证明结果有序。

还可以指出：

```text
4294935288 > 2147483647
```

证明为什么使用 `<I`。

---

## 10. 最短答辩主线

如果紧张，只记这几句：

```text
1. Я использую внешнюю сортировку, потому что файл больше памяти.
2. Сначала файл делится на блоки, и блоки сортируются параллельно через Pool.
3. Каждый процесс читает свой диапазон файла и пишет отдельный временный файл.
4. Потом временные отсортированные файлы сливаются через heapq.
5. В памяти при слиянии хранится только одно текущее число из каждого файла.
6. Формат <I выбран, потому что данные неотрицательные и есть числа больше signed int32.
```

中文主线：

```text
我用外部排序，因为文件大于内存。
先分块，多进程排序每个块。
每个进程只处理自己的片段，写临时文件。
然后用 heap 归并所有有序临时文件。
归并时每个文件只读一个当前数字。
使用 <I 是因为老师数据是无符号范围的大正整数。
```
