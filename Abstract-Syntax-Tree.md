# Abstract Syntax

## Phase 1
The following syntax represents the first incarnation of a Jeden parse tree. It is essentially a list of statements in the same order as found in the source.

    Module          ::= Module ( ModName, [Statement] )

    Statement       ::= TypeDef  ( Global, Type )
                     |  TermDecl ( Global, Type )
                     |  TermDef  ( Global, Lambda )
    
    Type            ::= TyVar ( Local )
                     |  TyFun ( Type, Type )
    
    Lambda          ::= Var ( Local )
                     |  Abs ( Local, Lambda )
                     |  App ( Lambda, Lambda ) 
    
    Global          ::= Global ( Ident, Position )
    Local           ::= Local  ( Ident, Position )
    
    Ident           ::= ALPHA ALPHANUM+

## Phase 2

The list of statements is transformed into a dictionary. Term declarations and definitions are gathered together. Duplicate global symbols are detected. At the end of this phase, each global symbol is assigned its meaning (semantics).

    Globals         ::= Globals  ( Global -> Meaning )

    Meaning         ::= TypeDef  ( Type, Position )
                     |  TermDecl ( Type, Position )
                     |  TermDef  ( Type, Lambda, Position )

## Phase 3

All global definitions are checked for their validity. Type definitions are checked to be well-formed. Term definitions are checked to be well-typed.

[[Algorithm C]] used for type-checking requires a the following data structures.

    Context          ::= Context  ( Local -> Typing )
    Typing           ::= Typing   ( Local -> (Local -> Type,Type) )

At the completion of type-checking, variables in lambda terms are annotated with type information. The Globals dictionary is updated to use this data structure in term definitions.

    Lambda           ::= Var      ( Local, Type )
                      |  Abs      ( Local, Type, Lambda )
                      |  App      ( Lambda, Lambda )

## Phase 4

This is a term reduction phase. In each definition, global terms are aggressively inlined. The resulting expression is beta-reduced.

At the completion of this phase, the whole package is dumped in a file for inspection and faster reloads.

## Phase 5

Terms are recast in forms suitable for interpretation and compilation. The interpretation form of term 'fun' is a function

    define fastcc <type> @"<path>:fun" (<ty1> <arg1>, <ty2> <arg2>, ...)

Note that since the function contains the `:` character, it is not callable directly from the C language. It also uses the fast calling convention.