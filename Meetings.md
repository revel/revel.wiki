Planned and past meetings and their notes are collected here.

- [[2016-06-23|Meetings 2016-06-23]]
- [[2016-06-09|Meetings 2016-06-09]]
- [[2015-04-16|Meetings 2015-04-16]]
- [[2015-01-03|Meetings 2015-01-03]]
- [[2014-04-24|Meetings 2014-04-24]]

## Next Meeting

### Proposed Date
- Thursday, June 16th @ 9pm PST

### Agenda

- Modules
  - Separation of runtime & compile time configs ([#924 (comment)](https://github.com/revel/revel/issues/924#issuecomment-93038026))
  - Modules and dependency managers ([#923 (comment)](https://github.com/revel/revel/issues/923#issuecomment-94721730)): `godep save ./app/tmp` copies all .go files but ignores `routes`, `conf`, `public` that's why it's impossible to use it with modules. The problem would be solved if `./app/tmp` would import modules not as `github.com/revel/modules/testrunner/app/controllers` but as `github.com/revel/modules/testrunner` (not controllers directly, but some meta file at the root directory).
- Use of dependency managers
  - [`godep`](https://github.com/tools/godep) - problem with modules that's described above.
  - [`vendor`](https://github.com/kardianos/vendor) - problem with generated files. They include external imports thus after you call `vendor init` those files are regenerated. The solution is to use only local dependencies in generated files.
- Organization
  - Convert Roadmap to GH issues backlog
  - Prioritize and estimate backlog
  - Figure out how to best aggregate common issues into single parent issues for tracking and completion. examples: [gdb/debugging](https://github.com/revel/revel/search?q=gdb&type=Issues&utf8=%E2%9C%93), auth/acl
  - [RFC format and workflow](https://github.com/revel/revel/issues/827)
  - Documenting workflow (i.e. in GH wiki)
    - https://en.wikipedia.org/wiki/Risk_Matrix
  - Discuss options on how to best guide users on deploying to different infrastructures (local, nginx, GAE, etc)
  - Discuss options for improving [Filter API](http://revel.github.io/manual/filters.html) based on [source](https://github.com/revel/revel/blob/a9a2ff45fae4330ef4116b257bcf9c82e53350c2/filterconfig.go)