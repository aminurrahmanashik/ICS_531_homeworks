# ICS 535 — Design and Implementation of Programming Languages

This repository contains programming examples adapted from my coursework in **ICS 535**, a graduate course at **King Fahd University of Petroleum & Minerals (KFUPM)**. A substantial portion of the course material is also included in KFUPM’s **PhD comprehensive exam in Computer Science**.

The examples cover functional programming, multiprocessing, logic programming, memory layout, scoping, and parsing. Each example uses its own sample data and can be run from the repository root.

## Explore the examples

| Topic | Examples | What to look for |
| --- | --- | --- |
| Functional programming and multiprocessing | [Python higher-order functions](functional/higher_order.py), [C tail recursion](functional/tail_sum.c), [Python process pool](functional/parallel_primes.py), [Scheme macro](functional/map_macro.scm), [Racket image composition](functional/signal.rkt) | Map, filter, and fold data. Carry a running total through a tail call. Split a prime-counting workload across processes. |
| Logic programming and pointers | [Prolog goal order](logic/goal_order.pl), [C++ goal search](logic/goal_search.cpp), [Prolog route search](logic/routes.pl), [sentence validation](logic/sentences.pl), [logic gates](logic/gates.pl), [C++ heap pointers](logic/heap_pointer.cpp) | See how goal order affects negation with unbound variables. Use facts and rules to describe routes, sentences, and Boolean outputs. Follow a double pointer to a value on the heap. |
| Scoping, memory layout, and parsing | [Scope and grammar notes](language-tools/NOTES.md), [C++ record layout](language-tools/record_layout.cpp), [LL(1) parser](language-tools/predictive_parser.py), [Lark grammar](language-tools/toy_language.lark) | Compare lexical and dynamic scope, inspect field offsets, and trace an LL(1) parse. Use Lark to parse functions, conditionals, loops, and array initializers. |

## Run the examples

Run these commands from the repository root in a Bash-compatible shell. The examples use Python 3, a C11 compiler, a C++17 compiler, SWI-Prolog, or Racket, depending on which examples you want to run.

### Python

```sh
python functional/higher_order.py
python functional/parallel_primes.py --limit 400000 --workers 1 2 3 4 5 --trials 5
python language-tools/predictive_parser.py 'rate + count * (offset + extra)'
```

The higher-order example keeps deliveries of five minutes or less and totals 660 seconds. The expression parser prints the stack, remaining input, and action on each line. Try `'rate + * count'` to see a rejected expression.

### C and C++

```sh
mkdir -p build

cc -std=c11 -Wall -Wextra functional/tail_sum.c -o build/tail_sum
./build/tail_sum

c++ -std=c++17 -Wall -Wextra logic/goal_search.cpp -o build/goal_search
./build/goal_search

c++ -std=c++17 -Wall -Wextra logic/heap_pointer.cpp -o build/heap_pointer
./build/heap_pointer

c++ -std=c++17 -Wall -Wextra language-tools/record_layout.cpp -o build/record_layout
./build/record_layout
```

The tail-recursive example prints `19`. The goal search finds `atlas` and `guide`. The pointer example stores `42` through two levels of indirection. Pointer addresses can change between runs, and record layout depends on the compiler and target platform.

### Prolog

```sh
swipl -q -s logic/goal_order.pl -g 'findall(X-Y, companion_early(X,Y), Early), writeln(Early), findall(X-Y, companion_late(X,Y), Late), writeln(Late)' -t halt
swipl -q -s logic/routes.pl -g 'findall(Path, route(cedar, harbor, Path), Paths), writeln(Paths)' -t halt
swipl -q -s logic/sentences.pl -g 'valid_sentence([the,sensor,seems,ready]), writeln(accepted)' -t halt
swipl -q -s logic/gates.pl -g 'signal(1,0,1,Output), writeln(Output)' -t halt
```

The goal-order query prints an empty list for the early check and two ordered pairs for the late check. The route query finds three paths with zero, one, and two stops. The sentence query prints `accepted`, and the gate query prints `1`.

### Scheme and Racket

```sh
racket functional/map_macro.scm
racket functional/signal.rkt
```

The macro prints `(5 8 11)`. The image example uses `2htdp/image` and writes `signal.png` to the current directory.

### Toy language parser

```sh
python -m venv .venv
. .venv/bin/activate
python -m pip install -r language-tools/requirements.txt
python language-tools/parse_program.py language-tools/control_flow.mini
```

The parser checks the syntax of the [sample program](language-tools/control_flow.mini) and prints its parse tree. Evaluating the program or checking declared array lengths would require a separate semantic pass.

## Multiprocessing results

The [benchmark CSV](results/prime-benchmark.csv) records a sample run on Linux with Python 3.12.16. Every worker configuration counted **33,860 primes** up to 400,000. The reported time is the median of five trials and includes creating and closing the process pool. Timings depend on the machine and system load.

![Line chart showing the median elapsed time for one through five worker processes](results/prime-benchmark.png)
