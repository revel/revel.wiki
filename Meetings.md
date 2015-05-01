Planned and past meetings and their notes are collected here.

- [[2015-01-03|Meetings 2015-01-03]]
- [[2014-04-24|Meetings 2014-04-24]]
- [[2015-04-16|Meetings 2015-04-16]]

## Next Meeting

### Proposed Date
- TBD

### Agenda

- Modules
  - Separation of runtime & compile time configs ([#924 (comment)](https://github.com/revel/revel/issues/924#issuecomment-93038026))
  - Modules and dependency managers ([#923 (comment)](https://github.com/revel/revel/issues/923#issuecomment-94721730)): `godep save ./app/tmp` copies all .go files but ignores `routes`, `conf`, `public` that's why it's impossible to use it with modules. If we had `main` package at the root directory we wouldn't have this problem as `godep save ./` would copy all subdirectories.
- Use of dependency managers
  - [`godep`](https://github.com/tools/godep) - problem with modules that's described above.
  - [`vendor`](https://github.com/kardianos/vendor) - problem with generated files. They include external imports thus after you call `vendor init` those files are regenerated. The solution is to use only local dependencies in generated files.
- TBD