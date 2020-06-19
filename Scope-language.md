## Scope language formalization

### Syntax

```
ident     i    := x   (variable of the scope)
                | ([(y : S).]+)x (variable of inside sub-scopes)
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

### Well-formedness judgement

The variable context:

```
Gamma := [i]*;[(y: S)*] 

Delta := [S -> Gamma]*
```

We refer by `Delta(S)` the `Gamma` such that `Delta = Delta',S->Gamma,Delta''`

The typing judgements:
`Delta |- i ok`
`Gamma; Delta |- stmt ok => Gamma'`,
`Gamma; Delta |- S ok => Gamma`, 
`Delta |- p ok => Delta`.

### Well-formedness rules

#### Identifiers
We need to ensure that when we encounter an identifier of the type `(y:S).[...].(y':S').x` appears then `x` is already present in `Delta(S')` : this introduce an ordering in scopes definitions.
```
------------- (first pattern : no subscope calling)
Delta |- x ok

        i = (y:S)x
Delta(S) = Delta_S_x; Delta_S_y
      x \in Delta_S_x
-------------------------------  (base case for the second pattern : needed to ensure we cannot apply the above rule)
       Delta |- i ok

Gamma = Gamma_x; Gamma_y
 i = (y1:S1)(y2:S2)i'
 Delta |- (y2:S2)i' ok
------------------------
    Delta |- i ok
```

#### Statements
```
           Gamma = Gamma_x;Gamma_y
              Delta |- i ok
             i \notin Gamma_x
 forall j, free_variables(d_j) \in Gamma;Delta
------------------------------------------------
Gamma; Delta |- (definition i d_1,...,d_n) ok =>
            (Gamma_x,i;Gamma_y)

        Gamma = Gamma_x; Gamma_y
------------------------------------------
 Gamma; Delta |- (call_scope (y:S)) ok =>
        (Gamma_x; Gamma_y, (y:S))
```

#### Scopes
```
Gamma_0; Delta |- stmt ok => Gamma_1
Gamma_1; Delta |- stmts ok => Gamma_n
--------------------------------------
Gamma_0;Delta |- stmt,stmts ok => Gamma_n
       

----------------------------------------------------
Gamma;Delta |- [] ok => Gamma (empty statement list)
```

### Execution

```
Omega_x := [x -> e]*
Omega_y := [y -> Omega]*
Omega := Omega_x; Omega_y
```
One can note `Omega.x` (resp. `Omega.y`) to refer to `Omega_x` (resp `Omega_y`) inside `Omega`

```
Delta, p, Omega |- stmt ==> Omega
Delta, p, Omega |- stmts ==> Omega
```

#### Program
```
[(empty gamma)]; Delta_0 |- stmts ok => Gamma_S
        Delta_1 = Delta [S -> Gamma_S]
          Delta_1 |- p ok => Delta_n
-----------------------------------------------
     Delta_0 -> (S : stmts) p ok => Delta_n

-----------------------
Delta |- [] ok => Delta
```
#### Statement execution
First, the rules to handle definitions.
```
[d1 ... dn] -> e (reduction from the language of expressions)
------------------------------------------------------------------
Delta, p, Omega |- definition x [d1 ... dn] ==> Omega.x (x -> e); Omega.y

i = y.x
Omega' = Omega.y(y)[x -> d1 ... dn]
-----------------------------------------------------------------------
Delta, p, Omega |- definition i [d1 ... dn] ==> Omega.x; Omega.y[y -> Omega']

i = y.y'.i'
p, Omega.y(y) |- definition i [d1 ... dn] ==> Omega'
--------------------------------------------------------------------
Delta, p, Omega |- definition i [d1 ... dn] ==> Omega.x; Omega.y[y->Omega']
```

Then scope call. Let `Theta` a rescheduling operator on a scope definition (`[], Delta |- Theta(Sdef) ok => Gamma`). Let `Merge : p × Omega -> p` which merges recursively the new definitions of `Omega` into `p` (I will need to define it more precisely later).

```
Omega_S = Omega.y(y)
p' = Merge(p,Omega_S)
Sdef = Theta(p'(S)) (p'(S) denotes the block of code corresponding to S)
[], Delta |- Sdef ok => _ (now everything is in order...)
Delta, p' |- Sdef ==> Omega' (...so we can compute the subscope y:S)
Omega_x' = y.(Omega'.x) (prepend the definitions of Omega'.x with y)
--------------------------------------------------------------------
Delta, p, Omega |- call_scope (y:S) ==> Omega_x'; Omega_y
```

#### Scope execution
```
Delta, p, Omega_0 |- stmt ==> Omega_1
Delta, p, Omega_1 |- stmts ==> Omega_n
-------------------------------------------
Delta, p, Omega_0 |- stmt stmts ==> Omega_n

-------------------------------
Delta, p, Omega |- [] ==> Omega (empty statements list)