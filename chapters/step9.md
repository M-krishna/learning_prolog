# Step 9: Combining goals at the prompt, and the `_` variable
The problem it solves. Two everyday annoyances. First, sometimes you want to ask a question that combines several facts, without writing a rule into your file just for one question. Second, sometimes a fact has a field you don't care about, but you still have to put *something* in that spot.

## Part A: Comma at the prompt
What it does. A query can have several goals separated by commas, and it means AND, exactly like a rule body. In fact, you can think of a query as **the body of a rule that has no head and never gets saved.** 

The same rules apply as inside a rule:
* Goals run **left to right**.
* The **same variable name** means the same value across all goals in that query.
* If a later goal fails, Prolog **backtracks** into earlier goals.

Try it. Load your `kb4.pl` (the one where you added `in_team(alice, hr)`) and run these, pressing `;` for more answers:
```prolog
?- manager(X), in_team(X, legal).
?- manager(X), in_team(Y, legal).
?- in_team(P, T), report_team(R, T).
?- manager(X), manager(Y).
```

**What to notice.**
* The first asks "which manager is in legal?" Because `X` appears in both goals, both must be about the same person. Only alice fits.
* The second looks almost the same, but uses `X` and `Y`. Now the two goals are **unconnected**, so you get every manager combined with every legal person. One letter changes the whole meaning.
* The third is a join through `T`: every person, their team, and a report belonging to that team. No rule needed.
* The fourth gives every pair of managers, **including alice with alice**. Nothing says X and Y must be different, so Prolog don't assume it.

## Part B: The `_` variable
What it does. `_` means "something is here, and I don't care what." It's called the **anonymous variable**. Two key facts about it:
* Prolog **doesn't show** its value in answers.
* **Every `_` is a separate variable**, even inside the same goal. So two underscores doesn't have to equal.

Try it. Still in `kb4.pl`:
```prolog
?- in_team(alice, T).
?- in_team(alice, _).
?- report_team(_, legal).
?- pair(X, X) = pair(a, b).
?- pair(_, _) = pair(a, b).
```

**What to notice.**
1. `in_team(alice, T`) lists her teams. `in_team(alice, _)` just answers "is alice in **any** team?" with `true`, and doesn't list anything.
2. `report_team(_, legal)` asks "does legal own **any** report?"
3. `pair(X, X)` fails (same name, must be equal), but `pair(_, _)` succeeds. Each `_` is its own, independent variable.

## Part C: The singleton warning
What it does. When loading a file, SWI-Prolog checks every clause. If a named variable appears **only once** in a clause, it prints a **"singleton variables"** warning. A variable used once can't connect anything, so it's often a typo (like writing `Team` in one place and `Taem` in another). It's only a warning, the file still loads.

Try it. Add this rule to the bottom of `kb4.pl`:
```prolog
has_team(Person) :- in_team(Person, Team).
```
Run `make.` and you'll see a warning mentioning `[Team]`. Now change `Team` to `_`:
```prolog
has_team(Person) :- in_team(Person, _).
```
Run `make.` again, and the warning is gone. Then try `?- has_team(carol).` and `?- has_team(Who).`

One extra detail: a name starting with an underscore, like `_Team`, also counts as "I don't care" and won't trigger the warning, but it lets you keep a readable name. Use it when you want the code to say *what* is being ignored.