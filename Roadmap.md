# The Roadmap

In order to reach v1.0 of Revel we must organize and prioritize the targeted features. This page is where that effort will be managed.

**DISCLAIMER** This is a rough draft. Expect it to change a bit before it settles down.

## Backlog [see issues](https://github.com/revel/revel/issues?q=is%3Aopen+-label%3Asupport+milestone%3ABacklog)
These are lower priority issues that have yet to be scheduled for release.

## v0.13 [see issues](https://github.com/revel/revel/issues?q=milestone%3Av0.13+is%3Aopen+-label%3Asupport)

### Focus: Template Engine, Asset Pipeline, View Models, Cross-Platform Support
We need to add support for additional content markups (e.g. HAML, Mustache, etc) and refactor the way we represent the generated views. While we're at it, we should add support for asset pre-processing like SCSS and CoffeeScript.

Further, Windows support has been poor and, due to other more important issues, has been neglected. We need to resolve Windows related build issues.

- `revel/revel`:
  - [ ] Asset pipeline PR#[901](https://github.com/revel/revel/pull/901)
  - [ ] Implement a pluggable template engine
  - [ ] Implement a convention for controllers to have a view model which can be populated _mentioned in_ #[235](https://github.com/revel/revel/issues/235)
  - [ ] Integrate all template related issues
  - [ ] Remove 30 second sleeps from CI #[613](https://github.com/revel/revel/issues/613)
    - [ ] Support for zero downtime upgrades #[261](https://github.com/revel/revel/issues/261)
    - [ ] Feature/graceful shutdown #[772](https://github.com/revel/revel/issues/772)
  - [ ] Feature/expose revel http handler #[648](https://github.com/revel/revel/issues/648)
    - [ ] Expose http.Handler #[553](https://github.com/revel/revel/issues/553)
    - [ ] Remove HTTPS from Revel #[549](https://github.com/revel/revel/issues/549)
  - [ ] Add i18n templates #[746](https://github.com/revel/revel/issues/746)
  - [x] Added i18n setting for unknown message value format #[852](https://github.com/revel/revel/issues/852)
  - [ ] better default validation messages #[369](https://github.com/revel/revel/issues/369)
  - [ ] Search modules for message files as well #[828](https://github.com/revel/revel/pull/828)
  - [ ] Add extension support to `conf/routes` via `pathtree` #[659](https://github.com/revel/revel/issues/659)
  - [ ] Missing error checks #[713](https://github.com/revel/revel/issues/713)
  - [ ] Symbolic Walker #[673](https://github.com/revel/revel/issues/673) PR#[867](https://github.com/revel/revel/issues/867) revel/cmd#[20](https://github.com/revel/cmd/issues/20)
  - [ ] Create sub-packages: #[614](https://github.com/revel/revel/issues/614) [meeting notes](https://github.com/revel/revel/wiki/Meetings-2015-01-03)
    - [ ] `binding` PR#[872](https://github.com/revel/revel/pull/872)
      - [ ] Binder: Multipart io.Reader parameters needs to be closed. #[756](https://github.com/revel/revel/issues/756)
    - [X] `config`  PR#[868](https://github.com/revel/revel/pull/868)
    - [ ] `Router`
    - [ ] `Server`
    - [ ] `Validation`
    - [ ] `Watcher`
    - [ ] `Session`
    - [ ] `Controller`
    - [ ] `Filter`
  - [X] UTF-8 should be considered for length related validators #[841](https://github.com/revel/revel/issues/841) PR#[891](https://github.com/revel/revel/pull/891)
  - [ ] Added syslog in revel.go PR#[697](https://github.com/revel/revel/issues/697)
 - [ ] Add PutForm method in testing framework #[895](https://github.com/revel/revel/issues/895) PR#[898](https://github.com/revel/revel/issues/898)
  - [ ] Request log PR#[913](https://github.com/revel/revel/issues/913)
 - [x] always use HttpOnly and default to Secure cookies PR#[943](https://github.com/revel/revel/issues/943)
 - [ ] Documents `watch.gopath` per revel/revel#153 PR#[991](https://github.com/revel/revel/pull/991)
 - [ ] Renamed `watcher` config to `watch` to be consistent PR#[992](https://github.com/revel/revel/pull/992)
 - [ ] Corrects package path for go-cache per revel/revel#983 PR#[993](https://github.com/revel/revel/pull/993)

- `revel/revel.github.io`:
  - [ ] additional doc for the magical Render() functions #[235](https://github.com/revel/revel/issues/235)
  - [ ] Update index.ms (change how samples repo is installed) PR#[85](https://github.com/revel/revel.github.io/pull/85)

- `revel/modules`:
  - test runner enhancements
    - [ ] Minor improvement on testrunner module PR#[820](https://github.com/revel/revel/issues/820) **RETARGET**
    - [ ] Add Testrunner bootstrap panels per test group PR#[12](https://github.com/revel/modules/pull/12)
 - [ ] Fix CSRF module issues #[788](https://github.com/revel/revel/issues/788)

