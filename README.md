# python-camp
Python 社团培训练习与配套检查。

## 第一周 · 第一天

仓库目前收录了[第一天的记录和输出样例](2403/)。原始样例保留了当时的文件名、大小写和标点。下面是根据样例补写的复现练习，原仓库没有提交这一题的 Python 源码。

在仓库根目录打开 Python 3 交互环境。输入以 `>>>` 开头的代码，观察英文逗号后没有空格，句末是英文句点。

```pycon
>>> greeting = "Hello,bro."
>>> print(greeting)
Hello,bro.

```

用原文件检查每个字符。交互环境的 `print` 会另起一行，原文件没有末尾换行，直接比较字符串能避开这个显示差异。

```pycon
>>> from pathlib import Path
>>> expected = next(Path("2403").glob("*/Week1/w1_exercise_helloword.txt")).read_text(encoding="utf-8")
>>> greeting == expected
True
>>> "Hello, bro." == expected
False

```

也可在仓库根目录用 `python3 -B -m doctest -v README.md` 一次核对以上六个示例。检查只读取原样例，不安装依赖。
