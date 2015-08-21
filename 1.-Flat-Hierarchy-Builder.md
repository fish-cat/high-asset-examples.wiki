## Overview

This section describes the logic of the Flat Hierarchy Builder example and demonstrates several recommended AF SDK usage patterns, such as:

- Performing bulk checkins
- Synchronizing writes to an element collection
- Multi-threading where possible
- Minimizing checkouts

Flat Hierarchy Builder performs the following operations:

1. **Read configuration.** This is stored in app.config.
2. **Setup AF database.** Create an AF database, element templates, and a container element to hold the Leaf elements.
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

## 2. Setup AF database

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
- Mode (PI Point DR)
- Value (PI Point DR)

`ID` is an integer representing a unique identifier for the Leaf element. `SubTree` and `Branch` are integer types representing the SubTree and Branch under which the Leaf element belongs. `Mode` is an enumeration type and its PI Point DR is configured to mimic the behavior of CDM158. The template ConfigString is:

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

## 3. Construct Leaf elements

We adopt a multi-threaded strategy for creating elements, but ensure that locks are used when adding to the Leaf element collection. 

We initialize a `Parallel.For` loop from `i = 1 to No. Leaf elements`, where `i` is the value of the Leaf's `ID` attribute. We constrain the degrees of parallelism using the `MaxDegreeOfParallelism`. 

Given the Leaf ID, we calculate the corresponding SubTree and Branch ID's using `GetID()`. We assign these ID's in "sequential order". For instance, if we had 10 SubTrees, 10 Branches per SubTree, and 10 Leaves per Branch, then the Leaf element with Leaf ID 524 would reside under SubTree with ID 5 and Branch with ID 2. These assignments can be made concurrently on different threads.

From the Leaf ID, we also construct the element name and determine the appropriate element template (Random or Sinusoid) via `GetElementCreationInfo()`. To decide between Random or Sinusoid, we again simply assign them by sequential order. Ordering the Branches by ascending Branch ID, the first Branch will contain only Sinusoid element templates, the second will contain Random, the third Sinusoid, and alternating so forth. `Leaf ID = 1` belongs to the first branch, `Leaf ID = No. Leaves per Branch + 1` belongs to the second, etc. This assignment is made on multiple threads since only knowledge of the Leaf ID is needed to determine the template assignment.

Now, we have the information needed to create our element. First, we acquire a lock `AFContext.DbLock`. Next, we add a Leaf element to the `LeafElements` elements collection, passing in the element name and template.  Concurrent writes to an element collection are not thread-safe and hence, a lock is used. Next, we set the value of static attributes `ID`, `SubTree`, and `Branch`. We increase a `counter` variable that keeps track of the number of pending element checkins. Once we reach a limit `NumPerCheckIn`, we check in the changes. The database lock is released afterward.

**Important:** We are using [`AFCheckedOutMode.ObjectsCheckedOutThisSession`](https://techsupport.osisoft.com/Documentation/PI-AF-SDK/html/T_OSIsoft_AF_AFCheckedOutMode.htm). This is because our multi-threading pattern allows one thread to check in elements on another thread's behalf.

Next, the ConfigStrings for the `Mode` and `Value` are updated. Specifically, we set the `location2` attribute in the PI Point DR configuration. We choose random values for `location2`. For `Mode` and random-type `Value` attributes, `location2` sets a scaling factor that limits the value change size. For sinusoid-type `Value` attributes, it sets the number of cycles per day for the sine wave.

**Important:** To set the actual ConfigString, we use [`AFAttribute.SetConfigStrings()`](https://techsupport.osisoft.com/Documentation/PI-AF-SDK/html/M_OSIsoft_AF_Asset_AFAttribute_SetConfigStrings.htm), which does not require a checkout and checkin of the parent element. This improves performance because we are not at risk of checking out an element that had just been previously checked in under the database lock.

## 4. Create PI Points

At this point, we have PI Point DR's with a ConfigString of the following form:

```
\\SERVER\HighAsset_%Element%_<Random|Sinusoid>;ptattribute1=value1;ptattribute2=value2 ...
```

In general, we could have other substitution parameters other than %Element%.

To create PI Points using this ConfigString template, we would normally call one of the [AFDataReference.CreateConfig()](https://techsupport.osisoft.com/Documentation/PI-AF-SDK/html/Overload_OSIsoft_AF_Asset_AFDataReference_CreateConfig.htm) overloads. However, this method is inefficient for our use case because it will check out and in each AF element one at a time. For a high asset count AF database, this will be inefficient.

Therefore, we will write a custom implementation of `CreateConfig()` that resolves the substitution parameters, creates the PI Points, and updates the ConfigString by stripping off the semi-colon separated key-value pairs - all without performing check outs and check ins.

Furthermore, we can parallelize this process, splitting the input elements collection into chunks of size `BuilderConf.PointsChunkSize` and operating on each chunk concurrently if possible.

For each chunk, we call `ElementCreator.CreateorUpdatePIPointDataReference()`, which is our custom implementation of AF SDK's `CreateConfig()`. Let's take a closer look at this method.


