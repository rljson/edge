# Changelog

## [Unreleased]

### A version column on the revisions

- The table `revisions` of the car world has the optional number column
  `version`, the version of the successor. Stores that create the column
  themselves now take the table definition of the world.

### No empty remove on slice ids

- A model year that removes no car writes its slice ids row without
  `remove`, as its layers do already. Before, the row carried
  `remove: []`, which gives another hash than the same row without the
  key.
