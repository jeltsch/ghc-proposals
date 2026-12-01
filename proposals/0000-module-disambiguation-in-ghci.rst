=============================
Module Disambiguation in GHCi
=============================

.. author:: Hannes Siebenhandel, Wolfgang Jeltsch
.. date-accepted:: […]
.. ticket-url:: […]
.. implemented:: […]
.. highlight:: haskell
.. header:: This proposal is discussed at `pull request #N.N. <https://github.com/ghc-proposals/ghc-proposals/pull/n-n>`_.
.. sectnum::
.. contents::


Modules can be referenced in GHCi commands by their names only. However,
module names can be ambiguous when using multiple home units. We propose
to allow users to amend module names in GHCi commands with unit IDs to
make unambigous module referencing always possible.


Motivation
----------

There are several GHCi commands that accept module names in their
argument lists. However, when using multiple home units, a module name
may not uniquely identify a module. As an example, take the following
session:

.. code-block:: none

    $ mkdir /tmp/ambiguous-modules
    $ cd /tmp/ambiguous-modules
    $ cabal init --non-interactive --libandexe --tests
    $ cabal repl --enable-multi-repl --enable-tests all
    ghci> :module + Main

This results in the following error message:

.. code-block:: none

    <interactive>: error: [GHCi-59019]
        Module name ‘Main’ is ambiguous
        - Main:ambiguous-modules-0.1.0.0-inplace-ambiguous-modules
        - Main:ambiguous-modules-0.1.0.0-inplace-ambiguous-modules-test

When modules with the same name come from different packages and the
task is to import one of them, ``import`` declarations using the
``PackageImports`` extension can be used also in GHCi. However, this
approach is of no help in situations like the above one, where the
modules in question come from different components of the *same*
package. It also fails when a command other than ``:module`` is to be
used. In these cases, GHCi provides no way to reference a module whose
name is ambiguous.

To solve this problem, users should be allowed to amend module names in
GHCi commands with disambiguating information. A straightforward
approach would be to permit the notation ``⟨Module_name⟩:⟨Unit_ID⟩`` in
place of ``⟨Module_name⟩``, a notation that GHCi already uses in output,
as can be seen from the above error message. Since unit IDs can be long
and may contain human-unfriendly information like hashes, more
convenient disambiguating information should be supported as well.


Proposed Change Specification
-----------------------------

[Specify the change in precise, comprehensive yet concise language.
Avoid words like "should" or "could". Strive for a complete definition.
Your specification may include,

* BNF grammar and semantics of any new syntactic constructs (Use the
  `Haskell 2010 Report
  <https://www.haskell.org/onlinereport/haskell2010/>`_ or GHC's
  ``alex``\- or ``happy``\-formatted files for the `lexer
  <https://gitlab.haskell.org/ghc/ghc/-/blob/master/compiler/GHC/Parser/Lexer.x>`_
  or `parser
  <https://gitlab.haskell.org/ghc/ghc/-/blob/master/compiler/GHC/Parser.y>`_
  for a good starting point.)
* the types and semantics of any new library interfaces
* how the proposed change interacts with existing language or compiler
  features, in case that is otherwise ambiguous

Think about how your proposed design accords with our `language design
principles <../principles.rst#2Language-design-principles>`_, and
articulate that alignment explicitly wherever possible.

Strive for *precision*. The ideal specification is described as a
modification of the `Haskell 2010 report
<https://www.haskell.org/definition/haskell2010.pdf>`_. Where that is
not possible (e.g. because the specification relates to a feature that
is not in the Haskell 2010 report), try to adhere its style and level of
detail. Think about corner cases. Write down general rules and
invariants.

Note, however, that this section should focus on a precise
*specification*; it need not (and should not) devote space to
*implementation* details -- the "Implementation Plan" section can be
used for that.

The specification can, and almost always should, be illustrated with
*examples* that illustrate corner cases. But it is not sufficient to
give a couple of examples and regard that as the specification! The
examples should illustrate and elucidate a clearly-articulated
specification that covers the general case.]


Proposed Library Change Specification
-------------------------------------

