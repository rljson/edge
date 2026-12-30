# Changelog

## [Unreleased]

### The definition of the revisions comes from rljson

- The table `revisions` takes `createRevisionsTableCfg()` of
  `@rljson/rljson`: it is root and head instead of shared, and
  `predecessor` and `successor` no longer declare a reference to
  `catalogs`. `revisionsTableCfg()` is gone. The rows and their hashes are
  unchanged.

### Unchanged rows are used again

- A model year with the same cars as the year before uses its slice ids row
  again, and every layer without changes too. Before, it wrote rows with a
  `base` that added and removed nothing.

### A version column on the revisions

- The table `revisions` of the car world has the optional number column
  `version`, the version of the successor. Stores that create the column
  themselves now take the table definition of the world.

### No empty remove on slice ids

- A model year that removes no car writes its slice ids row without
  `remove`, as its layers do already. Before, the row carried
  `remove: []`, which gives another hash than the same row without the
  key.
