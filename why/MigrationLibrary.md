## Migration library - 2023-03-13

**Chosen tool:** [postgrator](https://github.com/rickbergfalk/postgrator) via
[postgrator-cli](https://github.com/MattiLehtinen/postgrator-cli) tool.

When I started looking for a migration tool I had some desires in mind.

- The first one was a **strong requirement**, I wanted to write migrations in
**plain SQL**. I've used [Knexjs](https://knexjs.org/) in the past, and most
of the time I was talking to the database with the `.raw()` method cause I
find it's stupid to create a
[DSL](https://en.wikipedia.org/wiki/Domain-specific_language) (maybe I'm
stretching the concept) for SQL in Javascript.

- The second one was optional: I wanted to do **forward-only** migrations. I
didn't mind the tool giving me the option to do rollbacks, fortunately
`postgrator` has them, but I didn't want to be forced to write rollbacks.

- Finally, I believe having asynchronicity when setting the database is a rare
requirement. Database structure is created at the beginning and from static
files most of the time.

`postgrator` fills my main requirement and doesn't annoy me regarding my other
desires.

So I started looking for libraries, and since I was already evaluating which
library to use to connect to the database, I used them as a source of
information to look for a migration library/tool.

From [Slonik](https://github.com/gajus/slonik/) README I got these suggestions:

- [FlyWay](https://flywaydb.org/)
- [node-pg-migrate](https://github.com/salsita/node-pg-migrate)
- [@slonik/migrator](https://www.npmjs.com/package/@slonik/migrator)

From [porsager/postgres](https://github.com/porsager/postgres) README I got
different ones:

- [porsager/postgres-shift](https://github.com/porsager/postgres-shift)
- [lukeed/ley](https://github.com/lukeed/ley)
- [JAForbes/pgmg](https://github.com/JAForbes/pgmg)

### Analysis

This is not a full comparison of features, just the things I noticed or the
ones I care about.

- **FlyWay**
  PRO: versioned database, CI/CD aware
  CON: while there's a free community version, the paid version has a very
  high cost. Required JVM to run.

- **node-pg-migrate**
  PRO: npms.io score 73, the biggest, 1.1k stars on github, also the biggest
  of the remaining five. So the PRO is it was well maintained and popular.
  CON: found a little bit convoluted its usage, but the main deterrent was
  that you have to define the tables with a specific Javascript DSL for SQL
  (the one thing I was trying to avoid)

  Even when this one wasn't conforming with my main requisite, it was almost
  selected as the other choices weren't good enough. It was when I was left
  with this one as default choice, when I decided to expand my search to the
  whole internet and found `postgrator`.

- **@slonik/migrator**
  PRO: runs plain SQL
  CON: is not a CLI tool, requires `Slonik` library, found a PR with breaking
  changes from 8 months ago, so pretty badly maintained.

- **postgres-shift**
  PRO: forward-only
  CON: tied to `porsager/postgres` library, zero docs: the README even points
  to something on `porsager/postgres` repo, but it's old and gives a 404. Also
  there was a single issue lingering for 3 months ago which just asked if the
  tool was maintained.

- **lukeed/ley**
  CON: says "WIP" in the README, untouched for nearly six months when I
  checked it, requires specific numbering for your migration files and I like
  to use a `YYYYMMDD` pattern for them.

- **JAForbes/pgmg**
  PRO: forward-only
  CON: requires to write the migration in Javascript, even though you write
  SQL inside a template literal

