### Overview

This section describes the logical structure of the AF database (HighAssetDB) created by our code examples. This orientation will set the context of subsequent code-specific discussions in later sections.

HighAssetDB contains four levels:

1. Root
2. SubTree
3. Branch
4. Leaf

There is one root element and multiple elements at each of the lower levels. The root can contain multiple child SubTree elements. Each SubTree element can contain multiple child Branch elements, and each Branch element can contain multiple child Leaf elements.

### Leaf

Leaf elements are created from element templates. There is a base leaf element template. It contains the following attribute templates:

1. ID (static attribute)
2. SubTree (static attribute)
3. Branch (static attribute)
4. Status (PI Point DR)
5. Value (PI Point DR)

The `ID` attribute is a unique identifier for the element. The `SubTree` and `Branch` attributes indicate the SubTree and Branch element under which the Leaf element belongs.

The `Status` attribute indicates the status of the asset represented by the element, and the `Value` attribute represents a dynamic property of the asset (such as temperature).

There are two Leaf element templates deriving from the base Leaf element template, and each overrides the `Value` attribute template of the base. 

- The derived Random Leaf element template specifies `Value` as a randomized PI Point (such as CDT158). 
- The derived Sinusoid Leaf element template specifies `Value` as a sinusoidal PI Point (such as SINUSOID). 

These behaviors are set via the PI Point DR's ConfigString by setting location codes corresponding to specifications of the PI Random Interface. See Flat Hierarchy Builder for details.

Leaf elements are created from one of the derived Leaf element templates.

One important constraint is that all Leaf elements under one Branch share the same derived Leaf element template. 

### SubTree and Branch

SubTree/Branch elements are created from SubTree/Branch element templates. Each SubTree/Branch element template contains two attribute templates:

1. Rollup Sum (PI Point DR)
2. Threshold (static attribute)

`Rollup Sum` represents the rolled up sum of all Leaf `Value` attributes underneath the containing element. `Threshold` is used in Calculation Engine and described later in that section.