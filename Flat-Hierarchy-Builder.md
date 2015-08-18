## Overview

This section describes the logic of the Flat Hierarchy Builder example and demonstrates several recommended AF SDK usage patterns, such as:

- Performing bulk checkins
- Synchronizing writes to an element collection
- Multithreading where possible
- Minimizing checkouts

Flat Hierarchy Builder performs the following operations:

1. **Read configuration.**
2. **Bootstrap AF database.** Create an AF database, element templates, and a container element to hold the Leaf elements.
3. **Construct Leaf elements.** Creates the elements and sets their attribute values.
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