# C4 compiler design, implementation and verification

Status: implementation complete (assignments A-G).  This document is the
durable design record for the repository; update it when the architecture
changes.

## Objective

Complete the Saarland University C4 compiler project (assignments A-G) in this
repository.  Required CLI modes: --tokenize, --parse, --print-ast, --compile,
--optimize; accepted programs exit 0, rejected programs exit 1 and print
<filename>:<line>:<column>: error: <message>.  --compile and --optimize write
human-readable LLVM IR to <basename>.ll in the current directory (input
foo/bar.c produces bar.ll).

Host: macOS arm64.  Toolchain: Apple clang 21, CMake 4.4.5, Homebrew LLVM
23.1.5 at /opt/homebrew/opt/llvm (discovered through "brew --prefix llvm",
never a hard-coded Cellar path), Catch2 3.16.1.  No LLVM 15 was built.

## Original implementation assessment

Recovered repository: /Users/dzz/projects/c4, branch "decl", commit 8eb4cd1
plus an uncommitted, non-building parser/AST refactor.  Checkpoint commit
81c8655 preserves that state; the pre-redesign tree is also backed up under
/tmp/c4-original-*.tar.gz.

What worked and was preserved:
- The hand-written lexer recognized most C11 tokens, keywords, comments,
  strings, character constants, CR/LF/CRLF positions, and printed the required
  file:line:column: kind spelling token format.
- Symbol interning (SymbolInternalizer) and the .def keyword/token tables.

Lexer defects demonstrated on the original code (all fixed):
- // and /* */ comments at EOF were rejected as errors.
- 00 and 012 were accepted as constants (octal constants are outside C4).
- 42u, 42abc, 0x10, 1.0 were split into multiple tokens instead of being
  rejected as invalid constants.
- Token kinds for #, %=, %>, and | were wrong.
- Diagnostics printed an extra "error:"; invalid escapes were reported at the
  start of the literal instead of at the first invalid character.

Why the old AST obstructed development (established from the source):
- Every child was std::unique_ptr, so parser actions moved nodes through
  ActOn... callbacks and returned new owners.  Semantic actions determined AST
  lifetimes.
- Nodes stored const Decl&/const LabelDecl* references while the AST was still
  being built; labels were resolved through a back-list of references to nodes
  owned elsewhere, which is fragile under vector growth.
- Expr/Stmt/Decl used parallel hand-maintained hierarchies plus .def ranges;
  several declarations and definitions disagreed, so the worktree did not
  compile (NamedDeclarator/ValuedDeclarator, StructSpec,
  LabelDecl::getIdentifier, Function vs FunctionDecl).
- const_cast was pervasive and ownership transfer happened inside semantic
  actions, so later passes depended on AST internals.

Preserved: lexer architecture and behavior (fixed in place), token/keyword
tables, symbol interning, CLI contract.  Replaced: parser, AST, semantic
analysis, pretty printer, build files, tests.

## Final architecture

    source bytes
      -> Lexer (tokens incl. internal EOF)
      -> Parser (syntax-only AST)
      -> AST (vector-owned, typed 32-bit NodeIds, std::variant kinds)
      -> Sema (name resolution + type checking -> SemanticModel)
      -> Printer (AST only)
      -> CodeGen (AST + SemanticModel + TypeLayout -> LLVM 23 IR)
      -> [--optimize only] mem2reg -> own SCCP
      -> verified, human-readable .ll

--print-ast still runs Sema first so that it rejects the same invalid programs
as --parse (task D-001), but the Printer itself receives only the AST.

Source files:

    src/Support.hpp        SourceLoc, CompileError, Diagnostics
    src/Token.*            token kinds, spelling, tokenKindName
    src/Lexer.*            maximal-munch lexer, comments, constants, escapes
    src/SymbolInternalizer.*  interned Symbol handles (pointer identity)
    src/AST.*              vector-owned AST, typed IDs, declarator queries
    src/Type.*             interned algebraic types, tag records, TypeLayout over DataLayout
    src/SemanticModel.*    entities, scopes, and per-node semantic results
    src/Parser.*           recursive-descent / precedence-climbing parser
    src/Sema.*             scopes, declarators, type checking, labels
    src/Printer.*          reference pretty printer (task D format)
    src/CodeGen.*          module-wide IR and per-function lowering
    src/Optimizer.*        mem2reg only (permitted SSA construction)
    src/SCCP.*             own sparse conditional constant propagation
    src/Compiler.*         pipeline phases, target environment, .ll output
    src/main.cpp           CLI

### Pipeline phases and resource ownership

The orchestration layer is a sequence of value-returning phase functions rather
than a mutable Compiler object:

    TokenizedSource tokenize_file/tokenize_string(...)
    ParsedProgram   parse(TokenizedSource)
    AnalyzedProgram analyze(ParsedProgram, TypeContext&, TypeLayout&)
    llvm::Module    generate_module(const AnalyzedProgram&, TargetEnvironment&, name)
    void            optimize_module(llvm::Module&)
    void            write_module(const llvm::Module&, path, source_filename)
    int             run(filename, CompileMode)

