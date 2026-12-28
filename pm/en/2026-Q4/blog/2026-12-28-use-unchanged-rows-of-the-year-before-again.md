<!--
@license
Copyright (c) rljson

Use of this source code is governed by terms that can be
found in the LICENSE file in the root of this package.
-->

# Use unchanged rows of the year before again

## Motivation

- The car world serves as example data for stores and for syncing. It should
  hold the rows a careful writer would write.
- A model year with the same cars as the year before wrote a slice ids row
  that added and removed nothing. Layers without changes did the same.
- A year that removed no car carried an empty `remove`, which gives the row
  another hash than the same row without it.

## Strategy

- Write a row only when it changes something.
- Leave `remove` out when nothing is removed.
- Give the revisions the version of their successor as an optional column.

## Unchanged rows

- A model year with the same cars uses the slice ids row of the year before.
- A layer without changes on the same slice ids row is used again as well.
- The generator stays deterministic: the same configuration gives the same
  rows and hashes on every run.

## The revisions table

- `revisions` has the optional number column `version`.
- Stores that create this column themselves take the table definition of the
  world now; before, the two definitions did not match.

## Dependency updates

- `@rljson/rljson` refuses an empty `remove` and derived rows that change
  nothing. The generated world passes both checks.

## Result

- Worlds with unchanged years hold fewer rows.
- Their hashes differ from the ones generated before, and so do those of
  years that remove no car. Stored goldens have to be renewed.

## Open Points

- `predecessor` and `successor` of the revisions point to `catalogs` only,
  not to rows of any table.
