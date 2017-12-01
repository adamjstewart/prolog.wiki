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

## Clauses

There are 3 types of clauses:

| Clause  | Pseudo-code     |
| ------- | --------------- |
| Rules   | `Head :- Body.` |
| Facts   | `Head.`         |
| Queries | `?- Head.`      |

The fact `Head.` is equivalent to the rule `Head :- true.`

## Expressions

In the above example, this line:

```prolog
parent_child(X, Y) :- father_child(X, Y).
```

can be modeled as:

```ocaml
RuleExp(
	CompoundTermExp(
		AtomExp "parent_child",
		ListExp(
			VarExp "X",
			VarExp "Y"
		)
	),
	CompoundTermExp(
		AtomExp "father_child",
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
FactExp(
	CompoundTermExp(
		AtomExp "mother_child",
		ListExp(
			AtomExp "trude",
			AtomExp "sally"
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
RuleExp(
	CompoundTermExp(
		AtomExp "sibling",
		ListExp(
			VarExp "X",
			VarExp "Y"
		)
	),
	ListExp(
		CompoundTermExp(
			AtomExp "parent_child",
			ListExp(
				VarExp "Z",
				VarExp "X"
			)
		),
		CompoundTermExp(
			AtomExp "parent_child",
			ListExp(
				VarExp "Z",
				VarExp "Y"
			)
		)
	)
)
```