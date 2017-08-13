## Why?

Because the entire project description is encoded in a single, readable, file, we have the following advantages:

 * **Portable**: not dependent on a project management tool, the specification is open and easy to add new tools.
 * **Versioned**: keep in version control and you get the history of the project's evolution.
 * **Hacker friendly**: programmers can edit the file to update progress and refine planning anytime.
 * **Best practice for Software project management**: we like to keep our configurations in the same repository, but never the management of the project itself - why not?

## Examples

### Example 1: Business Strategy

Master plan can be used not only for software projects, but anything that needs planning and execution, like a business strategy execution plan.

#### master.plan file

```c
// master.plan
/**
 * This project is a business plan, which vision is state in
 * the "root" project - which is run a successful tech-based
 * business in a certain market.
 */
title(root) = "business";
description(root) = "can we run a successful business";
owner(root) = "CEO";

root = x + p;

// -------

title(x) = "build technology";
description(x) = "can we build the technology ourselves";

x = h * b;

title(h) = "hire";
description(h) = "can we attract and retain talent";
cost(h) = 20;
owner(h) = "HR";

title(b) = "build";
description(b) = "our technology can be built and scale";

b = phase1 -> phase2 -> phase3;

title(phase1) = "validate prototype";
trust(phase1) = 70%;
progress(phase1) = 100%;
owner(phase1) = "engineering";

title(phase2) = "launch in small market";
trust(phase2) = 50%;
progress(phase2) = 32%;
owner(phase2) = "engineering";

title(phase3) = "scale nationwide";
trust(phase3) = 20%;
owner(phase3) = "engineering";

// Another way to get technology is to parner,
// instead of building it:

title(p) = "tech partner";
description(p) = "secure a tech partnership";

p = (approvalProcess -> sa) + (approvalProcess -> sb);

title(sa) = "supplier A"; trust(sa) = 90%; cost(sa) = 10;
url(sa) = "www.supplier.a.com";
owner(sa) = "partnerships";

title(sb) = "supplier B"; trust(sb) = 60%; cost(sb) = 5;
url(sb) = "www.supplier.b.com";
owner(sb) = "partnerships";

/*
 * Approval process is a sub-project we have to go once
 * regardless of which partnership, will "open the way"
 */
approvalProcess = legal -> budget -> executive;
title(approvalProcess) = "approval process";
```

#### Output

```console
master-plan master.plan -o output.png -w 2000 -c
```


[[[https://github.com/rodrigosetti/master-plan/blob/master/examples/example1.png|alt=example 1 output]]
](https://github.com/rodrigosetti/master-plan/blob/master/examples/example1.png)

Please note that:

 * The costs, trusts and progress are inferred to top level projects.
 * The projects and sub-projects are automatically prioritized the optimum order to minimize expected cost: from top to down.