Each result owns exactly the state its stage produced and nothing later stages
do not need:

- TokenizedSource owns the token vector and the SymbolInternalizer its token
  text and filenames point at.  Symbols are pointer-identity handles into that
  interner, so moving the interner forward leaves every token and AST spelling
  valid.  Tokenization needs no parser, Sema, or backend.
- ParsedProgram owns the SymbolInternalizer and the completed AST.  The parser
  consumes the token vector, so tokens are destroyed with the input stage; AST
  names remain valid because symbol ownership moved forward.
- AnalyzedProgram owns the ParsedProgram and the SemanticModel.  It borrows
  TypeContext and TypeLayout because those are shared with CodeGen.  Its
  constructor is private and only analyze() can create it, so a model that Sema
  has not completed cannot satisfy a later stage's requirement.
- TargetEnvironment owns the LLVMContext, DataLayout, and TypeLayout, and the
  target triple.  Its constructor performs the one-time LLVM target
  registration, derives the DataLayout from a generic-CPU target machine (with
  the established fallback layout), and builds the TypeLayout over the same
  context and layout.  It is constructed only for --compile/--optimize, so
  frontend-only modes never register targets or create a TargetMachine.
- generate_module creates the llvm::Module in the TargetEnvironment's context,
  sets its triple and data layout from the same environment, and lowers the
  AnalyzedProgram.  Sema and CodeGen therefore cannot observe different layout
  semantics.

run() composes the stages for each mode:

    --tokenize   tokenize_file -> print tokens (internal EOF skipped)
    --parse      tokenize_file -> parse -> analyze
    --print-ast  tokenize_file -> parse -> analyze -> Printer
    --compile    tokenize_file -> parse -> TargetEnvironment -> analyze
                 -> generate_module -> write_module
    --optimize   same, then optimize_module before write_module
    default      CompileMode::Compile

Frontend-only modes build a local FrontendEnvironment (LLVMContext,
DataLayout(""), TypeLayout) for Sema's sizeof handling.  In compile modes the
TargetEnvironment is declared before TypeContext and AnalyzedProgram, and the
module after them, so reverse declaration order destroys the module first, then
the analyzed program, then the borrowed types/layout, then the environment that
owns the context and layout.  The same ordering lets a CompileError from any
phase unwind without returning a partially analyzed stage result.

### AST ownership and node relationships

- One AST object owns all nodes by value in std::vectors: exprs_, stmts_,
  decls_, declarators_, type_specs_, labels_.
- Nodes refer to each other only through typed IDs: ExprId, StmtId, DeclId,
  DeclaratorId, TypeSpecId, LabelId, each a 32-bit index with an invalid
  sentinel.
- Node kinds are std::variant alternatives (ExprNode, StmtNode, DeclNode,
  DeclaratorNode).  The source location lives in the wrapper (Expr, Stmt,
  Decl, Declarator).
- TypeSpec is a variant of Void/Char/Int/StructReference/StructDefinition, and
  SizeofExpr is a variant of an expression operand or a type-name form.  A
  StructReference carries only a tag; a StructDefinition carries the tag
  (possibly null) and the field declarations, so a reference cannot carry
  fields and a definition cannot omit them.  Neither sizeof form can carry the
  other form's payload.
- FunctionDeclarator carries a parameter-clause variant: NoParameters for
  "()", VoidParameters for "(void)", or an explicit ParameterList.  The three
  syntactic forms stay distinguishable in the AST.
- ParenExpr preserves source parentheses.  Sema and CodeGen treat it as
  transparent; only the null-pointer-constant rule (S-009) distinguishes
  (0) from 0, and the printer omits the redundant parentheses.
- No code holds pointers/references into AST vectors across an insertion.
  Parsing finishes before Sema/CodeGen, so later phases obtain short-lived
  references through ast.expr(id) etc.
- AST nodes contain no resolved types, symbols, or semantic pointers.
- If profiling showed variant size/branch overhead mattered, split pools by
  node category or use a bump allocator; the ID-based interface stays.

### Semantic identities: DeclId, EntityId, ScopeId

Three identities are kept distinct:

- DeclId (AST.hpp) identifies a syntactic declaration node.  It never stands
  in for a symbol.
- EntityId (SemanticModel.hpp) identifies a declared object or function.  An
  entity owns its canonical type, linkage, definition state, first source
  location, the declarations that denote it, and (for a function definition)
  its parameter declarations.  Compatible redeclarations and block-scope
  declarations of an external function point at one entity.
- ScopeId (SemanticModel.hpp) identifies a lexical scope.  Scopes are owned by
  the model in stable storage, so an ID does not depend on a mutable scope
  stack position.  Each scope has a kind (file, block, function prototype,
  function), an explicit parent, and namespace-specific bindings: ordinary
  identifiers bind to entities, tags bind to StructDecl records, and function
  scopes also bind labels.  Members are not lexical bindings; they remain
  StructDecl::fields.

External linkage determines entity identity.  File-scope objects and all
functions are external; block-scope objects and parameters have no linkage.
Sema keeps a translation-unit index of external entities so a block-scope
function declaration and a later file-scope definition resolve to the same
entity, while the block binding itself stays local to its scope.

