# 数据类型

PipeScript具有以下数据类型：

类型   | 描述     | 实例
------ | ------- | ---
Int    | 整数     | `1`
Str    | 字符串   | `"abc-def"`
Symbol | 符号     | `abc-def`
AbsPath| 绝对路径 | `(to-abs-path "./build.pipe")` 或 `(as-abs-path "C:/Repos/VainRiser/build.pipe")`
Bool   | 布尔值   | `true`或`false`
List   | 列表     | `[ 1 2 3 "4" 5.0 ]`
Unit   | 单元值   | 

# 段落

关于段落请参见前文`Home - 概念 - 段落`。

所有的操作都必须卸载除了`include`段落外的段落之中。

# 变量

一个变量必须写作类似`%a%`的形式。    
可以使用`set`函数设置变量，如下：

```pipe
set %a% 1
set %b% "abc"
```

当变量在被调用的段落中被修改时，它不会影响调用者中的值。

```pipe
- operation callee
# 此时%x%为0
set %x% 1
# 此时%x%为1

- operation caller
set %x% 0
callee
# 此时%x%依然为0
```

# 函数

你不能在PipeScript中定义函数，但你可以调用PipeScript中内置的函数：

```pipe
set %outdir% (to-abs-path "./build")
```

这里调用了`to-abs-path`函数将`"./build"`（根据当前脚本所在目录）转换为了绝对路径。

# 字符串格式化

你可以直接在字符串中调用变量，如：
```pipe
set %x% "abc"
echo "x = %x%"    # 结果为“x = abc”
```

如果被格式化的变量是个绝对路径，那么格式化结果的类型也将变成绝对路径：

```pipe
set %x% (as-abs-path "C:/build")
echo "%x%/abc/def"    # 结果为AbsPath类型
```

# 分支

示例：
```pipe
if true {
    
} else {
   
}
```

# 列表

示例：
```pipe
[ 1 2 3 ]
```

```pipe
[
    "str"
    "str2"
    "str3"
]
```

注意，如果被调用方是个系统外部命令或可执行文件，那么列表会自动展开为一个命令列表：

```pipe
"./sdftool" [--out %x%]
# 以上代码与以下代码等价
"./sdftool" --out %x%
```

# 循环

示例：
```pipe
for %i% in (range 1 15) { 
   # 这是区间[1,15]的循环
}
```

```pipe
set %x% [
   "a"
   "b"
   "c"
]

for %i% in %x% {
   # 对列表%x%做循环
}
```

# Task
一个Task需要指定输入文件和输出文件，可以通过`input`命令与`output`命令来指定此task的输入文件和输出文件：

```pipe
- task copy-file %src% %dst%
input %src%
output %dst%
```

也可以通过`discard`来丢弃这个任务，或者调用其他task段落以产生更多任务。

# 绝对路径类型
建议使用绝对路径来表示输出目录，可以通过`as-abs-path`函数直接产生一个绝对路径，或者使用`to-abs-path`从相对路径转换出一个绝对路径。




