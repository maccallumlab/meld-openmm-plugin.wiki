# MELD OpenMM Plugin

This plugin is primarily intended to support [MELD](https://github.com/maccallumlab/meld), which is a tool for integrative structural biology. However, it is possible to use the restraints provided in this plugin without using the full MELD package.

The full MELD package and the restraints in this plugin are described more fully [in this paper](http://www.pnas.org/content/early/2015/05/14/1506788112.abstract).

## Basic Concepts

The restraints in this plugin depend on three basic concepts:

1. Restraints: these couple an energy term to geometric features of the structures, e.g. distances between atom pairs.
2. Groups: these combine multiple restraints into a single collective restraint. Only a user-specified number of restraints within each group will be enforced, while the remainder are ignored (see below).
3. Collections: these are similar to groups, except that collections aggregate together multiple groups into a single collective energy term (see below).

Each restraint must belong to exactly one group. Each group must belong to exactly one collection.

## Restraints

MELD features a variety of different restraint types, including harmonic distance restraints, spline-based distance restraints, hyperbolic distance restraints, harmonic torsion restraints, and spline-based phi/psi torsion pair restraints.

Each restraint requires the specification of the atoms involved and a variety of parameters that describe how the energy varies with the geometry.

All of the methods that create restraints will return the *restraint index*, which is later used to combine restraints into groups.

## Groups

Groups serve to combine restraints into multi-body collective restraints. The key feature of a group is that only a user selectable number, $n_active$ of restraints within the group are *active*. Only the active restraints contribute their forces and energies to the system. 