[Specify the changes to libraries in the GHC repository, especially
``base`` and others under the purview of the `Core Libraries Committee
<https://github.com/haskell/core-libraries-committee>`_.

Generally speaking, if your proposal adds new function or data types,
the place to do so is in the ``ghc-experimental`` package, whose API is
under the control of the GHC Steering Committee. After your proposal is
implemented, stable, and widely used, you (or anyone else) can
subsequently propose to move those types into ``base`` via a CLC
proposal.

Sometimes, however, your proposal necessarily changes something in
``base``, whose API is curated by the CLC. In that case, assuming your
proposal is accepted, at the point when it is implemented (by you or
anyone else), CLC approval will be needed for these changes, via a CLC
proposal made by the implementor. By signalling those changes now, at
the proposal stage, the CLC will be alerted and have an opportunity to
offer feedback, and agreement in principle.

See `GHC base libraries
<https://github.com/Ericson2314/tech-proposals/blob/ghc-base-libraries/proposals/accepted/051-ghc-base-libraries.rst?rgh-link-date=2023-07-09T17%3A01%3A15Z>`_
for some useful context.

Therefore, in this section:

* If your proposal makes any changes to the API of ``base`` (including
  its exports, types, semantics, and performance), please specify these
  changes in this section.

* If your proposal makes any change to the API of ``ghc-experimental``,
  please also specify these changes.

If you propose to change both, use subsections, so that the changes are
clearly distinguished. Similarly, if any other libraries are affected,
please lay it all out here.]


Examples
--------

[This section illustrates the specification through the use of examples
of the language change proposed. It is best to exemplify each point made
in the specification, though perhaps one example can cover several
points. Contrived examples are OK here. If the Motivation section
describes something that is hard to do without this proposal, this is a
good place to show how easy that thing is to do with the proposal.]


Effect and Interactions
-----------------------

[Your proposed change addresses the issues raised in the motivation.
Explain how.

Also, discuss possibly contentious interactions with existing language
or compiler features. Complete this section with potential interactions
raised during the PR discussion.]


Costs and Drawbacks
-------------------

[Give an estimate on development and maintenance costs. List how this
affects learnability of the language for novice users. Define and list
any remaining drawbacks that cannot be resolved.]


Backward Compatibility
----------------------

[How well does your proposal meet the stability principles described in
our `GHC stability principles
<../principles.rst#3GHC-stability-principles>`_ document?

Will your proposed change cause any existing programs to change
behaviour or stop working? Assess the expected impact on existing code
on the following scale:

0. No breakage
1. Breakage only in extremely rare cases (e.g. for
   specifically-constructed examples, but probably no packages published
   in the Hackage package repository)
2. Breakage in rare cases (e.g. a few Hackage packages may break, but
   probably no packages included in recent Stackage package sets)
3. Breakage in uncommon cases (e.g. a few Stackage packages may break)
4. Breakage in common cases

(For the purposes of this assessment, GHC emitting new warnings is not
considered to be a breaking change, i.e. packages are assumed not to use
``-Werror``.  Changing a warning into an error is considered a breaking
change.)

Explain why the benefits of the change outweigh the costs of breakage.
Describe the migration path. Consider specifying a compatibility warning
for one or more compiler releases before the change is fully
implemented. Give examples of error messages that will be reported for
previously-working code; do they make it easy for users to understand
what needs to change and why?

When the proposal is implemented, the implementers and/or GHC
maintainers should test that the actual backwards compatibility impact
of the implementation is no greater than the expected impact. If not,
the proposal should be revised and the steering committee approve the
change.]


Alternatives
------------

[List alternative designs to your proposed change. Both existing
workarounds, or alternative choices for the changes. Explain the reasons
for choosing the proposed change over these alternative:
*e.g.* they can be cheaper but insufficient, or better but too
 expensive. Or something else.

The PR discussion often raises other potential designs, and they should
be added to this section. Similarly, if the proposed change
specification changes significantly, the old one should be listed in
this section.]


Unresolved Questions
--------------------

[Explicitly list any remaining issues that remain in the conceptual
design and specification. Be upfront and trust that the community will
help. Please do not list *implementation* issues.

Hopefully this section will be empty by the time the proposal is brought
to the steering committee.]


Implementation Plan
-------------------

[(Optional) If accepted who will implement the change? Which other
resources and prerequisites are required for implementation?]


Endorsements
-------------

[(Optional) This section provides an opportunity for any third parties
to express their support for the proposal, and to say why they would
like to see it adopted. It is not mandatory for have any endorsements at
all, but the more substantial the proposal is, the more desirable it is
to offer evidence that there is significant demand from the community.
This section is one way to provide such evidence.]


Acknowledgments
---------------

[(Optional) This section provides an opportunity to say thanks to third
parties for their contributions to the proposal.]
