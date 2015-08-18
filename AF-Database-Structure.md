## Overview

This section describes the logical structure of the AF database created by our code examples. This orientation will set the context of subsequent code-specific discussions in later sections.

The AF database contains four element levels:

```
1. Root
2. SubTree
3. Branch
4. Leaf
```

There is one root element and multiple elements at each of the lower levels. The root can contain multiple child SubTree elements. Each SubTree element can contain multiple child Branch elements, and each Branch element can contain multiple child Leaf elements.

## Leaf Elements

Leaf elements are created from element templates. There is a base Leaf element template. It contains the following attribute templates:

```
1. ID (static attribute)
2. SubTree (static attribute)
3. Branch (static attribute)
4. Status (PI Point DR)
5. Value (PI Point DR)
```

The `ID` attribute is a unique identifier for the element. The `SubTree` and `Branch` attributes indicate the SubTree and Branch element under which the Leaf element belongs.

The `Status` attribute indicates the status of the asset represented by the element, and the `Value` attribute represents a dynamic property of the asset (such as temperature).

There are two Leaf element templates deriving from the base Leaf element template, and each overrides the `Value` attribute template of the base. 

- The derived Random Leaf element template specifies `Value` as a randomized PI Point (such as CDT158). 
- The derived Sinusoid Leaf element template specifies `Value` as a sinusoidal PI Point (such as SINUSOID). 

These behaviors are set via the PI Point DR's ConfigString by setting location codes corresponding to specifications of the PI Random Interface. See Flat Hierarchy Builder for details.

Leaf elements are created from one of the derived Leaf element templates.

**Note:** One important constraint is that all Leaf elements under one Branch share the same derived Leaf element template.

## SubTree and Branch Elements

SubTree/Branch elements are created from SubTree/Branch element templates. Both SubTree and Branch element templates contain a `Rollup Sum` attribute template. `Rollup Sum` represents the rolled up sum of all Leaf `Value` attributes underneath the containing element. 

The Branch element template additionally contains a `Theshold` attribute template. `Threshold` is used in Calculation Engine and described later in that section.

## Naming Conventions

Leaf elements are named following the convention: 

```
Leaf_<Sin or Rand><0000000ID> 
```

`ID` is the value of the `ID` element attribute. Leading zeros are added until there are 8 digits in the name. Examples include Leaf_Rand00000051, Leaf_Sin00000101, and so forth.

SubTree and Branch elements are named following the convention:

```
<SubTree or Branch><0000000ID>
```

`ID` here is the unique identifier for the SubTree or Branch Element. Examples include SubTree00000003, Branch00000006, and so forth.

## Asset Structure

The database structure is slightly more detailed than described thus far, but we are almost done.

SubTree, Branch, and Leaf elements are grouped into **container elements**. These container elements are directly part of the AF database's root elements collection, as shown below.

The child elements of LeafElements are all of the individual Leaf elements. The child elements of BranchElements are all of the individual Branch elements. The child elements of HierarchyRoot are all of the individual SubTree elements. The container element for SubTree elements is called HierarchyRoot because this container element is the top-level element in the asset hierarchy.

A **strong reference** exists between each container element and its direct children.

A **weak reference** exists between Branch and Leaf elements, and also between SubTree and Branch elements.

By structuring the database using weak references, we can modify the relationships among elements independently of each element's existence, as the latter is maintained by the strong reference to the container.

Shown below is an example of the hierarchy tree expanded out for a sample AF database.


