# Scope language formalization

## Syntax

```
ident     i    := x   (variable of the scope)
                | (y : S).x (variable of inside sub-scopes)
expr      e    := ... (could be anything, where variables are ident)
default   d    := under condition e equals e
statement stmt := definition i [d]* (definition of a variable) 
                | call_scope (y : S) (sub-scope execution, not in the surface language)
scope     Sdef := (S : [stmt]*)
program   p    := [Sdef]* 
```

Exemples of programs trying to use or define sub-scopes variables: 

```
definition y.foo = [True => 2, ... => y.foobar]
call (y : S)
Correct program


call (y : S)
definition y.foo = 2
Incorrect program (defining sub-scope variable after call)


definition bar = y.foo
call (y : S)
Incorrect program (using sub-scope variable to define parent scope variable before call)
````

## Well-formedness 

### Judgements

The variable context:

```
Gamma := [x]*;[(y: S)*] 

Delta := [S -> Gamma]*
```

We refer by `Delta(S)` the `Gamma` such that `Delta = Delta',S->Gamma,Delta''`

The well formedness judgements:
`Delta |- i ok in S`
`Delta |- stmt ok in S => Gamma`,
`Delta |- SDef ok => Delta`,
`|- p ok => Delta`.

### Well-formedness rules

#### Identifiers
We need to ensure that when we encounter an identifier of the type `(y:S).x` appears then `x` is already present in `Delta(S')` : this introduce an ordering in scopes definitions.
```
       Delta(S) = Gamma
    Gamma = Gamma_x; Gamma_y
         x \in Gamma_x
-------------------------------- (first pattern : no subscope calling)
      Delta |- x ok in S

      Delta(S) = Gamma
Gamma = Gamma_x; Gamma_y
       y \in Gamma_y
    Delta |- x ok in S'
-------------------------------- (second pattern : subscope calling)
    Delta |- (y:S').x ok in S
```

#### Statements
```
     Delta = Delta1,S->Gamma,Delta2
        Gamma = Gamma_x;Gamma_y
        not (x \in Gamma_x)
 forall j, \forall i' \in free_variables(d_j), 
          Delta |- i' ok in S
-----------------------------------------------------------------
Delta |- (definition x d_1,...,d_n) ok in S => (Gamma_x,x;Gamma_y)


      Delta = Delta1,S->Gamma,Delta2
        Gamma = Gamma_x;Gamma_y
          not (y \in Gamma_y)
 forall j, \forall i' \in free_variables(d_j), 
Delta1,S->(Gamma_x;Gamma_y, (y:S')),Delta2 |- i' ok in S
--------------------------------------------------------
Delta |- (definition (y:S').x d_1,...,d_n) ok in S => Gamma

    Delta = Delta1,S->(Gamma_x;Gamma_y),Delta2
------------------------------------------------------------------
 Delta |- (call_scope (y:S')) ok in S =>  (Gamma_x;Gamma_y,(y:S'))
```

#### Scopes
```
Delta = Delta1,S->_,Delta1
Delta |- stmt ok in S => Gamma
Delta1,S->_,Delta2 |- stmts ok in S => Gamma'
--------------------------------------
Delta |- stmt,stmts ok in S => Gamma'
       

----------------------------- (empty statement list)
Delta1,S->Gamma,Delta2 |- [] ok in S => Gamma

Delta |- stmts ok in S => Gamma
-------------------------------
Delta |- S : stmts ok => Delta,S->Gamma
```

#### Program

```
Delta |- SDef => Delta'
Delta' |- SDefs => Delta''
--------------------------
Delta |- SDef, SDefs => Delta''

------------------------ (no scopes in program)
Delta |- [] ok => Delta

[] |- SDefs ok => Delta
---------------------------
|- SDefs ok => Delta

```

## Execution

```
Omega_x := [x -> e]*
Omega_y := [y -> Omega_x]*
Omega := Omega_x; Omega_y
```
One can note `Omega.x` (resp. `Omega.y`) to refer to `Omega_x` (resp `Omega_y`) inside `Omega`

**We need to precise the reduction inside the language of expression** :
```
Judgments of the form : Omega |- e -> e

----------------------
Omega |- x -> Omega(x)

-------------------------
Omega |- y -> Omega(y)(x)

------------------------- (this one returns the minimal d such that the justification is true)
Omega |- [d1 ... dn] -> e (and an error if there are none, or if there are conflicts)
```

```
Delta, p, Omega |- stmt ==> Omega
Delta, p, Omega |- stmts ==> Omega
```

#### Statement execution
First, the rules to handle definitions.
```
Omega |- [d1 ... dn] -> e (reduction from the language of expressions)
------------------------------------------------------------------
Delta, p, Omega |- definition x [d1 ... dn] ==> Omega.x,x -> e; Omega.y

i = y.x
Omega' = Omega.y(y),x -> [d1 ... dn]
-----------------------------------------------------------------------
Delta, p, Omega |- definition i [d1 ... dn] ==> Omega.x; Omega.y[y -> Omega']
```

Then scope call. Let `Theta` a rescheduling operator on a scope definition (`[], Delta |- Theta(Sdef) ok => Gamma`). Let `Merge : Sdef × Omega_x -> Sdef` which merges the new definitions of `Omega_x` into `p` (I will need to define it more precisely later).

```
Omega_S = Omega.y(y)
Sdef = Theta(Merge(p(S),Omega_S))     (p(S) denotes the block of code corresponding to S)
p' = p[S -> Sdef]  (read this as "p in which S is assigned Sdef")
|- p' ok => _ (now everything is in order...)
p' |- Sdef ==> Omega' (...so we can compute the subscope y:S)
Omega_x' = y.(Omega'.x) (prepend the definitions of Omega'.x with y)
--------------------------------------------------------------------
p, Omega |- call_scope (y:S) ==> Omega_x'; Omega_y
```

#### Scope execution
```
  p, Omega |- stmt ==> Omega'
 p, Omega' |- stmts ==> Omega''
----------------------------------
p, Omega |- stmt stmts ==> Omega''

-------------------------------------------------------
p, Omega |- [] ==> Omega (empty statements list)

p, [(empty omega)] |- stmts ==> Omega
-------------------------------------
     p |- (S : stmts) ==> Omega