### SemanticModel

Independent from AST ownership, constructed after parsing and sized from AST
counts:
- ExprInfo: the common type and value category, plus one ExprDetails
  alternative: ConstantValue (value and null-pointer-constant flag), EntityId,
  MemberRef (record and field index), StringLiteralData (decoded bytes), or
  monostate for operators, calls and sizeof.  Exactly one alternative is
  meaningful for a given expression kind.
- DeclInfo: EntityId for an ordinary declaration, the ScopeId of the binding
  introduced by that declaration, and StructDecl* for a tag declaration.
- Entity storage: canonical type, kind, linkage, definition state, first
  location, declarations, and definition parameters.
- Scope storage: kind, parent, and ordinary/tag/label bindings.
- TypeSpecInfo: resolved StructDecl*.
- LabelInfo and per-StmtId goto targets.
- No tag-record storage: TypeContext owns the records; the model keeps the
  non-owning links that name them.

A function definition adopts the prototype scope of its defining declarator
as the function scope: parameter bindings and parameter-list tags remain
visible in the body, the scope is reparented to the declaration's enclosing
scope, and labels are bound there.  Prototype scopes of non-defining or
nested declarators remain dead and cannot leak names into the body.

### Type representation and interning

Type is a discriminated union (std::variant) with one alternative per C4
category:

- Void, Char, Int: no payload.
- Pointer{pointee}.
- Function{result, params}.
- Struct{record}: a StructDecl* owned by TypeContext, not a tag spelling.
- Array{element, count}: used only for string literals (C4 has no array
  declarators).

There is no separate Kind field.  Category-specific data is reached through
checked accessors (pointee(), element(), count(), result(), params(),
record()), each of which uses std::get and therefore fails loudly on a
mismatched access.  is<T>()/getIf<T>() provide category inspection; the
static predicates (isInteger, isPointer, isFunction, isObject, ...) are thin
queries over the variant.  Type objects are immutable once interned.

TypeContext remains the canonical interner: structurally identical pointer,
function, and array types share one Type object; struct types are keyed by
their StructDecl identity; primitive types are singletons.  Type objects are
owned by TypeContext in stable heap storage, so const Type* is a stable
canonical handle.  Incomplete and completed references to the same struct
retain the same Type, recursive structs through pointers work, and shadowed
tags have distinct identities.

TypeContext also owns the tag records.  add_struct creates a record and its
canonical struct type together; Sema then fills the record's fields and marks
it complete, which is what makes recursive and incomplete types possible.  The
type layer therefore no longer depends on the semantic model: Type.cpp includes
only Type.hpp, and the model holds non-owning links from scopes, declarations,
and type specifiers.

TypeLayout maps types to LLVM types and uses the host llvm::DataLayout for
sizes, alignment, and field offsets; Sema and CodeGen share it, so sizeof
cannot drift from the generated layout.

### Diagnostics

Diagnostics::error is the only error formatter and always throws CompileError,
which main turns into exit code 1.  The lexer reports the first invalid
character; the parser reports the first token that cannot continue the
grammar (or the EOF position for a missing token); Sema uses the first terminal
of the erroneous construct (operator for binary errors, keyword for
if/while/return, identifier for names).

### Symbols and tokens

SymbolInternalizer owns all interned spellings in one
std::unordered_set<std::string>.  Symbol is a pointer-sized, non-owning handle
to one element of that set: equal spellings from the same interner have the
same address, so equality and hashing are pointer comparisons and copying a
Symbol copies one word.  std::unordered_set keeps element addresses stable
across rehashing, and moving the set moves its nodes without changing those
addresses, so a Symbol stays valid until its interner is destroyed.  The
interner is moved through the pipeline stages rather than copied, which is what
keeps token and AST spellings alive.

A default-constructed Symbol is null and represents an absent name or tag;
non-null Symbols can only be produced by SymbolInternalizer.  There is no
SymbolId, generation counter, or extra indirection, and no empty-string
sentinel: if (symbol) distinguishes absence from an interned empty spelling.

Token is a value type with Kind, Text, Loc, and FileName and no default
constructor, so an uninitialized token cannot enter the stream.  Text and
FileName are interned Symbols; tokens never own spelling bytes.  The lexer
produces the end-of-input token explicitly, and --tokenize skips it.

### Lexer (task B)

Lexer(filename, source, SymbolInternalizer&) has one output, tokenize(), which
returns the complete token vector including the internal EOF token.  File
loading is not a lexer concern: Compiler::tokenize_file reads the bytes in
binary mode and reports "cannot open input file" at 1:1, then delegates to
tokenize_string, so both entry points use the same scanner.  The former
callback-based streaming interface was removed because no mode consumed tokens
incrementally.

The scanner is a single left-to-right cursor (peek/consume) over the source
bytes.  consume() treats CRLF as one newline and a lone CR or LF as one
newline, so SourceLoc line/column positions are 1-based and tabs advance one
column.  Punctuators are matched by a longest-first table, which implements
maximal munch and preserves digraph spellings; keywords are matched through
KeyWords.def.  Numbers, character constants, and string literals share the same
cursor and report restricted-C4 diagnostics (octal constants, suffixes,
multi-character constants, invalid escapes, unterminated literals and comments)
at the first offending position.  Processing is one pass over the input, and
token text is interned once per distinct spelling.

