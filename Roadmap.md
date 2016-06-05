# The Roadmap

In order to reach v1.0 of Revel we must organize and prioritize the targeted features. This page is where that effort will be managed.

**DISCLAIMER** This is a rough draft. Expect it to change a bit before it settles down.

## Backlog [see issues](https://github.com/revel/revel/issues?q=is%3Aopen+-label%3Asupport+milestone%3ABacklog)
These are lower priority issues that have yet to be scheduled for release.


## v0.14 [see issues](https://github.com/revel/revel/issues?q=milestone%3Av0.14+is%3Aopen+-label%3Asupport)

### Considerable amount of focused items moved from v0.13 to v0.14, however core team will revisit and come up with final items. 

##### Focus: Add Models, ORM, User Auth and API's
One critical piece of functionality that Revel is missing is the ability to quickly support user management. In order to do this, we need to decide on an official model and ORM implementation. While we're dealing with models, we should add model/controller generation for API's in the `revel` command.

##### Focus: Template Engine, Asset Pipeline, View Models, Cross-Platform Support
We need to add support for additional content markups (e.g. HAML, Mustache, etc) and refactor the way we represent the generated views. While we're at it, we should add support for asset pre-processing like SCSS and CoffeeScript.
Further, Windows support has been poor and, due to other more important issues, has been neglected. We need to resolve Windows related build issues.


- `revel/revel`:
  - [ ] Add `models` folder to `revel/revel/skeleton`
  - [ ] Choose official Revel ORM (e.g. [STORM](https://github.com/brendensoares/storm))
  - [ ] Replace concept of interceptors with controller methods and controller hierarchy #[420](https://github.com/revel/revel/issues/420)
  - [ ] Improve Filter API #[600](https://github.com/revel/revel/issues/600)
  - [ ] autoform #[718](https://github.com/revel/revel/issues/718)
  - [ ] Asset pipeline PR#[901](https://github.com/revel/revel/pull/901)
  - [ ] Add i18n templates #[746](https://github.com/revel/revel/issues/746)
  - [ ] Implement a pluggable template engine
  - [ ] Implement a convention for controllers to have a view model which can be populated _mentioned in_ #[235](https://github.com/revel/revel/issues/235)
  - [ ] Integrate all template related issues
  - [ ] Remove Out variable in Response struct and embed http.ResponseWriter #[186](https://github.com/revel/revel/issues/186)
  - [ ] Add extension support to `conf/routes` via `pathtree` #[659](https://github.com/revel/revel/issues/659)
  - logger
    - [ ] Improve Revel's logger #[316](https://github.com/revel/revel/issues/316) #[554](https://github.com/revel/revel/issues/554) #[557](https://github.com/revel/revel/issues/557) #[676](https://github.com/revel/revel/issues/676) #[822](https://github.com/revel/revel/issues/822)
  - [ ] Support for zero downtime upgrades #[261](https://github.com/revel/revel/issues/261)
  - [ ] Feature/graceful shutdown #[772](https://github.com/revel/revel/issues/772)
  - [ ] Create sub-packages: #[614](https://github.com/revel/revel/issues/614) [meeting notes](https://github.com/revel/revel/wiki/Meetings-2015-01-03)
    - [ ] `binding` PR#[872](https://github.com/revel/revel/pull/872)
    - [ ] `Router`
    - [ ] `Server`
    - [ ] `Validation`
    - [ ] `Watcher`
    - [ ] `Session`
    - [ ] `Controller`
    - [ ] `Filter`

- `revel/cmd`:
  - [ ] Add model/controller generation [Work in Progress](https://github.com/kishorevaishnav/revelgen)
  - [ ] Feature: `revel run` default to current detected package #[389](https://github.com/revel/revel/issues/389)
  - [ ] Feature: revel command terminal color support #[407](https://github.com/revel/revel/issues/407)

- `revel/modules`:
  - [ ] Fix CSRF module issues #[788](https://github.com/revel/revel/issues/788)

- Cross-Platform Support
  - [ ] Refactor path.* => filepath.* case by case [#1054](https://github.com/revel/revel/issues/1054), [#46](https://github.com/revel/cmd/issues/46)
  - [ ] Support zero downtime restarts #[690](https://github.com/revel/revel/issues/690) #[747](https://github.com/revel/revel/issues/747)
  - [ ] Expose harness to allow control of hot reload #[758](https://github.com/revel/revel/issues/758)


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
  - cache
    - [ ] Filesystem Cache #[762](https://github.com/revel/revel/issues/762)

- `revel/revel`:
  - [ ] Add basic `revel debug` support #[294](https://github.com/revel/revel/issues/294)
  - [ ] Websockets on Internet Explorer 11 #[682](https://github.com/revel/revel/issues/682)
  - [ ] Fully qualified controller naming #[445](https://github.com/revel/revel/issues/445)
  - [ ] ValidationResult for struct's #[628](https://github.com/revel/revel/issues/628)
  - [ ] Wrapping ResponseWriter to access StatusCode #[704](https://github.com/revel/revel/issues/704)
  - [ ] Should the validation "Range" func validate the float data type #[760](https://github.com/revel/revel/issues/760)

- Community Goals:
  - [ ] Revel Code Styleguide #[752](https://github.com/revel/revel/issues/752)
  - [ ] Revel Speed Run #[748](https://github.com/revel/revel/issues/748)
  - [ ] Revel screencasts #[617](https://github.com/revel/revel/issues/617)