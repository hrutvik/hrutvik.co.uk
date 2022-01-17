---
layout: page
title: Research
permalink: /research/
---

I study **programming languages** and **formal verification** via **interactive theorem-proving**: I consider mathematically rigorous specifications of programming languages, and try to prove interesting properties about them using machine-assisted reasoning.

My focus is [CakeML](https://cakeml.org): an open-source, ML-like programming language, verified compiler, and proof ecosystem.
The CakeML language, semantics, and compiler algorithm are all specified in higher-order logic (HOL), using the interactive theorem-prover [HOL4](https://hol-theorem-prover.org).
This allows both end-to-end verification of the compiler, and [bootstrapping](http://www.cse.chalmers.se/~myreen/cpp2021-bootstrap-myreen.pdf) within the logic.

***Project:*** *Building Verified Applications in CakeML*, funded by the [UK Research Institute in Verified Trustworthy Software Systems](https://vetss.org.uk/) (VeTSS).

<br>

**On this page:**
* **[Publications](#publications)**
* **[PureCake](#purecake)**
* **[Verifying Arm ISA models](#verifying-arm-isa-models)**
* **[Semantic type soundness for CakeML](#semantic-type-soundness-for-cakeml)**
* **[Other work](#other-work)**
  * **[Translation from higher-order logic to stateful CakeML](#translation-from-higher-order-logic-to-stateful-cakeml)**

<br>

## Publications

- **[Proof-Producing Synthesis of CakeML from Monadic HOL Functions](https://rdcu.be/cdUr7).**  
  Oskar Abrahamsson, Son Ho, ***Hrutvik Kanabar***, Ramana Kumar, Magnus O. Myreen, Michael Norrish, Yong Kiam Tan.  
  [Journal of Automated Reasoning (JAR)](https://link.springer.com/journal/10817), 2020, Springer.

<br><br>

## PureCake

### Higher-level programming languages
In recent years, the programming language community has seen an uptake of high-level programming languages which offer stronger static guarantees to the programmer.
Languages such as [Rust](https://www.rust-lang.org/), [Hack](https://hacklang.org/), and [Go](https://golang.org/) have received strong support from industry (Mozilla, Facebook, and Google respectively).
As such guarantees become stronger, it becomes harder to ensure they are enforced by the language ecosystems - the smallest bug can introduce unexpected issues in user code.


### Purity and laziness
These two particular features of interest are perhaps [best known](https://wiki.haskell.org/Why_Haskell_matters) due to [Haskell](https://www.haskell.org/).

*Purity* refers to a lack of side-effects (such as reading/writing to a set of global variables).
Side effects are difficult to reason about, so lack of purity leads to many bugs.
As a result Haskell largely eliminates side-effects - though fortunately users can still produce effectful computations using [monads](https://wiki.haskell.org/All_About_Monads).
Purity leads to *referential transparency*: the idea that any expression in a program can be replaced with its definition, without changing the behaviour of that program.
In other words, the behaviour of any given expression depends only on its inputs.

Referential transparency allows expressions to be evaluated in any order.
Haskell leverages this to be *non-strict* (or *lazy*): no expression is evaluated until it has to be.
This prevents unnecessary divergence in a program - only values that are needed will be computed.
This is sometimes viewed as another form of purity: according to some, termination is a side-effect!


### Our work
I am collaborating with several other CakeML developers to develop PureCake: a language which brings the end-to-end guarantees of CakeML to the pure, lazy, functional programming world.

**We are developing the following features for PureCake:**
- Haskell-like, indentation-sensitive syntax (using Parsing Expression Grammars).
- Language features similar to [GHC Core](https://www.stephendiehl.com/posts/ghc_03.html).
- Language semantics built on [interaction trees](https://dl.acm.org/doi/10.1145/3371119), to model FFI calls.
- Sound, [constraint-based](http://www.cs.uu.nl/research/techreps/repo/CS-2002/2002-031.pdf) type inference.
  Borrowing from Haskell, this will delineate effectful computations using a monad type (permitting state, exceptions, and FFI calls).
- Equational theory based on [Howe's method](https://www.cl.cam.ac.uk/~amp12/papers/howmho/howmho.pdf) and proved sound/complete with respect to contextual equivalence.
  This allows us to prove equalities between expressions, validating referential transparency.
- End-to-end verified, optimising compiler.
  PureCake compiles to CakeML, leveraging the existing CakeML compiler as a backend.
  We hope to illustrate how CakeML can be used as a common backend for verified compilation - in the same way that [LLVM](https://llvm.org/) is targeted by many languages.

<br><br>

## Verifying Arm ISA models

Several key proofs rely on formal models of instruction set architectures (ISAs) to provide a reference semantics.
For example, CakeML's powerful end-to-end correctness result relies on such a model for each of its compilation targets.
Another example is the [sel4 project](https://sel4.systems/), which has created a verified operating system microkernel, proving that source C code enforces isolation between system components and processes.
The project extends its guarantees down the the compiled binary using *translation validation*: sel4 is compiled using an off-the-shelf compiler, and automated SMT proves equivalent the semantics of the original C code and the compiled target code, according to the ISA model.


### L3

[L3](https://acjf3.github.io/l3/index.html) is an architecture specification language created by [Anthony Fox](https://acjf3.github.io/), and is state of the art in formalising ISA models - including those used in CakeML/seL4.
It can be thought of as a DSL for ISA specification: L3 provides features to streamline specification writing, and generates clean definitions and useful automation in the interactive theorem-provers Isabelle/HOL and HOL4 (as well as executable SML for testing).

The [canonical L3 Arm models](https://github.com/HOL-Theorem-Prover/HOL/tree/master/examples/l3-machine-code) are hand-written - though they are well-validated with thorough testing, there is still no formal link to Arm specifications.
They also selectively abstract over the ISA in the interest of streamlining theorem-proving.
We would like to advance the state of the art by using more complete models, derived systematically from Arm specifications.


### ASL and Sail

[ASL](https://alastairreid.github.io/specification_languages/) is the Arm-internal architecture specification language - it began as informal pseudocode for concise human-readable documentation, but has since become a well-specified language used extensively within Arm.
Arm architecture specifications are [now released](https://alastairreid.github.io/ARM-v8a-xml-release/) with machine-executable, ASL documentation, permitting faithful specification and testing.

The [Sail](https://www.cl.cam.ac.uk/~pes20/sail/) language ([REMS project](https://www.cl.cam.ac.uk/~pes20/rems/), University of Cambridge) is another architecture-specification language.
A key aim of the Sail project is to translate ASL to Sail automatically, allowing ASL specifications to be used with Sail's wider ecosystem.
In particular, Sail models can be translated to various backends: executable code for simulation in OCaml and C, and the interactive theorem-provers Coq, Isabelle/HOL, and HOL4.
These latter extractions allow us to reason about the Arm ISA formally in far more detail than ever before.


### Strengthening assurances in CakeML and sel4

Replacing the existing L3 Arm models used in CakeML and sel4 with their ASL-derived, Sail-translated versions would strengthen the results of the two projects greatly.
However, these ASL-derived models are extremely complex, and not well-suited to interactive proof.

Instead, we can prove that the L3-derived models simulate the ASL-derived ones, effectively using the L3 models as stepping-stones.
This links the two models formally and increases assurances in the two projects, but avoids the complexity of repeating arduous proofs over a more complex model.

<br><br>

## Semantic type soundness for CakeML

***I gave a talk on this work in Dec 2020 - [contact me](mailto:hk324@kent.ac.uk) if you would like to see a recording.***

As the CakeML project matures, my project aims to create practical techniques for writing useful, verified applications in CakeML.
I am particularly interested in improving performance in imperative compiler benchmarks, without compromising the guarantees provided by the CakeML ecosystem -- currently, we suffer as we cannot straightforwardly use array accesses which are not bounds-checked.
This is due to the formulation of our [compiler correctness result](#compiler-correctness-in-cakeml).


### Compiler correctness in CakeML

The CakeML compiler is proved to preserve the semantics of input source programs in output machine code, according to validated models of instruction set architectures.
***However***, our compiler correctness result requires the input source program to be well-formed - it must have a well-defined semantics (i.e. it does not get *stuck*, or cause a runtime type error).

Currently, this condition is enforced in one of three ways:
- Syntactic type-inference: we infer a type *iff* a program is typeable, and can appeal to a syntactic type soundness (progress + preservation) result.
- [Proof-producing translation from HOL to CakeML](https://cakeml.org/jfp14.pdf): we generate CakeML systematically from computable HOL functions, proving per translation that the resulting CakeML correctly models the (total) HOL function. This is the [key to bootstrapping the compiler](http://www.cse.chalmers.se/~myreen/cpp2021-bootstrap-myreen.pdf).
- [Characteristic formulae](https://cakeml.org/esop17.pdf): we generate verification conditions for a given program and use manual proof in a separation logic.

However, each of these has its own limitations:
- Syntactic typing in a type-sound language prevents e.g. use of array accesses which are not bounds-checked.
- Translation from HOL is limited to functions expressible in HOL only.
- Proof in a separation logic is difficult, even for relatively simple programs.

We would like a trade-off between these methods, so that we can combine the compositionality and ease-of-use of syntactic typing or translation from HOL, with the expressivity of proof in separation logic - but while avoiding the restrictions of the former and the effort of the latter.
We believe [semantic type soundness](#semantic-type-soundness-for-cakeml) holds the key.


### What is semantic type soundness?

My current aim is to produce a semantic type soundness result for CakeML.
This would permit reasoning about programs that are *safe to use* as if they have a certain type, but are not *syntactically* typeable.

Semantic type soundness is [well-studied](https://blog.sigplan.org/2019/10/17/what-type-soundness-theorem-do-you-really-want-to-prove/) (see [here](https://www.youtube.com/watch?v=8Xyk_dGcAwk) for a presentation), and requires construction of a unary, step-indexed logical relation which expresses "semantic typing".
Any notion of semantic typing must be proved *compatible* with syntactic typing: for every syntactic typing rule, we should be able to derive a semantic equivalent.
However, expressing a suitable logical relation in the simply-typed logic of HOL4 is not at all straightforward.

Ideally, our notion of semantic typing could integrate with the existing CakeML proof ecosystem in some way (in particular, with *[refinement invariants](https://cakeml.org/jfp14.pdf)* and *[characteristic formulae](https://cakeml.org/esop17.pdf)*).
This would permit the re-use of existing proofs in these frameworks to derive semantic typing results.


### Uses in CakeML

- **Fast, safe, imperative libraries.**  
  We can improve imperative compiler benchmarks by safely encapsulating inherently *unsafe* features (such as array accesses which are not bounds-checked).
  Semantic typing provides a verification condition, describing exactly what it means to be safely-encapsulated -- i.e. a user of the library can only observe safe behaviour as long as they write syntactically well-typed code.
  Critically, *compatibility* of semantic typing places the proof burden on the library writer only - we can compose their proof of semantic typing with type inference over the user's code, to produce an overall result of semantic typing.

- **Reasoning about type abstraction.**  
  Many modules hide their implementations using type abstraction, permitting module-writers to maintain internal invariants.
  Semantic typing is a well-known way of proving that such invariants are preserved.

  We aim to (re-)prove soundness for [Candle](https://cakeml.org/jarhol.pdf), a HOL theorem-proving kernel implemented in CakeML.
  Like all [LCF](https://en.wikipedia.org/wiki/Logic_for_Computable_Functions)-style kernels, Candle hides its theorem datatype in a module which exposes only primitive inference rules - soundness follows because only this module can construct theorems.

- **Language interoperability.**  
  CakeML can be targeted as a mature, verified compiler backend by any language aiming for end-to-end compiler verification (*cf.* LLVM IR for non-verified compilers).
  Such languages may have type systems incompatible with that of CakeML (e.g. dependent typing, linear types, etc.). However, in certain cases we may safely compose code compiled from these languages with code written directly in CakeML, by proving that the compilation to CakeML produces semantically well-typed code.

  One candidate for this approach is [PureCake](https://github.com/cakeml/pure): an in-development, call-by-need language (similar to the [Glasgow Haskell Compiler](https://www.haskell.org/ghc/) Core language) which will compile to CakeML.
  A more exotic possibility is verified extraction to CakeML from the [Coq](https://coq.inria.fr/) proof assistant - currently Coq can extract code to OCaml, with the insertion of unsafe casts.


## Other work

- **I placed second at the [POPL 2020 Student Research Competition](https://popl20.sigplan.org/track/POPL-2020-Student-Research-Competition) in Jan 2020.**
  This involved three rounds: an [extended abstract](/assets/pdf/popl20-src/VerifiedEfficientLibrariesForCakeML.pdf), a [poster](/assets/pdf/popl20-src/ShowingACakeMLProgramIsSafe-poster.pdf), and a [presentation](/assets/pdf/popl20-src/ShowingACakeMLProgramIsSafe-presentation.pdf).

- **I received a Palantir Prize for a highly commended [undergraduate dissertation](/assets/pdf/Hrutvik_Kanabar_dissertation.pdf) in 2018.**
  I implemented and verified a compiler optimsation for the CakeML compiler, supervised by
    [Magnus Myreen](http://www.cse.chalmers.se/~myreen/) (technical - CakeML),
    [Stephen Kell](https://www.cs.kent.ac.uk/people/staff/srk21/) (project planning and dissertation), and
    [Anthony Fox](https://acjf3.github.io/) (technical - HOL4).
  This is what led me to my current PhD work!


### Translation from higher-order logic to stateful CakeML

***This work has been [published](#publications).***

I worked with [Oskar Abrahamsson](https://www.chalmers.se/en/staff/Pages/oskar-abrahamsson.aspx) and other developers to improve CakeML's *[monadic translator](https://cakeml.org/ijcar18.pdf)*.
This machinery augments CakeML's [pure translator](https://cakeml.org/jfp14.pdf), translating HOL functions written in a state-and-exception monad to stateful CakeML.

In particular, I contributed the following:
- Support for monadic translation of functions which use parametric polymorphism.
- Permitting definition and translation of functions whose termination may depend on the monadic state.
- More powerful proof automation and a simpler user-interface.