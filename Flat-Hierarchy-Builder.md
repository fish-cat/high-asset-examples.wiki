## Overview

This section describes the logic of the Flat Hierarchy Builder example and demonstrates several recommended AF SDK usage patterns, such as:

- Performing bulk checkins
- Synchronizing writes to an element collection
- Multithreading where possible
- Minimizing checkouts

Flat Hierarchy Builder performs the following operations:

1. **Read configuration.**
2. **Bootstrap AF database.** Create an AF database, element templates, and a container element to hold the Leaf elements.
3. **Construct Leaf elements.** Create the elements and sets their attribute values.
4. **Create PI Points.** Use the attribute template configuration of PI Point Data References to set point attributes.

The following sections describes these steps in more detail.

## 1. Read Configuration

The configuration is stored in app.config. The configuration options are:

- AF Server name
- AF Database name
- PI Data Archive name
- Total SubTree elements
- Branch elements per SubTree
- Leaf elements per Branch
- Number of elements per database checkin
- Max degrees of parallelism (for multi-threading support)

The following static classes store the configuration settings.

- AFContext
- TreeConfig
- BuilderConfig

## 2. Bootstrap AF database.

The following AF objects are created.

- AF database
- AF enumeration set
- AF element templates
- AF attribute templates
- Container element to hold Leaf elements

### AF database

If the AF database already exists, the user is prompted if the database should be overwritten.

### AF enumeration set

An enumeration set is created based on the default Modes digital state set on the PI Data Archive, which is used by the default CDM158 from the PI Random Interface. The `Status` attribute of Leaf elements uses this enumeration set and behaves similar to CDM158.

### AF element and attribute templates

The AF element templates created are:

- SubTree
- Branch
- Base Leaf
- Derived Leaf (Random)
- Derived Leaf (Sinusoid)

##### SubTree and Branch element templates

The SubTree element template contains one attribute template `Rollup Sum` representing the rolled up sums of Leaf `Value` attributes.

The Branch element template contains two attribute templates: a `Rollup Sum` and a `Threshold`. The latter is used in Calculation Engine and described in that section.

##### Base Leaf element template

The base Leaf element template contains the following attribute templates:

- ID (static attribute)
- SubTree (static attribute)
- Branch (static attribute)
- Status (PI Point DR)
- Value (PI Point DR)

`ID` is an integer representing a unique identifier for the Leaf element. `SubTree` and `Branch` are integer types representing the SubTree and Branch under which the Leaf element belongs. `Status` is an enumeration type and its PI Point DR is configured to mimic the behavior of CDM158. The template ConfigString is:

```
\\SERVER\HighAsset_%Element%_Mode;ptclassname=classic;pointtype=digital;digitalset=modes;pointsource=R;location1=0;location4=3;location5=1
```

`Value` is a numeric type representing a dynamic attribute of the element.

##### Derived Leaf element templates

The derived **Random** Leaf element overrides the `Value` attribute of its base template. This attribute is configured as a PI Point DR belonging to the Random class of PI Points under the PI Random Interface (such as the default point CDT158). The template ConfigString is:

```
\\SERVER\HighAsset_%Element%_Random;ptclassname=classic;pointtype=float32;pointsource=R;location1=0;location4=3;location5=1
```

The derived **Sinusoid** Leaf element overrides the `Value` attribute of its base template. This attribute is configured as a PI Point DR belonging to the Sinusoid class of PI Points under the PI Random Interface (such as the default point SINUSOID). The template ConfigString is:

```
\\SERVER\HighAsset_%Element%_Sinusoid;ptclassname=classic;pointtype=float32;pointsource=R;location1=0;location4=3;location5=0
```

Other than the PI Point name, the difference between the ConfigStrings above between Random and Sinusoid templates is the `location5` code: 1 for Random and 0 for Sinusoid.

### Container element

Finally, a container element called `LeafElements` is created in the databases root elements collection. All of the additions above are checked in before proceeding.

## Construct Leaf elements

We adopt a multi-threaded strategy for creating elements, but ensure that locks are used when adding to the Leaf element collection. 

We initialize a `Parallel.For` loop from `i = 1 to No. Leaf elements`, where `i` is the value of the Leaf's `ID` attribute. We constrain the degrees of parallelism using the `MaxDegreeOfParallelism`. 

Given the Leaf ID, we calculate the corresponding SubTree and Branch ID's using `GetID()`. We assign these ID's in "sequential order". For instance, if we had 10 SubTrees, 10 Branches per SubTree, and 10 Leaves per Branch, then the Leaf element with Leaf ID 524 would reside under SubTree with ID 5 and Branch with ID 2. These assignments can be made concurrently on different threads.

From the Leaf ID, we also construct the element name and determine the appropriate element template (Random or Sinusoid) via `GetElementCreationInfo()`. To decide between Random or Sinusoid, we again simply assign them by sequential order. Ordering the Branches by ascending Branch ID, the first Branch will contain only Sinusoid element templates, the second will contain Random, the third Sinusoid, and so forth. `Leaf ID = 1` belongs to the first branch, `Leaf ID = No. Leaves per Branch + 1` belongs to the second, etc. This assignment is made on multiple threads since only knowledge of the Leaf ID is needed to determine the template assignment.

