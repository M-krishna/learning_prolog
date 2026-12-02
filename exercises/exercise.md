**How to work.** for every query, **write down your prediction first**, then run it. If you get stuck ask for a hint instead of the answer.

## Easy
**E1. Facts and queries**. Create `ex1.pl` with facts saying: ana knows python, ana knows prolog, ben knows python, ben knows rust, cara knows haskell. Then write queries for:
* Does ana know rust?
* Who knows python?
* What does ben know?
* Who knows python AND rust?
* Does cara know any language at all? (use `_`)
* Who knows at least one language? (use `_`, and explain why some names repeat)
* Every person and language pair

### Solution
```prolog
%% Facts
knows(ana, python).
knows(ana, prolog).
knows(ben, python).
knows(ben, rust).
knows(cara, haskell).

%% Queries (inside the swipl interpreter shell)
?- knows(ana, rust).    %% false.
?- knows(Who, python).
?- knows(ben, What).
?- knows(Who, python), knows(Who, rust).
?- knows(cara, _).  %% true.
?- knows(Who, _).
?- knows(Who, What).
```

## Easy
**E2. Predict the unification**. No file needed. Predict true/false and what each variable becomes, then check:
```prolog
?- food(pizza) = food(X).           % X = pizza
?- food(pizza) = food(pasta).       % false.
?- pair(X, X) = pair(a, b).         % false.
?- pair(X, Y) = pair(a, a).         % X = a, Y = a. And Prolog writes it as X = Y, Y = a.
?- pair(X, b) = pair(a, Y).         % X = a, Y = b.
?- pair(_, _) = pair(a, b).         % true.
?- pair(_, X) = pair(a, b).         % X = b.
?- likes(ana, food(X)) = likes(Who, food(pizza)).   % Who = ana, X = pizza.
?- f(g(X), X) = f(Y, a).            % X = a, Y = g(a).
?- 1 + 2 = X.                       % X = 1 + 2. Side note: 1 + 2 = 3. is false.
?- X = Y, Y = mia.                  % X = Y, Y = mia.
```

## Easy
**E3. Spot the problems.** Before loading this file, predict what goes wrong and why. Then load it and read every message carefully.
```prolog
likes(ana, Pizza).
likes(ben, pasta).
likes(cara, salad).
```
Then ask `?- likes(ana, chocolate).` and explain the answer.