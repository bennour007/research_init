# Tasks

The build, as a tree. `stage`: core · extension · experiment. `status`: todo · doing · done · blocked · stale. A task is ready when it is `todo` and every task in `after` is `done`. Columns and rules: [PROTOCOL §3](PROTOCOL.md#tasksmd-the-build).

| id | stage | implements | after | files | check | status |
|---|---|---|---|---|---|---|
