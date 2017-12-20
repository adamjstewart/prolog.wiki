# Prolog Implementation in OCaml

## An example of a Prolog program

```prolog
mother_child(trude, sally).

father_child(tom, sally).
father_child(tom, erica).
father_child(mike, tom).

sibling(X, Y)      :- parent_child(Z, X), parent_child(Z, Y).

parent_child(X, Y) :- father_child(X, Y).
parent_child(X, Y) :- mother_child(X, Y).

?- sibling(sally, erica).
```

## Declarations

There are 3 types of declarations:

| Declaration | Pseudo-code     |
| ----------- | --------------- |
| RuleClause  | `Head :- Body.` |
| FactClause  | `Head.`         |
| Query       | `?- Head.`      |

The fact `Head.` is equivalent to the rule `Head :- true.`

## Expressions

In the above example, this line:

```prolog
parent_child(X, Y) :- father_child(X, Y).
```

can be modeled as:

```ocaml
RuleClause(
	CompoundTermExp(
		ConstExp (AtomConst "parent_child"),
		ListExp(
			VarExp "X",
			VarExp "Y"
		)
	),
	CompoundTermExp(
		ConstExp (AtomConst "father_child"),
		ListExp(
			VarExp "X",
			VarExp "y"
		)
	)
)
```

Similarly, this line:

```prolog
mother_child(trude, sally).
```

can be modeled as:

```ocaml
FactClause(
	CompoundTermExp(
		ConstExp (AtomConst "mother_child"),
		ListExp(
			ConstExp (AtomConst "trude"),
			ConstExp (AtomConst "sally")
		)
	)
)
```

A more complicated line like:

```prolog
sibling(X, Y) :- parent_child(Z, X), parent_child(Z, Y).
```

would be modeled as:

```ocaml
RuleClause(
	CompoundTermExp(
		ConstExp (AtomConst "sibling"),
		ListExp(
			VarExp "X",
			VarExp "Y"
		)
	),
	ListExp(
		CompoundTermExp(
			ConstExp (AtomConst "parent_child"),
			ListExp(
				VarExp "Z",
				VarExp "X"
			)
		),
		CompoundTermExp(
			ConstExp (AtomConst "parent_child"),
			ListExp(
				VarExp "Z",
				VarExp "Y"
			)
		)
	)
)
```