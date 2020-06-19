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


```
definition y.foo = [True => 2, ... => y.foobar]
call (y : S)
Correct

Inside S:
  y.foobar = y.foo

call (y : S)
definition y.foo = 2
Incorrect


definition bar = y.foo
call (y : S)
False
````

### Well-formedness judgement

The variable context:

```
Gamma := [i]*;[(y: S)*] 

Delta := [S -> Gamma]*
```

We refer by `Delta(S)` the `Gamma` such that `Delta = Delta'[S->Gamma]Delta''`

The typing judgements:
`Delta |- i ok`
`Gamma; Delta |- stmt ok => Gamma'`,
`Gamma; Delta |- S ok => Gamma`, 
`Delta |- p ok => Delta`.

### Well-formedness rules

#### Identifiers
We need to ensure that when we encounter an identifier of the type `(y:S)...(y':S')x` appears then `x` is already present in `Delta(S')` : this introduce an ordering in scopes definitions.
```
------------- (first case where we encounter x alone)
Delta |- x ok

        i = (y:S)x
Delta(S) = Delta_S_x; Delta_S_y
      x \in Delta_S_x
-------------------------------  (base case for the second pattern)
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
