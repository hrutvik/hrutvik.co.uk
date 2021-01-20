---
layout: page
title: Research
permalink: /research/
---

## Publications

- *Proof-Producing Synthesis of CakeML from Monadic HOL Functions* - Oskar Abrahamsson, Son Ho, **Hrutvik Kanabar**, Ramana Kumar, Magnus O. Myreen, Michael Norrish, Yong Kiam Tan. To appear, [Journal of Automated Reasoning](https://link.springer.com/journal/10817).

### Other

Recently, I placed second at the [POPL 2020 Student Research Competition](https://popl20.sigplan.org/track/POPL-2020-Student-Research-Competition) (see above).

You can also find my undergraduate dissertation [here](/assets/pdf/Hrutvik_Kanabar_dissertation.pdf).
In this third-year project I implemented and verified a compiler optimisation for the CakeML compiler.
My supervisors were: [Magnus Myreen](http://www.cse.chalmers.se/~myreen/) (technical - CakeML), [Stephen Kell](https://www.cs.kent.ac.uk/people/staff/srk21/) (project planning and dissertation), and [Anthony Fox](https://acjf3.github.io/) (technical - HOL4).
This is what led me to my current PhD work!

## My work

[CakeML](https://cakeml.org) is an open-source, ML-like programming language, verified compiler, and proof ecosystem.
The CakeML language, semantics, and compiler algorithm are all specified in higher-order logic, using the interactive theorem-prover [HOL4](https://hol-theorem-prover.org).
This allows end-to-end verification of semantic-preservation for the compiler, and boostrapping in the logic.

My project aims to create practical techniques for writing useful, verified CakeML applications.
My current aim is to build a semantic type system for CakeML: this would reason about programs that *behave* as if they have a certain type, but are not *syntactically* typeable.
Crucially, this semantic notion of typing must co-exist with the more common syntactic one.
The canonical use case is:
1. Write a fast CakeML library using *unsafe* (syntactically untypeable) code (e.g. array sorting using array accesses which are not bounds-checked).
2. Prove that this library is semantically well-typed - i.e. it can safely be used at the intended type.
3. Users should be able to write syntactically typeable code which calls this *unsafe* library with no added cost.
4. **Result**: unsafe, optimised code in a safe, end-to-end verified compiler!

I am exploring a unary, step-indexed logical relation to solve this problem, taking inspiration from projects such as [RustBelt](http://plv.mpi-sws.org/rustbelt/).
We believe this approach is general enough to allow for other interesting use cases (see below).

### Current work - a logical relation for semantic typing in CakeML

The top-level CakeML compiler correctness theorem requires that any source program has a non-failing semantics (to permit greater optimisation).
We enforce this condition in one of three ways:
* Syntactic type inference and syntactic type soundness (progress + preservation): our inferencer infers a type iff a program is typeable, and by type soundness we achieve the condition
* [Proof-producing translation from HOL to CakeML](https://cakeml.org/jfp14.pdf).
* [Characteristic formulae](https://cakeml.org/esop17.pdf) (verification condition) generation and manual proof in separation logic.

Each of these present restrictions:
* Syntactic typing prevents e.g. fast imperative programs which remove array bounds checks.
* Translation from HOL requires functions to be specifiable in HOL - non-terminating programs are not expressible.
* Separation logic proof requires a great deal of effort, even for programs which use a minimal amount of unsafety.

We would like a more general way of ensuring safety, which will ideally allow us to mix these three methods.

**We plan to create a logical relation which will express a semantic type system for CakeML.**
By proving *compatibility lemmas* (semantic versions of each syntactic typing rule), we can compose syntactically typeable code and semantically typeable code with no added effort.
We also aim to integrate this with the existing CakeML [refinement invariants](https://cakeml.org/jfp14.pdf) and [**characteristic formulae**](https://cakeml.org/esop17.pdf) framework to some extent, so that we can re-use proofs in these frameworks for semantic typing proofs.

Our intended use cases are:
* **Permitting composition of safe and unsafe code.**
  Provided unsafe code is well-encapsulated and so can be given a semantic type, this will allow for more performant code (see example above).
  This is a well-known use of semantic type systems.

* **Reasoning about type abstraction.**
  Many modules hide their implementations using type abstraction, and so maintain internal invariants.
  Semantic typing is well-known as a way of reasoning about the preservation of these invariants.

  We aim to use this to prove soundness for Candle, a HOL theorem-proving kernel implemented in CakeML.
  Like all LCF-style kernels, Candle implements a core module which implements and hides a theorem datatype, exposing only primitive inference rules operating on this datatype.
  The strong typing of CakeML ensures that only the module can construct theorems, so all theorems must be created using only these primitive rules.
  Proving soundness of Candle therefore relies on proving the type abstraction holds.

* **Compiling languages with stronger type systems to CakeML.**
  We aim to compile languages with stronger type systems (dependent typing, type classes, and so on) to CakeML in a verified way.
  Ideally each compilation will produce a semantic type judgement, preserving our ability to reason about the safety of compiled code and also compose it with code written in CakeML.

  For example, the Coq theorem-prover can (unsafely) extract code to OCaml.
  The weaker type system of OCaml necessitates insertion of unsafe casts in the extracted code, losing formal proof of safety.
  However, a verified extraction to CakeML could preserve safety using our semantic type system.
  This would also allow composition with our compiler correctness theorem, and so enable a verified compilation pipeline from Coq to target code.
  For this, we would take inspiration from projects such as [CertiCoq](https://www.cs.princeton.edu/~appel/certicoq/) and [Coq Coq Correct!](https://www.irif.fr/~sozeau/research/publications/drafts/Coq_Coq_Correct.pdf).

### Previous work - translation from higher-order logic to stateful CakeML

This work will appear in a special issue of the [Journal of Automated Reasoning (JAR)](https://link.springer.com/journal/10817) (see above).

I was involved in an effort to improve CakeML's [**monadic translator**](https://cakeml.org/ijcar18.pdf), with [Oskar Abrahamsson](https://www.chalmers.se/en/staff/Pages/oskar-abrahamsson.aspx) and other CakeML developers.
This machinery translates higher-order logic functions written in a state-and-exception monad to stateful CakeML, allowing for generation of more efficient code.
As with CakeML's [pure translator](https://cakeml.org/jfp14.pdf), each translation produces a proof that the generated CakeML correctly implements the HOL function.
These translators are key to bootstrapping the CakeML compiler.

In particular, I contributed the following:
* Support for monadic translation of functions with parametric polymorphism.
* Permitting definition and translation of functions whose termination may depend on the monadic state.
* More powerful proof automation and a simpler user-interface.