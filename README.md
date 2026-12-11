# Picompiler
 
A front end for a **simplified Pascal** compiler, written in C++: a lexical analyzer (scanner) and a recursive-descent syntax analyzer (parser), built as a university compilers course assignment.
 
## How it works
 
The program runs two passes in sequence:
 
```
teste.txt ──► Analex ──► saidaAnalex.txt ──► AnaSint ──► syntax errors (if any)
 (Pascal)   (lexical)    (token stream)      (parser)
```
 
1. **Lexical analysis (`Analex`)** reads the Pascal source, ignores case, and writes a token stream to `saidaAnalex.txt`. Reserved words and symbols become short tokens, identifiers become `id<N>` and numbers become `num<value>`.
2. **Syntax analysis (`AnaSint`)** reads that token stream and checks it against the grammar using one method per grammar rule. Errors are reported with the line number, the offending token and what was expected.
 
### Tokens
 
| Source | Token |
| --- | --- |
| `program`, `label`, `var`, `procedure`, `function` | `prog`, `lbl`, `v`, `proc`, `fn` |
| `integer`, `boolean` | `int`, `bool` |
| `begin`, `else`, `read`, `write` | `beg`, `el`, `rd`, `wrt` |
| `div` | `/` |
| `end`, `if`, `then`, `while`, `do`, `or`, `and`, `not` | unchanged |
| `. ; , ( ) : = + - * := <= >=` | unchanged |
| identifier | `id0`, `id1`, ... (numbered in order of first appearance, one entry per distinct name) |
| number | `num<value>` |
 
The lexer also reports malformed numbers or identifiers (for example `12ab`) and unknown symbols, with the line number.
 
### Example
 
Input (`teste.txt`):
 
```pascal
program exemplo1;
begin
	while i<=n do
	begin
		soma;
		write (s);
		i:=i+1;
	end
end.
```
 
Token stream written to `saidaAnalex.txt`:
 
```
prog id0 ;
beg
	while id1 <= id2 do
	beg
		id3 ;
		wrt ( id4 ) ;
		id1 := id1 + num1 ;
	end
end .
```
 
Example error messages (printed to the terminal, with colors):
 
```
Lexical Error: Simbolo desconhecido
1 | @
 
Syntax Error:
2 | v
Expected: ;
```
 
## Build and run
 
You need a C++ compiler such as `g++`.
 
```bash
g++ *.cpp -o picompiler
./picompiler        # on Windows: picompiler.exe
```
 
The program always analyzes the file **`teste.txt`** in the current directory (the path is set in `T1_Compiladores_LucasTrevizanPicoli.cpp`), so replace its content to analyze another program. Tested with `g++` 13 on Windows and Linux.
 
On Linux and macOS, source files with Windows line endings (CRLF) make the lexer report `\r` as an unknown symbol. Convert them first, for example with `dos2unix teste.txt`.
 
## Project structure
 
| File | Purpose |
| --- | --- |
| `T1_Compiladores_LucasTrevizanPicoli.cpp` | Entry point: runs the lexical analysis, then the syntax analysis |
| `Analex.h` / `Analex.cpp` | Lexical analyzer and token stream generation |
| `AnaSint.h` / `AnaSint.cpp` | Recursive-descent syntax analyzer |
| `Constantes.h` / `Constantes.cpp` | Alphabets, reserved words, token table and identifier table |
| `Exceptions.h` / `Exceptions.cpp` | Lexical and syntax error reporting |
| `teste.txt` | Input program analyzed by default |
| `Trab1_Compiladores.txt` | Larger sample program from the assignment (declarations, procedure, `if`, `while`) |
 
## Supported language subset
 
The grammar follows a simplified Pascal:
 
- Program header and block: `program <id>; <block>.`
- Variable declarations (`var`) with the types `integer` and `boolean`
- Procedure and function declarations with formal parameters
- Compound statements (`begin ... end`), labels, assignment (`:=`), procedure calls
- `if ... then ... else ...` and `while ... do ...`
- Expressions with `+`, `-`, `or`, `*`, `div`, `and`, `not`, parentheses, function calls and the relational operators
 
## Known limitations
 
Checked against small test programs:
 
| Works | Known issues |
| --- | --- |
| Tokenization of the supported subset, identifier numbering and lexical error reporting | `while ... do` statements |
| Program header, `var` declarations, procedure declarations | Blocks with two or more statements separated by `;` |
| Single assignments with arithmetic expressions | `read(...)` and `write(...)` calls |
| `if ... then ... else ...` | Function declarations (the parser expects `func`, but the lexer emits `fn`) |
| Reporting a missing `;`, `.` or other expected token, with the line number | The operators `<`, `>` and `<>` are not converted to tokens yet (`<=` and `>=` are) |
 
Other limitations:
 
- Comments (`(* ... *)`) are not supported.
- Only lexical and syntax analysis are performed: type checking, symbol resolution and code generation are outside the scope of the assignment.
- The parser keeps going after the first error, so one mistake can produce several messages.
- Lexical error messages are in Portuguese.
 
## Author
 
**Lucas Trevizan Pícoli**: [GitHub](https://github.com/Picoleh)
 
