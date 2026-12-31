# Haskell & Prolog exercises

Five sets of programming language exercises covering recursion, binary trees, pattern matching and finite automata. The first four use Haskell. The last uses Prolog.

## Start with a state machine

In [Part 4](Haskell%20pt%204.txt), the machine `threeA` accepts an input only when it contains exactly three occurrences of `A`. Each `A` moves the machine forward one state. A fourth `A` has no valid transition, so the machine rejects the input immediately.

```haskell
accepts threeA [A, B, A, A]     -- True
accepts threeA [A, B, A]        -- False
accepts threeA [A, B, A, A, A]  -- False
```

## Exercise guide

| Set | Topics | Functions or predicates |
| --- | --- | --- |
| [01 · Recursion](Haskell%20pt%201.txt) | Number sequences and tree transformations | `hailstone`, `mirror` |
| [02 · Trees](Haskell%20pt%202.txt) | Root-to-leaf paths and binary codes | `paths`, `codes`, `decode` |
| [03 · Regular expressions](Haskell%20pt%203.txt) | Matching by taking derivatives | `matchEmpty`, `deriv`, `matchDeriv` |
| [04 · Automata](Haskell%20pt%204.txt) | States and transitions over a three-letter alphabet | `accepts`, `threeA`, `abcs` |
| [05 · Prolog](Haskell%20pt%205.txt) | Tree structure and ordered lists | `tree`, `height`, `sorted` |

The original files keep their `.txt` extensions and include exercise prompts alongside the solutions. Some definitions are unfinished. To try the example, save Part 4 as `Project4.hs`, run `ghci Project4.hs`, then enter the expressions above.