### Parser (task C)

Syntax-only; source parentheses are kept as ParenExpr so that rules that
distinguish spelling (S-009) can see them, while the pretty printer still
emits the fully parenthesized form.  It implements the restricted C4 grammar:
identifiers, constants, string literals, (), [], calls, ., ->, sizeof, unary
& * - ! +, binary * + - < == != && ||, ?:, =, declarations without
initializers, pointer/parenthesized/function declarators, abstract declarators
for sizeof, and labeled/compound/expression/if/if-else/while/break/continue/
return/goto statements.  Local function declarations are allowed; function
definitions are file-scope only.  Declarations are classified syntactically as
VarDecl/FunctionDecl/TagDecl from declarator shape.

Precedence climbing returns a BinaryOperator{op, precedence} value, and a
function declarator's parameter clause is parsed as one variant
(NoParameters/VoidParameters/ParameterList), so a caller never observes one
half of a decision.

### Sema (task E)

Implements the C4 semantics through explicit declaration operations: file-
scope and block-scope objects, function declarations and definitions,
compatible redeclarations, external-linkage identity, tentative definitions,
struct tags/forward declarations/completion, parameters, labels, recursive
and incomplete structs, pointer and integer checks, labels and goto
resolution, break/continue loop checking, and first-terminal error locations.
Declarations bind names into a ScopeId; compatible declarations reuse an
EntityId; a block-scope function declaration creates a local binding for the
external entity.  Struct parameters, struct returns and struct assignment are
rejected (explicitly permitted by task E); anonymous structs are supported.

Only the literal token 0 is a null pointer constant (S-009): constant folding
and parentheses preserve the value but never the null-pointer property.
Scope entry, the current function context, and loop depth are managed by
scoped guards (ScopePush, FunctionScope, LoopDepth), so no analysis path can
leave a stale scope, function, or loop state behind.

### Pretty printer (task D)

Printer(const AST&, std::ostream&) renders directly to the caller's stream and
depends only on the AST; the former SemanticModel constructor argument was
unused and is gone.  print() walks the file-scope declarations; print_decl,
print_stmt, print_expr, and print_declarator recurse with an explicit indentation
level, so there is no intermediate text and no second traversal to reconstruct
strings.  The printer owns no output and keeps no mutable state beyond its two
references.

Formatting follows the reference pretty.c: tabs for indentation, one blank line
between file-scope declarations, fully parenthesized expressions and
declarators, labels at column zero, sizeof expr printed as (sizeof expr) and
sizeof(type) as (sizeof(type)).  Type specs have two paths over the same struct
data: printTypeSpec renders declarations, where a struct definition is
multiline, while printFlatTypeSpec renders type-name contexts (sizeof,
parameters, and inline struct members), where it stays on one line.  Shared
helpers printTypeAndDeclarator/printFlatTypeAndDeclarator and the
printCompound/printControlledBody family keep declarations, fields, parameters,
and controlled statements on one formatting path.  The reference fixture
tests/fixtures/pretty.c is reproduced byte-exactly.

### Code generation (task F)

LLVM 23 opaque-pointer API with IRBuilder.  CodeGen is split into module-wide
and function-scoped responsibilities:

- CodeGen owns the llvm::Module and LLVMContext, the shared TypeLayout and
  TypeContext, the EntityId maps for external objects and functions, and
  module-wide string constants.  It creates external declarations once and
  verifies the module after all definitions.
- CodeGen::FunctionEmitter is a nested class constructed for exactly one
  function definition and destroyed afterwards.  It owns the current
  llvm::Function, its return type, the IRBuilder and alloca builder, the
  EntityId-keyed local allocas, the LabelId-keyed label blocks, and loop
  contexts.  There is no function state on the module-level object and no
  manual reset between definitions.

Expression lowering distinguishes four result categories:

- Place{address, type}: an addressable object, including string-literal
  arrays.  Assignment targets and member bases require this category.
- RValue{value, type}: a computed scalar (integer or pointer) value.  Void,
  struct, array, and function values are deliberately not representable.
- FunctionDesignator{callee, function type}: a callable function or function
  pointer.  Direct calls use the function; indirect calls use the pointer.
- VoidResult: evaluation with no resulting value, produced by void calls and
  void conditional expressions.

Conversions are explicit: emitValue applies lvalue-to-rvalue conversion,
array-to-pointer decay, and function-to-pointer decay; load performs a scalar
load; convert handles integer promotion/truncation, pointer compatibility, and
null pointer constants using Sema's ConstantValue::null_pointer_constant flag
(set only for the literal 0); emitDiscarded
evaluates an expression statement, applying scalar lvalue conversion without
requiring a value for arrays or structs.  Sema's value categories and the
canonical TypeContext types are authoritative; CodeGen only checks LLVM
lowering invariants.

