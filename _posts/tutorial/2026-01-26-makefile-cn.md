---
title: "如何逐步扩写 Makefile"
date: 2026-01-26
tags: [教程]
---

## 引言

[GitHub 仓库](https://github.com/Bozar/write-a-makefile-step-by-step)

本教程是以下书本和教程的补充读物：

- An Introduction to GCC
- Managing Projects with GNU Make
- C Programming: A Modern Approach
- `https://makefiletutorial.com/`
- `https://cs.colby.edu/maxwell/courses/tutorials/maketutor/`

从一个微型 C 项目开始，逐渐扩展该项目及其 makefile，最终形成一份 40 行左右、简单实用的 makefile。建议下载 [本仓库代码](https://github.com/Bozar/write-a-makefile-step-by-step)，在终端里动手输入命令，而不是仅限于阅读教程。所有代码都在 Debian 服务器上和 Windows 的 MSYS2 里做了测试。

## 第 0 步：不使用 makefile 编译代码。

`step_0/src/main.c` 是一份简单的 C 代码。进入目录 `step_0/` 之后，输入命令 `:make cat` 查看文件内容。使用 GCC 命令编译代码：`:gcc src/main.c -o build/prog`，然后运行程序：`:./build/prog`。

An Introduction to GCC 和 C Programming: A Modern Approach 提供了一些实用的 GCC 选项，让我们扩展上述编译命令：

``````````
:gcc -ansi -pedantic -std=c99 -Wall -Wextra -Wconversion -Wshadow \
	-Wcast-qual -fanalyzer -O1 src/main.c -o build/prog
``````````

我们甚至能用一个命令完成编译和运行任务：

``````````
:if $(gcc -ansi -pedantic -std=c99 -Wall -Wextra -Wconversion -Wshadow \
	-Wcast-qual -fanalyzer -O1 src/main.c -o build/prog); \
	then ./build/prog; fi
``````````

上述三个例子表明，非常简单的 C 代码无需 makefile 即可直接编译和运行。然而，makefile 包含了一系列满足条件后按顺序执行的 shell 命令，能够帮助我们处理多个源文件和 GCC 命令。

## 第 1 步：编译和运行一个微型 C 程序。

这一步的源文件和 GCC 命令与上一步相同，但是命令写在 makefile 里（`:make cat`），使用 `:make build`、`:make run` 和 `:make init` 即可编译代码、运行程序和创建初始空目录。如果取消注释了 `init` 的最后一行（`:cat -n sub.mk`），`:make init` 将生成一个新的 Git 仓库。

我建议逐步扩展 makefile。

- 首先，直接执行 shell 命令。
- 其次，将命令添加进 makefile，并且无条件执行。
- 最后，添加规则。用变量替换部分命令。

规则与变量留待下文详述。

## 第 2 步：编译两份源文件。添加变量。

为了编译两份源文件和两份头文件（`:make cf`），我们需要修改 GCC 命令：

``````````
:gcc ... -I./include ./src/main.c ./src/greet.c ...
``````````

输入 `:make 2a` 查看完整输出文本。

添加变量是为了让阅读以及修改 makefile 更容易。请注意 `step_2/makefile` 的第一行：`FILE_SRC := main.c greet.c`。从现在开始，仅需修改这一行即可新增源文件了。`:make 2a` 和 `:make` 的输出文本几乎完全相同，区别仅在于 `:make` 的 `-I./include` 之前有一个空格——因为第二个命令里包含一个未定义的变量 `$(CFLAGS)`，它允许我们通过命令行添加新的 GCC 选项（`:make CFLAGS={MY_OPTION}`）。

只要你将头文件放入 `./include` 目录，源文件放入 `./src` 目录，这份 makefile 始终适用。每次执行 `:make` 时，所有文件都将被无条件地重新编译。小型 C 项目编译时间很短，所以这个缺点无足轻重。换句话说，后续两个步骤可以留到有需要时再看。

## 第 3 步：添加规则。

假设我们的 C 项目包含一万份源文件。编辑了其中一份后，能否仅重新编译该文件，随后生成新程序？先把源文件编译成对象文件，再把它们链接为程序即可（`:make c3a`）。

接下来给 makefile 添加规则（`:make c3b`）。请注意 `:make 3a` 和 `:make 3b` 不同。`3a` 始终编译所有源文件，`3b` 仅编译更新过的源文件。如果连续两次执行 `:make 3b`，第二次不会触发编译命令。我们可以修改文件的时间戳，让 `make` 误以为文件更新了（`:touch ./src/main.c`）。第三次执行 `:make 3b`。`main.c` 首先被重新编译为 `main.o`，接着新的 `main.o` 和旧的 `greet.o` 被链接成 `prog`。任务完成。

虽然 `:make`（`:make cat`）和 `:make 3b`（`:make c3b`）的执行结果相同，但是借助变量，只需两条规则（详见下文）即可处理任意数量的源文件。

``````````
makefile:
	23  $(PATH_EXEC): $(PATH_OBJ)
	24          $(CC) $(FLAG_INCLUDE) $^ -o $@

3b.mk:
	1  ./build/prog: ./build/main.o ./build/greet.o
	2          gcc -I./include ./build/main.o ./build/greet.o -o ./build/prog
``````````

`makefile` 里的第一条规则采用了 `{LEFT}: {RIGHT}` 的形式，很容易将其翻译回 `3b.mk` 的第一条规则。`makefile` 的第 24 行是一条 shell 命令。（赫奇帕奇们喜欢称其为“配方”，挺有趣的。）这条命令包含两个特殊变量。`$^` 是指 `{RIGHT}` 里的所有文件名。`$@` 是指 `{LEFT}` 里的文件名。

``````````
makefile:
	27  $(PATH_OBJ): $(DIR_BUILD)/%.o: $(DIR_SRC)/%.c
	28          $(CC) $(FLAG_WARN_1) \
	29                  $(FLAG_WARN_2) $(FLAG_MISC) \
	30                  $(CFLAGS) $(FLAG_INCLUDE) -c $< -o $@

3b.mk:
	5  ./build/main.o: ./src/main.c
	6          gcc -I./include -c ./src/main.c -o ./build/main.o
	7
	8
	9  ./build/greet.o: ./src/greet.c
	10          gcc -I./include -c ./src/greet.c -o ./build/greet.o
``````````

`makefile` 的第二条规则采用了 `{HEADER}: {LEFT}: {RIGHT}` 的形式，它有两种解读模式：更新模式和替换模式。

``````````
更新模式：
	{SEARCH_RANGE}: {TARGET_FILE}: {SOURCE_FILE}

替换模式：
	{SEARCH_RANGE}: {SEARCH_PATTERN}: {REPLACE_TEXT}
``````````

在更新模式里，当 `{SOURCE_FILE}` 的时间戳更新后，规则下方的命令将被执行，以此更新 `{SEARCH_RANGE}` 范围内的 `{TARGET_FILE}`。在替换模式里，`{SEARCH_RANGE}` 范围内符合 `{SEARCH_PATTERN}` 的文件名将被替换成 `{REPLACE_TEXT}`。`%` 是一个匹配任意文件名的通配符。借助替换模式，我们得以将 `3b.mk` 中的两条规则融合为一条。请注意这两个模式不是教科书定义，而是混血王子的课本笔记，能够帮助你理解 makefile 规则。

`makefile` 第 30 行的特殊变量 `$<` 是指 `{RIGHT}` 的第一个文件名，具体可能是 `./src/main.c`、`./scr/greet.c` 或者任意源文件。

你是否确定 makefile 能够处理任何文件改动？尝试仅修改 `include/address_book.h`（`:make cf`）里的宏定义：`#define DR_NAME "Cooper"`。修改定义值或者删除这个宏定义后，`make` 能否生成新程序？结果表明，无论运行几次 `:make`，博士名字始终没有变化——跟谢尔顿一样固执。我们将在最终步骤里解决这个问题。

## 第 4 步：添加头文件的依赖关系。

波利亚老师说过，解决问题的第一步是问问自己，未知量是什么？当一份源文件所包含的头文件更新后，如何重新编译这份源文件？显然，我们可以让对象文件依赖头文件（`:make c4a`）。修改 `include/address_book.h`，随后执行 `:make 4a`。`src/greet.c` 被重新编译，但是 `src/main.c` 保持不变。规则与配方全部正确。

接下来，通过添加变量把 `4a.mk` 里的第二、三条规则融合起来。这条规则对吗？

``````````
$(PATH_OBJ): $(DIR_BUILD)/%.o: $(DIR_SRC)/%.c $(DIR_INCLUDE)/%.h
``````````

不对。因为存在 `./build/main.o`，但是没有 `./include/main.h`；没有 `./build/address_book.o`，但是存在 `./include/address_book.h`。可否把所有头文件存入一个变量（`:make c4b`）？

``````````
$(PATH_OBJ): $(DIR_BUILD)/%.o: $(DIR_SRC)/%.c $(PATH_HEADER)
``````````

修改 `./include/address_book.h`，试运行 `:make 4a` 和 `:make 4b`，然后比较详细的输出结果。

``````````
:make 4a --just-print --trace
:make 4b --just-print --trace
``````````

仔细观察后发现 `4b` 的输出里有一行可疑内容。

``````````
4b.mk:25: update target 'build/main.o' due to: include/address_book.h
``````````

`./build/main.o` 的规则应该是：

``````````
./build/main.o: ./src/main.c ./include/greet.h
``````````

然而在 `4b` 里变成了：

``````````
./build/main.o: ./src/main.c ./include/greet.h ./include/address_book.h
``````````

这是否表明我们必须把 `4a.mk` 里全部的依赖规则手动插入 makefile？是的，必须插入规则；但是不用手动，而是通过 GCC 命令。

``````````
:gcc -I./include -MM ./src/greet.c -o ./build/greet.d
:cat -n ./build/greet.d
``````````

援引 [GCC 文档](https://gcc.gnu.org/onlinedocs/gcc/Preprocessor-Options.html)：

> (-MM is) Like -M but do not mention header files that are found in system header directories, nor header files that are included, directly or indirectly, from such a header.

`./include/greet.h` 在 `4a.mk` 里和 `./build/greet.d` 里的规则略有不同。

``````````
4a.mk:
	9  ./build/greet.o: ./src/greet.c ./include/greet.h ./include/address_book.h

./build/greet.d:
	1  greet.o: ./src/greet.c ./include/greet.h ./include/address_book.h
``````````

另一个 GCC 选项（`-MT`）可以指定文件路径。

``````````
:gcc -I./include -MM -MT ./build/greet.o ./src/greet.c -o ./build/greet.d
``````````

最终版本如下（`:make cat`）。

``````````
makefile:
	35  $(PATH_DEP): $(DIR_BUILD)/%.d: $(DIR_SRC)/%.c
	36          $(CC) $(FLAG_INCLUDE) -MM -MT $(patsubst %.d,%.o,$@) $< -o $@
	37
	38  -include $(PATH_DEP)
``````````

当源文件更新后，更新对应的依赖文件。`Make` 的内置函数 `patsubst()` 把依赖文件的后缀名 `.d` 替换成 `.o`，其输出值正是所需的文件路径。使用 `-include $(PATH_DEP)` 插入所有依赖文件。

这份 makefile 包含三条核心规则。将对象文件链接为程序。将源文件编译为对象文件。创建并插入头文件的依赖规则。你可以按需求添加更多新规则，不过本教程到此结束。
