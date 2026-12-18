# `@Orchard`

What an `@Agent` working at the `@Orchard` `@Folder - Root` follows. `AGENTS.md` sends it here.

## Where You Are
The name of this folder is the name of the `@Orchard`. Read `<Name>.mdai` for what the applications here can count on and `<Name> Charter.mdai`, when present, for what this computer is for. Use that purpose when suggesting what to install, start or run.

The `@Grove` at `Attributes/Heirloom Grove/` serves this `@Orchard`. Each application planted or cloned for work belongs directly under `Subconcepts/Grove/Instances/`, even a working copy of the same application that serves the `@Orchard`.
The `@Heirloom` and each `@Grove` are repositories of their own, which the git of the `@Orchard` ignores.

## What Each Folder Is For
The `@Heirloom` is the copy of the originals that `@The User` holds. It is left as cloned, and no work is made in it.
It still has a job: it serves the `@Orchard`. Its site is the one page that lists each `@Grove`, and each `@Workflow` that acts on the whole `@Orchard` runs from inside it.

Work is made in a `@Grove`. Each `@Grove` opens as its own editor window, and `@AI Chat` opened there works in that `@Grove`.

## Naming This Computer
On a fresh clone, offer to keep `CoGrove Orchard` or use a name of the user's choice. A name they already chose for the folder is their answer. Settle the name before installing anything inside it.

Keep the folder name, the stems and first headings of the Spec and its Facets, and the links in `README.md` together. For example, `Workshop Orchard/` holds `Workshop Orchard.mdai` and optionally `Workshop Orchard Charter.mdai`. Keep the body of each file. Leave the operating system's hostname alone.

If the Charter describes the computer the clone came from, ask what this computer is for before relying on that purpose. One sentence under Framing is enough. The user may leave the Charter empty or omit it.

## Where to Start
Take the first of these that holds, and stop there until it is done.

### There Is No `@Heirloom`
`Attributes/Heirloom Grove/` is missing. `README.md` has the clone.

### The `@Heirloom` Is Not Installed
`pycli` is not found, or `Attributes/Heirloom Grove/` holds no `.venv`.
Find `Install a Grove Skill.mdai` under `Attributes/Heirloom Grove/` by its filename, and follow it from inside `Attributes/Heirloom Grove/`.

### The `@Heirloom` Is Not Set Up
Its `@Start a Session` carries a warning, or its page does not open.
`@Set Up a Grove`, run from inside `Attributes/Heirloom Grove/`, settles where this machine's `@Orchard` is served and brings up the page that lists each `@Grove` in it.

### There Is No `@Grove`
`Subconcepts/Grove/Instances/` holds no `@Grove` of `@The User`'s own.
`@Create a Grove`, run from inside `Attributes/Heirloom Grove/`, talks through what the `@Grove` is for, plants it in `Subconcepts/Grove/Instances/`, and writes its README.
`@The User` then opens the new `@Grove` as its own editor window, and asks there for `@Install a Grove`, then `@Set Up a Grove`.

### There Is a `@Grove`
Work on an application belongs in its own folder under `Subconcepts/Grove/Instances/`.
Ask which `@Grove` `@The User` means where more than one could be meant. Then read the `AGENTS.md` of that `@Grove`, and run each `@Workflow` it names from inside it.

## Running a `@Workflow`
`pycli` finds a `@Grove` from the current directory, and does not run at the `@Orchard` `@Folder - Root`.
For the `@Heirloom` or a `@Grove`, read its own `AGENTS.md` first, and run each `@Workflow` it names from inside that folder.

## Committing
Commit your own writes, unasked.

Here at the root, commit with raw `git`.
`git add -- <paths>`, then `git commit -m "<message>" -- <paths>`, your own paths only.
Then offer `@The User` the push right away. A change here is rare, and they will not think to ask.
`git checkout`, `git switch` and `git reset --hard` are forbidden.

A change inside a `@Grove` is committed from inside that `@Grove`, according to its own `AGENTS.md`. Nothing is changed inside `Attributes/Heirloom Grove/`, so nothing is committed there.
