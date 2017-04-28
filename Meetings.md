Planned and past meetings and their notes are collected here.

- [[2017-04-27|Meetings-2017-04-27]]
- [[2017-04-20|Meetings-2017-04-20]]
- [[2017-04-06|Meetings-2017-04-06]]
- [[2017-03-23|Meetings 2017-03-23]]
- [[2017-03-16|Meetings 2017-03-16]]
- [[2017-03-09|Meetings 2017-03-09]]
- [[2017-03-02|Meetings 2017-03-02]]
- [[2016-06-30|Meetings 2016-06-30]]
- [[2016-06-23|Meetings 2016-06-23]]
- [[2016-06-09|Meetings 2016-06-09]]
- [[2015-04-16|Meetings 2015-04-16]]
- [[2015-01-03|Meetings 2015-01-03]]
- [[2014-04-24|Meetings 2014-04-24]]

## Next Meeting

### Proposed Date
- Friday, April 14 @ 9pm?

### Agenda

- API use cases:
  - auto API docs https://github.com/betacraft/yaag
  - auto parse JSON into `map[string]interface{}` action argument
    - [#97](https://github.com/revel/revel/issues/97)
    - [#110](https://github.com/revel/revel/issues/110)
    - [#488](https://github.com/revel/revel/issues/488)
- fix [missing manual link](https://godoc.org/github.com/revel/revel#MergedConfig) on [db page](http://revel.github.io/manual/database.html)
- finalize transition from intercepts to [controller before/after hooks](https://github.com/revel/revel/issues/420)
- discuss adding a restricted admin UI running on a separate port to provide a method for programmatic access to the revel app
  - e.g. [#591](https://github.com/revel/revel/pull/591)
- add `routes` file to watch list
- discuss official ORM
  - https://github.com/Masterminds/squirrel
  - `models` folder in `app` folder
  - can we support read replicas in an abstract way? a read DB config and write db config?
  - what about DDD concepts and add either a `domain` folder or `services` folder
- revel CLI v2 https://github.com/revel/cmd/issues/81
- testing
  - test suite code coverage, possibly via server engine?
  - color `revel test` results green/red
  - clean up failure text to be more readable:
```
Failures:
UserTest.TestISignUpWithNewEmail
Status: (expected) 200 != 409  testrunner.go#113

TO:

Failures:
UserTest.TestISignUpWithNewEmail
  Expected response status to be 200, got 409 at CORRECT_FILE.go#ACTUAL_LINE
```

  - extract `testing` into its own repo since Revel doesn't depend on it?