The LLVM mapping is otherwise unchanged:
- char -> i8 (signed), int -> i32, pointers -> ptr, structs -> literal LLVM
  structs from TypeLayout, functions -> llvm::FunctionType.
- File-scope objects become zero-initialized LLVM globals; tentative
  definitions (int g; int g;) share one global by EntityId.
- Every local and parameter is allocated in the entry block and initialized
  with a store, which makes mem2reg applicable.  Locals without initializers
  keep C's indeterminate value.
- char values are sign-extended to i32 for arithmetic and truncated on
  assignment/parameter passing; int arithmetic wraps in 32 bits.
- Struct member access uses getelementptr with the shared struct layout; ->
  dereferences the pointer base; . uses the lvalue address.
- Arrays exist only for string literals: a private constant [N x i8] global,
  decaying to ptr.  Pointer arithmetic and subscripts use typed GEPs; pointer
  difference is computed in i64 and divided by the element size.
- Control flow uses explicit basic blocks: if/else, while, ?:, &&, || with
  short-circuit PHIs; PHI incoming blocks are recorded after each arm so
  nested expressions keep predecessor dominance.  Labels/goto use pre-created
  label blocks so forward gotos work; break/continue use the innermost loop
  context.
- Void functions emit ret void; non-void functions without a terminator get a
  zero return (matching main's implicit return).
- Missing local storage, missing labels or entities, invalid conversions, and
  invalid insertion points are internal errors: they throw
  std::runtime_error("codegen: ..."), which main reports as
  "c4: internal error: ..." with exit code 2.  CodeGen never synthesizes a
  global for a local entity and never emits source-language diagnostics.
- llvm::verifyModule runs after generation; invalid IR is an internal error.

### SCCP (task G)

Own implementation in src/SCCP.hpp and src/SCCP.cpp, operating on the SSA form
produced by mem2reg.  No LLVM optimization pass other than mem2reg is used;
LLVM's SCCP pass is not referenced.

Lattice (namespace sccp in src/SCCP.hpp):
- LatticeValue is std::variant<Unknown, Constant, Overdefined>.  A Constant
  always holds a non-null llvm::ConstantInt*; the other alternatives carry no
  payload.  Constants compare by bit width and APInt value, not pointer
  identity.
- The ordering is Unknown < Constant(c) < Overdefined.  join is the least
  upper bound, so distinct constants join to Overdefined.
- advance(state, next) performs state = join(state, next) and reports whether
  the state changed.  It is the only analysis-state update, which makes
  monotonicity structural rather than a convention.
- constantOrOverdefined maps a failed or unsupported constant fold to
  Overdefined; propagatedState returns Overdefined, Unknown, or nullopt for
  an instruction whose operands are not all constants.

Analysis (FunctionAnalysis -> AnalysisResult):
- AnalysisResult is an immutable snapshot for one unchanged function: the
  lattice value of each tracked instruction, the executable basic blocks, and
  the executable edges.  It borrows instruction and block pointers and is valid
  only until transformation starts mutating the IR.
- The entry block is executable.  Repeated full-function sweeps evaluate
  executable blocks and propagate their terminators until no state changes.
  Executable blocks and edges only grow and lattice states only advance, so
  the fixed point terminates.  The original full-sweep algorithm is retained;
  a worklist would not simplify these relationships for functions this size.
- A PHI meets only incoming values whose predecessor edge is executable.
- A conditional branch with a constant condition makes only its taken edge
  executable, an Overdefined condition both edges, and an Unknown condition
  no edge yet.
- Supported folds are integer binary operators (add/sub/mul/div/rem/and/or/
  xor/shifts, with div/rem-by-zero and undefined-shift guards), icmp, integer
  casts (trunc/zext/sext/bitcast), select, and PHI.  APInt supplies the
  arithmetic.  Loads, calls, allocas, GEPs and other unsupported operations
  are conservatively Overdefined.

Transformation (FunctionTransformer):
1. Substitute uses of every constant-lattice instruction with its constant.
   This is the only step that reads AnalysisResult.
2. Rewrite conditional branches with constant conditions as unconditional
   branches.  When both edges target the same block, collapse the duplicate
   PHI entries to the value selected by the taken edge.
3. Recompute CFG reachability from the entry block on the rewritten CFG.
4. Remove PHI operands whose incoming block is unreachable or is no longer a
   predecessor.
5. Replace dead blocks' used SSA results with poison, drop all references, and
   erase the blocks; this is safe for dead blocks that reference each other.
6. Iteratively delete unused, side-effect-free non-PHI, non-terminator
   instructions.
7. verifyModule runs on the result (driver and tests).

Steps 3-6 recompute CFG facts from the rewritten IR, so no analysis pointer is
used after mutation begins.  FunctionSCCP remains the per-function driver, and
SCCP::run applies it to every defined function.

Evidence (constant-branch program):

    int main(void) { int x; x = 1; if (1) { x = 2; } else { x = 3; }
                     while (0) { x = 4; } return x; }

--optimize output contains "ret i32 2", has no icmp, no if.else and no
while.body; the deleted branches and blocks are gone.

## Design matrix (FR–DP)

The pipeline diagram records the intended layering; this matrix records the
layering the code actually has.  For each functional requirement (FR) it marks
the design parameters (DPs) -- modules, state owners, and mechanisms -- that a
change would have to touch.  A mark means the requirement's behaviour depends
on that DP, so changing it can change the requirement's outcome; a cell is
marked only where a concrete dependency exists in the code (a call, an
include, or shared mutable state), never where the diagram alone suggests one.

Rows are requirements in pipeline order; columns are design parameters in
dependency order, from the shared foundation on the left to the composition
root on the right.  "O" marks the DP that owns the requirement's behaviour;
"x" marks another DP the requirement depends on.  An "x" to the right of the
owning "O" is a dependency on something later in the order: either deliberate
composition-root policy or a coupling signal.

Requirements:

- FR-LEX -- lexical analysis: maximal-munch tokens, comments, escapes, and
  ISO-8859-1 bytes with 1-based positions (L-001..L-015, A-008..A-010).
  Owner: Lexer.
- FR-SYN -- syntax analysis: the C4 grammar over the token stream into a
  syntax-only AST, reporting the first offending token (C-001..C-013).
  Owner: Parser.
- FR-NAME -- declaration semantics: scopes, entity identity and linkage,
  tentative definitions, tags, labels (S-001..S-030, declaration rules).
  Owner: Sema over SemanticModel.
- FR-TYPE -- expression semantics: canonical types, conversions, value
  categories, constant values, the null-pointer rule (S-001..S-030,
  expression rules).  Owner: Sema over TypeContext.
- FR-LAY -- object layout: sizeof, alignment, and field offsets agree between
  the front end and the emitted IR (S-* sizeof, F-* struct layout).
  Owner: TypeLayout.
- FR-PRT -- pretty printing: the reference task-D format, from the AST alone
  (D-001..D-008).  Owner: Printer.
- FR-IR -- IR generation: verifier-clean LLVM 23 IR that preserves C4
  semantics (F-001..F-009).  Owner: CodeGen.
- FR-OPT -- optimization: mem2reg and the project's own SCCP (G-001..G-010).
  Owner: Optimizer/SCCP.
- FR-CLI -- CLI and diagnostic contract: modes, exit codes, message format
  (A-001..A-007).  Owner: Compiler/main.
- FR-LIFE -- stage ownership and lifetimes: symbols, AST, and model move
  forward exactly once, and no partially analyzed stage can reach CodeGen
  (invariants 16, 17, 19, 20).  Owner: Compiler.

Design parameters, left to right:

    Sup  Support (SourceLoc, CompileError, Diagnostics)
    Sym  SymbolInternalizer
    Tok  Token and token kinds
    Lex  Lexer
    AST  AST
    Par  Parser
    Typ  TypeContext (canonical types and tag records)
    Mod  SemanticModel (entities, scopes, per-node results)
    Lay  TypeLayout
    Sema Sema
    Prt  Printer
    CG   CodeGen
    Opt  Optimizer and SCCP
    Drv  Compiler (stage entry points, TargetEnvironment, run) and main

| FR | Sup | Sym | Tok | Lex | AST | Par | Typ | Mod | Lay | Sema | Prt | CG | Opt | Drv |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FR-LEX | x | x | x | O | | | | | | | | | | x |
| FR-SYN | x | x | x | | x | O | | | | | | | | |
| FR-NAME | x | x | | | x | | x | x | | O | | | | |
| FR-TYPE | x | | | | x | | x | x | | O | | | | |
| FR-LAY | | | | | x | | x | x | O | x | | | | x |
| FR-PRT | | | | | x | | | | | | O | | | |
| FR-IR | | | | | x | | x | x | x | | | O | | x |
| FR-OPT | | | | | | | | | | | | x | O | x |
| FR-CLI | x | | | | | | | | | | | | | O |
| FR-LIFE | | x | x | | x | | x | x | x | | | | | O |

Two features put marks to the right of an owning "O": the driver column and
the FR-LAY row.  A third feature does not break the triangle but matters more:
the type/record cluster is the densest block, and it is the one place where two
requirements share mutable state.  Apart from these, every stage module depends
only on DPs to its left.

1. The driver column is marked by six requirements.  The composition root owns
   the file-read path and its diagnostic (Compiler.cpp, tokenize_file), the
   frontend-only DataLayout used for sizeof, the module triple and data layout,
   the mem2reg-then-SCCP order, and the stage-result ownership contracts with
   their declaration order (Compiler.hpp).  This is deliberate: stage modules
   stay free of I/O and mode policy.  The cost is that CLI-level changes can
   affect any FR, so those behaviours are verified through the driver, not per
   stage.

2. The type/record cluster {Typ, Mod, Lay, Sema} is still the densest block,
   but it is no longer cyclic.  TypeContext owns the tag records and keys
   struct identity by the StructDecl pointer (Type.cpp); StructDecl holds the
   canonical Type* and the field list TypeLayout reads.  Sema creates records
   through TypeContext::add_struct and is their only writer, so the dependency
   runs one way: Sema writes records through TypeContext, TypeLayout reads
   them, and neither the type layer nor the model depends on Sema.  In matrix
   terms FR-TYPE marks Mod and FR-NAME marks Typ, so the two requirements
   share state, but a change to struct representation stays inside the type
   layer.

3. Layout is split between computation and application.  TypeLayout computes
   sizeof and offsets (Type.cpp); Sema applies them to sizeof expressions
   (Sema::check_sizeof_type).  FR-LAY marks both, so a sizeof change may touch
   either module.  The split is tolerable because TypeLayout is a pure function
   of a completed StructDecl.

FR-OPT marks CG because mem2reg and SCCP consume the IR shape CodeGen emits:
entry-block allocas for mem2reg, and the PHI and branch forms SCCP folds and
rewrites.  That is a data contract through the IR, not a module dependency;
SCCP links only LLVM.

Sema also owns two requirements (FR-NAME and FR-TYPE) in one class.  That is a
column serving two rows: both share the declarator and scope machinery, so a
change to one can regress the other, and neither is reviewed in isolation.
This is not a cycle, and splitting the class is only worth its cost when a
concrete change forces it.

### Coupling signals and resolved cuts

1. StructDecl ownership (resolved).  The tag record moved from SemanticModel to
   Type.hpp and is now owned by TypeContext: add_struct creates a record and
   its canonical struct type together, and Type.cpp no longer includes
   SemanticModel.hpp.  The model keeps non-owning links from scopes,
   declarations, and type specifiers, so the type layer is usable and testable
   on its own and struct-representation changes stay in one module.

2. Write-only record state (resolved).  FieldInfo::offset, StructDecl::loc, and
   StructDecl::anonymous were written but never read; all three are gone, which
   also removes the second Sema -> TypeLayout call.  AST.hpp no longer includes
   Type.hpp for a Type it never names.  Field offsets remain a TypeLayout query
   covered by TypeTests, but no record stores them; CodeGen uses LLVM's
   CreateStructGEP.

3. Sema's two requirements (open).  A name-resolution pass and a type-checking
   pass over the same model would give FR-NAME and FR-TYPE separate owners, but
   the two share scope, declarator, and entity machinery that would have to be
   duplicated or extracted first.  The matrix records the coupling; it does not
   yet justify the split.

Scope: this matrix covers behaviour-bearing modules.  LLVM itself, the Catch2
suite, and the conformance harness are outside it.

Maintenance: update the matrix when a module boundary or an FR owner changes,
and re-derive cells from the include graph and call sites rather than from the
pipeline diagram.  A new "x" to the right of its owning "O" is a coupling
signal to resolve or to justify here, not a cell to add silently.

## Invariants

1. AST nodes are syntax-only; semantic results never extend node lifetime.
2. Node relationships use typed IDs, never owning pointers or cross-node
   references.
3. TypeContext pointer equality is the definition of type compatibility.
4. Diagnostics::error is the only error printer and always throws.
5. Every pass must leave a verifier-clean module.
6. Lexer output spelling is preserved exactly (escapes, digraphs).
7. --compile never runs optimization; --optimize runs only mem2reg and our
   SCCP.
8. DeclId is syntax, EntityId is semantic identity, and ScopeId is lexical
   scope; they are never used interchangeably.
9. Multiple DeclIds may denote one EntityId; each binding belongs to a
   defined ScopeId.
10. External linkage, not the syntactic declaration site, determines entity
    identity.
11. CodeGen expression results distinguish Place, RValue, FunctionDesignator,
    and VoidResult; a void expression is never an RValue.
12. A local EntityId resolves only to its own local storage; missing storage is
    an internal error, never a synthesized global.
13. FunctionEmitter state has exactly one function-definition lifetime; no
    module-level mutable function state exists.
14. Type categories are variant alternatives; category data is reachable only
    through checked accessors, and canonical Type* identity is preserved.
15. TypeSpec and SizeofExpr encode their mutually exclusive syntactic forms
    directly; an absent abstract declarator remains representable.
16. Stage results own the symbols and AST they expose; token and AST data are
    moved forward, never duplicated.
17. AnalyzedProgram exists only after Sema completes, and CodeGen consumes it;
    a partially analyzed model cannot satisfy a later stage.
18. Frontend-only modes construct no TargetEnvironment and perform no target
    registration.
19. Symbols are pointer-identity handles: equal spellings from one interner are
    the same Symbol, null means absence, and non-null Symbols only come from an
    interner that outlives their uses.
20. A token has no empty state; its spelling and filename borrow the stage's
    interner and remain valid when that interner moves to the next stage.
21. The Printer consumes only the AST and writes to a caller-owned stream; it
    holds no semantic model, intermediate text, or formatting state between
    nodes.
22. A struct tag record is owned by TypeContext; scopes, declarations, and type
    specifiers hold non-owning links, and Sema is the only writer that
    completes a record.

## Build and test

    make                 # configure + build build/debug/c4
    make test            # CTest: Catch2 unit tests + e2e/differential suite
    cmake -S . -B build/debug -G Ninja -DCMAKE_BUILD_TYPE=Debug
    cmake --build build/debug
    ctest --test-dir build/debug --output-on-failure

The build discovers Homebrew LLVM and Catch2 through "brew --prefix", links
libLLVM-23.dylib, and links the tests against Catch2 3.

## Verification

- 126 Catch2 test cases (lexer, symbol/token, parser, Sema, types/AST, printer,
  codegen, SCCP, pipeline) plus the end-to-end harness (127 CTest tests), all
  passing in Debug, Release, and AddressSanitizer builds.
  Nine Sema cases are architectural regressions for entity identity, binding
  identity, and scope lifetime; eleven CodeGen cases cover typed expression
  results, missing local storage, conversions, calls, control flow, and
  function-state isolation; eight Type/AST cases cover canonical
  primitive/pointer/function/array/struct identity, incomplete-to-complete
  struct identity, predicates and printing, TypeLayout sizes and offsets, both
  sizeof forms, TypeSpec alternatives, and checked category access.
  Eleven pipeline cases cover token/symbol ownership, parse-before-Sema
  separation, the analyzed-program prerequisite, target-free frontend
  execution, failure behavior, independent invocations, per-mode stage
  composition, output naming, and default/--compile equivalence.
  Five Symbol/Token cases cover pointer-identity interning, Latin-1 bytes,
  interner growth, stage-move lifetime, and the non-default token invariant;
  thirteen lexer cases cover maximal munch, tab and CR/LF/CRLF positions, exact
  diagnostics, digraph spellings, large inputs, and file/string equivalence;
  thirteen printer cases cover the reference fixture, nested declarators and
  expressions, inline and multiline structs, digraph canonicalization, and
  print-parse-print idempotence.
  Twenty-five SCCP cases cover the lattice algebra (joins, overdefined
  propagation, monotonic advance), executable-edge PHI inputs, constant and
  overdefined branches, duplicate PHI edges, dead-block cycles, integer/cast/
  select folding, side effects, unsupported operations, and cyclic-CFG fixed
  points.  Optimized IR for the 23 end-to-end programs and the 11 SCCP
  conformance fixtures is byte-identical to the accepted pre-redesign
  baseline.
- Lexer token streams and Printer output were compared with the pre-refactor
  baseline over 152 sources (23 e2e programs, pretty.c, 124 parser-valid cases,
  and 4 printer-exact cases): all 350 outputs matched byte-for-byte, including
  --compile/--optimize IR for the 23 e2e programs.
- End-to-end suite tests/e2e/run_e2e.py: 23 accepted programs x
  {--compile, --optimize} plus 14 rejected programs (430 checks); each
  accepted program is compiled to .ll, linked with clang, executed, and
  compared against its expected exit status and stdout; the original C source
  is also compiled with clang and checked differentially.  --print-ast output
  is re-parsed to check
  the printer/parser round trip.  Rejected programs must exit 1, print the
  required diagnostic format, and produce no .ll.
- Full A-G conformance harness: 726/726 cases passed, including 108/109
  grammar alternatives (the uncovered alternative is
  struct-declaration/without-declarator-list).
- The harness writes results/evidence.json and COVERAGE.md as generated,
  untracked artifacts; requirements.yaml remains the tracked specification and
  is synchronized with --update-requirements.
- LLVM verifier checks pass for generated IR in both --compile and --optimize;
  the conformance suite also runs llvm-as and executes both modes.
- Manual probes verified token positions/format, the reference printer
  fixture, pointer/struct/function-pointer edge cases, and SCCP IR.

## Progress

- [x] Recover repository, backup/checkpoint, assess original lexer and AST.
- [x] Fixed lexer (comments at EOF, constants, token kinds, diagnostics, CRLF,
      digraphs).
- [x] Vector/variant AST with typed NodeIds and independent SemanticModel.
- [x] Type interning and shared TypeLayout.
- [x] Parser and parser tests.
- [x] Sema and acceptance/rejection matrix.
- [x] Printer, byte-exact reference fixture, printer tests.
- [x] Modern CMake/Makefile build with Homebrew LLVM 23 and Catch2.
- [x] LLVM 23 code generation and --compile.
- [x] Own SCCP and --optimize (mem2reg only as permitted).
- [x] End-to-end and differential tests.
- [x] Full CTest verification.
- [x] CodeGen redesign: typed expression results and function-scoped emitters.
- [x] Algebraic Type representation and AST invariant cleanup.
- [x] Phase-oriented pipeline with explicit ownership and target-free frontend
      modes.
- [x] Algebraic SCCP lattice with an explicit analysis result and
      transformation boundary.
- [x] Symbol/Lexer/Printer architectural refactor: pointer-identity Symbol
      handles, one lexer interface, AST-only stream printer.

## Known limitations (within the assignment scope)

- No preprocessor, no full C11, no arrays declared by the source language, no
  initializers, no for/do/switch/unions/enums/typedefs (outside C4).
- Struct parameters, struct returns and struct assignment are rejected, as
  task E permits.
- --optimize intentionally keeps single-input PHIs and trivially redundant
  blocks; the required SCCP transformations (constant substitution, branch
  folding, dead instruction removal, unreachable block removal) are performed.
