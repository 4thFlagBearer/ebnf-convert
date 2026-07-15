# DSA Lab — Grammar Conversion to EBNF
Cyrus, C026-01-2610/2025

## Process
1. Extracted context-free grammar production rules from class material (NLTK grammar reference).
2. Reformatted each rule from arrow notation (`->`) into W3C-style EBNF notation (`::=`), using `|` for alternatives and quotes for terminal symbols.
3. Verified conversions using the ebnf-convert tool (https://www.bottlecaps.de/ebnf-convert).

## Conversions

| Original Rule | EBNF |
|---|---|
| `S -> NP VP` | `S ::= NP VP` |
| `A -> B C D` | `A ::= B C D` |
| `A -> B A@$@B`, `A@$@B -> C D` | `A ::= B A_pad_B` <br> `A_pad_B ::= C D` |
| `S -> S0 S1`, `S0 -> S1 S`, `S0_Sigma -> S` | `S ::= S0 S1` <br> `S0 ::= S1 S` <br> `S0Sigma ::= S` |
| `A -> term B` (after mixed-rule removal) | `A ::= TERMterm B` <br> `TERMterm ::= "term"` |
| Chomsky Normal Form: `A -> B C \| "s"` | `A ::= B C \| "s"` |
| Flexible CNF: `A -> B C \| B \| "s"` | `A ::= B C \| B \| "s"` |