- `revel/cmd`:
  - [x] Improve route generation warnings PR#[25](https://github.com/revel/cmd/issues/25)
  - [x] Ignore missing temporary directories in build.cleanDir PR#[31](https://github.com/revel/cmd/pull/31)
    - [x] non-fatal errors when building #[908](https://github.com/revel/revel/issues/908)


- Cross-Platform Support
  - [ ] Support zero downtime restarts #[690](https://github.com/revel/revel/issues/690) #[747](https://github.com/revel/revel/issues/747)
  - [ ] Expose harness to allow control of hot reload #[758](https://github.com/revel/revel/issues/758)
  - [ ] Slashes should be normalized in paths #[260](https://github.com/revel/revel/issues/260) #[270](https://github.com/revel/revel/issues/270) #[505](https://github.com/revel/revel/issues/505) #[928](https://github.com/revel/revel/pull/928)


## v0.14 [see issues](https://github.com/revel/revel/issues?q=milestone%3Av0.14+is%3Aopen+-label%3Asupport)

### Focus: Add Models, ORM, User Auth and API's
One critical piece of functionality that Revel is missing is the ability to quickly support user management. In order to do this, we need to decide on an official model and ORM implementation. While we're dealing with models, we should add model/controller generation for API's in the `revel` command.

- `revel/revel`:
  - [ ] Add `models` folder to `revel/revel/skeleton`
  - [ ] Choose official Revel ORM (e.g. [STORM](https://github.com/brendensoares/storm))
  - [ ] Replace concept of interceptors with controller methods and controller hierarchy #[420](https://github.com/revel/revel/issues/420)
  - [ ] Improve Filter API #[600](https://github.com/revel/revel/issues/600)
  - [ ] autoform #[718](https://github.com/revel/revel/issues/718)

- `revel/cmd`:
  - [ ] Add model/controller generation [Work in Progress](https://github.com/kishorevaishnav/revelgen)
  - [ ] Create new application in current directory #[348](https://github.com/revel/revel/issues/348)
  - [ ] Feature: `revel run` default to current detected package #[389](https://github.com/revel/revel/issues/389)
  - [ ] Feature: revel command terminal color support #[407](https://github.com/revel/revel/issues/407)


## v0.15 [see issues](https://github.com/revel/revel/issues?q=milestone%3Av0.15+is%3Aopen+-label%3Asupport)

### Focus: Abstraction
It's important that we provide various ways for app config, routes, etc to be accessed by the app. The goal here is to abstract the interface for loading such data using various methods.

- Abstraction Interfaces
  - `app.conf`
    - [ ] parsing abstraction
    - [ ] YAML `app.conf` #[715](https://github.com/revel/revel/issues/715)
    - [ ] `app.conf` into environment-based paths #[391](https://github.com/revel/revel/issues/391)
  - router
    - [ ] parsing abstraction
    - [ ] YAML `routes` #[619](https://github.com/revel/revel/issues/619)
    - [ ] Named routes #[547](https://github.com/revel/revel/issues/547)
  - session
    - [ ] Improve session handling #[741](https://github.com/revel/revel/issues/741) #[743](https://github.com/revel/revel/issues/743)
  - logger
    - [ ] Improve Revel's logger #[316](https://github.com/revel/revel/issues/316) #[554](https://github.com/revel/revel/issues/554) #[557](https://github.com/revel/revel/issues/557) #[676](https://github.com/revel/revel/issues/676) #[822](https://github.com/revel/revel/issues/822)
  - cache
    - [ ] Filesystem Cache #[762](https://github.com/revel/revel/issues/762)

- `revel/revel`:
  - [ ] Add basic `revel debug` support #[294](https://github.com/revel/revel/issues/294)
  - [ ] Websockets on Internet Explorer 11 #[682](https://github.com/revel/revel/issues/682)
  - [ ] Remove Out variable in Response struct and embed http.ResponseWriter #[186](https://github.com/revel/revel/issues/186)
  - [ ] Fully qualified controller naming #[445](https://github.com/revel/revel/issues/445)
  - [ ] ValidationResult for struct's #[628](https://github.com/revel/revel/issues/628)
  - [ ] Wrapping ResponseWriter to access StatusCode #[704](https://github.com/revel/revel/issues/704)
  - [ ] Should the validation "Range" func validate the float data type #[760](https://github.com/revel/revel/issues/760)

- Community Goals:
  - [ ] Revel Code Styleguide #[752](https://github.com/revel/revel/issues/752)
  - [ ] Revel Speed Run #[748](https://github.com/revel/revel/issues/748)
  - [ ] Revel screencasts #[617](https://github.com/revel/revel/issues/617)