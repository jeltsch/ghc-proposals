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
approach would be to permit the notation *module_name*\ ``:``\ *unit_ID*
in place of *module_name*, a notation that GHCi already uses in output,
as can be seen from the above error message. Since unit IDs can be long
and may contain human-unfriendly information like hashes, more
convenient disambiguating information should be supported as well.


Proposed Change Specification
-----------------------------

We propose to allow to (optionally) amend any module name in a GHCi
command with information about the desired unit to disambiguate. We want
two options:

Unit ID
    This is a GHC thing and always fully specifies the unit. The
    downside is that it is typically long and often not human friendly;
    in particular, it typically contains unit hashes for external units.
    The annotations of ``Main`` in the error message shown in the
    previous section are examples of unit IDs.

Unit specifier
    This is a new concept, which we propose to add support for. A unit
    specifier [no, the specifier can be a prefix of what we describe
    here] denotes a list of information about the unit in question, like
    its package name or the component within a package. While the
    complete list is intended to specify the unit fully, a user may also
    use any non-empty prefix of this list to specify the unit if it is
    uniquely determined by that. There can be an arbitrary number of
    unit specifiers per unit, which includes the possibility of having
    none of them. [maybe use terms “unit specifier” and “full unit
    specifier”] [use the term “fields”; it’s used in the grammar]

|  *module_reference*
|    ⟶ *module_name*\ [``:``\ *unit_reference*\ ]
|  *unit_reference*
|    ⟶ *unit_ID*  |  *unit_specifier*
|  *unit_specifier*
|    ⟶ *unit_specifier_field*\ (``:``\ *unit_specifier_field*\ )\*
|  *unit_specifier_field*
|    ⟶ ⟨a sequence of printable, non-whitespace characters⟩

[also here confused terminology] To make use of unit specifiers, GHCi
must be told what unit specifiers can be used for what unit. This is
done via arguments of the `ghci` invocation. When Cabal invokes GHCi, it
provides the following two specifiers:

* *package_name*\ ``:``\ *component_type*\ ``:``\ *component_name*

* *package_name*\ ``-``\ *version*\ ``:``\ *component_type*\ ``:``\ *component_name*

Note that this is entirely “Cabal’s choice”. From the point of GHC, it
is completely irrelevant [agnostic] what the unit specifiers constitute.
This is to maintain a clear separation between package management
(Cabal) and compilation (GHC) by preventing GHC having to deal with
Cabal concepts.

Version not as separate field means that hyphen is used between package
name and version and that version can be left out without dropping also
the component type and component name.

Cabal-set unit specifiers subsume all the following common specification
thingies:

=======================================   =================================   ============================
Unit specification form                   Usable for ``-package`` arguments   Usable for ``cabal`` targets
=======================================   =================================   ============================
*package_name*                            ✓                                   ✓
*package_name*\ ``-``\ *version*          ✓                                   ✗
*package_name*\ ``:``\ *component_type*   ✗                                   ✓
=======================================   =================================   ============================


Examples
--------

[It is best to exemplify each point made in the specification, though
perhaps one example can cover several points.]

[choose preferably things that would be impossible to achieve without
this proposal]

[GHCi command invokations]

    [unit IDs]

    [unit specifiers; also selectively including and excluding versions]


Effect and Interactions
-----------------------

[Your proposed change addresses the issues raised in the motivation.
Explain how.

Also, discuss possibly contentious interactions with existing language
or compiler features. Complete this section with potential interactions
raised during the PR discussion.]

[needs changes to Cabal (the second step)]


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

[mention Cabal syntax (and say why it would not be sufficient)]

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

[perhaps two steps: (1) syntax that uses unit IDs; (2) syntax that uses
unit specifiers]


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
