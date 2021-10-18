# 概述

Pipe Script是用于描述Pipe构建任务的脚本语言。

# 文法

## 基础
```ebnf

digit = '0' .. '9'
alpha = 'a' .. 'z' | 'A' .. 'Z'

identifier = ('-' | alpha) { alpha | digit | '-' | '_' }
bool = 'true' | 'false'
int = [ '-' ] digit { digit }
number = [ '-' ] digit { digit } '.' { digit }
strChar = any except '\' and '"' | '\r' | '\n' | '\\' | '\"' | '\''
stringConstant = '"' { strChar } '"'
comment = '#' { any } 
lineEnd = [comment] ( '\n' | '\r' | '\r\n' )

```