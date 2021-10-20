# 概述

Pipe Script是用于描述Pipe构建任务的脚本语言。

# 文法

## 基础
```ebnf

digit = '0' | '1'  ... | '9'
alpha = 'a' | 'b' ..  | 'z' | 'A' | 'B' .. | 'Z'

identifier = ('-' | alpha) { alpha | digit | '-' | '_' }
variable = '$' identifier
bool = 'true' | 'false'
int = [ '-' ] digit { digit }
number = [ '-' ] digit { digit } '.' { digit }
strChar = any except '\' and '"' | '\r' | '\n' | '\\' | '\"' | '\''
stringConstant = '"' { strChar } '"'
comment = '#' { any } 
whitespace = ' ' | '\t'
ws0 = { whitespace }
ws1 = whitespace { whitespace }
lineEnd = ws0 [comment] ( '\n' | '\r' | '\r\n' )
whitespaceOrLineEnd = whitespace | lineEnd
wsle0 = { whitespaceOrLineEnd }
wsle1 = whitespaceOrLineEnd wsle0

```

## 表达式

```ebnf
atomic = number | bool | stringConstant | int | variable | identifier
expand = '~' wexpr | '~~' wexpr
listExpr = '[' wsle0 exprList wsle0 ']'
applyExpr = exprList
wexpr = '(' wsle0 expr wsle0 ')' | atomic | expandExpr | listExpr
exprList = wexpr { wsle1 wexpr }
expr = applyExpr | atomic | expand | wexpr | listExpr
```

## 语句

```ebnf
exprStat = expr
statBlock = '{' wsle0 stats wsle0 '}'
ifStat = 
    'if' wsle1 expr wsle0 statBlock 
    { wsle0 'else' wsle1 'if' wsle1 expr wsle0 statBlock } 
    [ wsle0 'else' wsle0 statBlock ]
stat = ifStat | exprStat
stats = wsle0 [stat { wsle1 stats }]
```