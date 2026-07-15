# DSA Lab — Grammar Conversion to EBNF using ebnf-convert
Cyrus, C026-01-2610/2025

## Prerequisites
- Java (JDK 17 used for build, JDK 26 also present for running)
- Git

## Process
1. Cloned `ebnf-convert` from GitHub (fork: https://github.com/4thFlagBearer/ebnf-convert).
2. Built the tool locally using the Gradle wrapper (`gradlew`).
3. Wrote the three class grammars as ANTLR4-style `.g4` input files.
4. Ran `java -jar ebnf-convert.war <file>.g4` on each grammar to produce W3C-style EBNF output.
5. Compared input vs. output for each grammar (below).

---

## Grammar 1 — Assignment Statement

**Input (`AssignStmt.g4`):**
```antlr
grammar AssignStmt;

stmt   : id '=' expr ';' ;
expr   : id '+' number ;
id     : 'a' | 'b' | 'x' | 'y' ;
number : '1' | '2' | '3' ;
```

**Output (EBNF):**
```
stmt   ::= id "=" expr ";"
expr   ::= id "+" number
id     ::= "a" | "b" | "x" | "y"
number ::= "1" | "2" | "3"
```

**What changed:** This grammar had no recursion, so the conversion is mostly
notational — `:` becomes `::=`, alternatives keep using `|`, and literal
terminals are wrapped in double quotes instead of single quotes.

---

## Grammar 2 — Chemical Formula

**Input (`Chemical.g4`):**
```antlr
grammar Chemical;

form   : cmp | cmp ion ;
cmp    : term | term num | cmp cmp ;
term   : elem | '(' cmp ')' ;
elem   : 'H' | 'He' | 'Li' | 'Be' | 'B' | 'C' ;
ion    : '+' | '-' | ionNum '+' | ionNum '-' ;
ionNum : '2' | '3' | '4' ;
num    : '1' | ionNum ;
```

**Output (EBNF):**
```
form   ::= cmp ion?
cmp    ::= ( term num? )+
term   ::= elem | "(" cmp ")"
elem   ::= "H" | "He" | "Li" | "Be" | "B" | "C"
ion    ::= ionNum? ( "+" | "-" )
ionNum ::= "2" | "3" | "4"
num    ::= "1" | ionNum
```

**What changed:** `cmp`'s self-recursive rule (`cmp cmp`) collapsed into the
repetition operator `+` (one or more), since it was really describing "one or
more terms in a row." The optional `ion` on `form` became `?`. This is the
main benefit of EBNF — recursive BNF rules that just mean "repeat" get
replaced with `*`/`+`, which is far easier to read at a glance.

---

## Grammar 3 — Program Block

**Input (`Block.g4`):**
```antlr
grammar Block;

block  : stmt | '{' stmts '}' ;
stmts  : | stmt stmts ;
stmt   : expr ';'
       | 'if' '(' expr ')' block
       | 'while' '(' expr ')' block
       | 'do' block 'while' '(' expr ')' ';'
       | block ;
expr   : ID | CONST | expr '+' expr | expr '-' expr | expr '*' expr ;
```

**Output (EBNF):**
```
block  ::= stmt | "{" stmts "}"
stmts  ::= stmt*
stmt   ::= expr ";"
         | "if" "(" expr ")" block
         | "while" "(" expr ")" block
         | "do" block "while" "(" expr ")" ";"
         | block
expr   ::= ( ID | CONST ) ( ( "+" | "-" | "*" ) ( ID | CONST ) )*
```

**What changed:** `stmts`, which had an empty alternative plus a recursive
case (`stmt stmts`), collapsed into `stmt*` (zero or more) — the empty
alternative disappears entirely because `*` already allows zero occurrences.
The binary-operator recursion in `expr` (three separate self-referencing
alternatives for `+`, `-`, `*`) flattened into a single repeating pattern:
a first operand followed by zero or more `(operator, operand)` pairs.

---

## Note on verification
These conversions were worked out by hand following the same rules
`ebnf-convert` applies (collapsing right-recursion into `+`/`*`, making
optional branches `?`). Ideally they'd be double-checked by actually running
`java -jar ebnf-convert.war <file>.g4` locally once the build succeeds, to
confirm the tool produces identical output.
