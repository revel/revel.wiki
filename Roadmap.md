# The Roadmap

In order to reach v1.0 of Revel we must organize and prioritize the targeted features. This page is where that effort will be managed.

**DISCLAIMER** This is a rough draft. Expect it to change a bit before it settles down.

## Backlog [see issues](https://github.com/revel/revel/issues?q=is%3Aopen+-label%3Asupport+milestone%3ABacklog)
These are lower priority issues that have yet to be scheduled for release.

## v0.11 [see issues](https://github.com/revel/revel/issues?q=milestone%3Av0.11+is%3Aopen+-label%3Asupport)

### Focus: General Enhancements
So far we've been operating in maintenance mode by fixing bugs and adding progressive enhancements. The focus has been on responding to community feedback and needs while trying to gradually address larger topics (e.g. user authentication, ACL, RBAC, etc).

- [x] General enhancements to the automated test suite, build time issues


## v0.12 [see issues](https://github.com/revel/revel/issues?q=milestone%3Av0.12+is%3Aopen+-label%3Asupport)

### Focus: Improve Internal Organization
The majority of our effort here is increasing the modularity of the code within Revel so that further development can be done more productively while keeping documentation up to date. 

- `revel/revel.github.io`
  - [x] Improve docs #[43](https://github.com/revel/revel.github.io/pull/43)

- `revel/revel`:
  - [x] Move the `revel/revel/harness` to the `revel/cmd` repo since it's only used during build time. #[714](https://github.com/revel/revel/issues/714)
  - [x] Move `revel/revel/modules` to the `revel/modules` repo #[785](https://github.com/revel/revel/issues/785)
  - [x] Move `revel/revel/samples` to the `revel/samples` repo #[784](https://github.com/revel/revel/issues/784)
  - [x] `testing` TestSuite #[737](https://github.com/revel/revel/issues/737) #[810](https://github.com/revel/revel/issues/810)
  - [x] Feature/sane http timeout defaults #[837](https://github.com/revel/revel/issues/837) PR#[843](https://github.com/revel/revel/issues/843) Bug Fix PR#[860](https://github.com/revel/revel/issues/860)
  - [x] Eagerly load templates in dev mode #[353](https://github.com/revel/revel/issues/353) PR#[844](https://github.com/revel/revel/pull/844)
  - [x] Add an option to trim whitespace from rendered HTML #[800](https://github.com/revel/revel/issues/800)
  - [x] Remove built-in mailer in favor of 3rd party package #[783](https://github.com/revel/revel/issues/783)
  - [x] Allow local reverse proxy access to jobs module status page for IPv4/6 #[481](https://github.com/revel/revel/issues/481) PR#[6](https://github.com/revel/modules/pull/6) PR#[7](https://github.com/revel/modules/pull/7)
  - [ ] ~~Rename `public` folder #[710](https://github.com/revel/revel/issues/710)~~
  - [x] Add default http.Status code for render methods. #[728](https://github.com/revel/revel/issues/728)
  - [x] add domain for cookie #[770](https://github.com/revel/revel/issues/770) PR#[882](https://github.com/revel/revel/pull/882)
  - [x] production mode panic bug #[831](https://github.com/revel/revel/issues/831) PR#[881](https://github.com/revel/revel/pull/881)
  - [x] Fixes template loading order whether watcher is enabled or not #[844](https://github.com/revel/revel/issues/844)
 - [x] Fixes reverse routing wildcard bug PR#[886](https://github.com/revel/revel/pull/886) #[869](https://github.com/revel/revel/issues/869)
  - [x] Fixes router app start bug without routes. PR #[855](https://github.com/revel/revel/pull/855)
  - [x] Friendly URL template errors; Fixes template `url` func "index out of range" when param is `undefined` #[811](https://github.com/revel/revel/issues/811) PR#[880](https://github.com/revel/revel/pull/880)
 - [x] Make result compression conditional PR#[888](https://github.com/revel/revel/pull/888)
 - [x] ensure routes are loaded before returning from OnAppStart callback PR#[884](https://github.com/revel/revel/pull/884)
 - [x] Use "302 Found" HTTP code for redirect PR#[900](https://github.com/revel/revel/pull/900)
 - [x] Fix broken fake app tests PR#[899](https://github.com/revel/revel/pull/899)
 - [x] Optimize search of template names PR#[885](https://github.com/revel/revel/pull/885)

- `revel/cmd`:
  - [x] track current Revel version #[418](https://github.com/revel/revel/issues/418) PR#[858](https://github.com/revel/revel/pull/858)
  - [x] log path error After revel build? #[763](https://github.com/revel/revel/issues/763)
  - [x] Use a separate directory for revel project binaries #[17](https://github.com/revel/cmd/pull/17) #[819](https://github.com/revel/revel/issues/819)
  - [x] Overwrite generated app files instead of deleting directory #[551](https://github.com/revel/revel/issues/551) PR#[23](https://github.com/revel/cmd/pull/23)

- `revel/modules`:
  - [x] Adds runtime pprof/trace support #[9](https://github.com/revel/modules/pull/9)

- Community Goals:
  - [x] Issue labels #[545](https://github.com/revel/revel/issues/545)
    - [x] Sync up labels/milestones in other repos #[721](https://github.com/revel/revel/issues/721)
  - [x] Update the Revel Manual to reflect current features
    - [x] [revel/revel.github.io/32](https://github.com/revel/revel.github.io/issues/32)
    - [x] [revel/revel.github.io/39](https://github.com/revel/revel.github.io/issues/39)
    - [x] Docs are obsolete, inaccessible TestRequest.testSuite #[791](https://github.com/revel/revel/issues/791)
    - [x] Some questions about revel & go docs #[793](https://github.com/revel/revel/issues/793)
  - [x] RFCs to organize features #[827](https://github.com/revel/revel/issues/827)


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
  - [ ] Added i18n setting for unknown message value format #[852](https://github.com/revel/revel/issues/852)
  - [ ] better default validation messages #[369](https://github.com/revel/revel/issues/369)
  - [ ] Search modules for message files as well #[828](https://github.com/revel/revel/pull/828)
  - [ ] Add extension support to `conf/routes` via `pathtree` #[659](https://github.com/revel/revel/issues/659)
  - [ ] Missing error checks #[713](https://github.com/revel/revel/issues/713)
  - [ ] Symbolic Walker #[673](https://github.com/revel/revel/issues/673) PR#[867](https://github.com/revel/revel/issues/867) revel/cmd#[20](https://github.com/revel/cmd/issues/20)
  - [ ] Create sub-packages: #[614](https://github.com/revel/revel/issues/614) [meeting notes](https://github.com/revel/revel/wiki/Meetings-2015-01-03)
    - [ ] `binding` PR#[872](https://github.com/revel/revel/pull/872)
      - [ ] Binder: Multipart io.Reader parameters needs to be closed. #[756](https://github.com/revel/revel/issues/756)
    - [ ] `config`  PR#[868](https://github.com/revel/revel/pull/868)
    - [ ] `Router`
    - [ ] `Server`
    - [ ] `Validation`
    - [ ] `Watcher`
    - [ ] `Session`
    - [ ] `Controller`
    - [ ] `Filter`
  - [ ] UTF-8 should be considered for length related validators #[841](https://github.com/revel/revel/issues/841) PR#[891](https://github.com/revel/revel/pull/891)
  - [ ] Added syslog in revel.go PR#[697](https://github.com/revel/revel/issues/697)
  - [ ] non-fatal errors when building #[908](https://github.com/revel/revel/issues/908)

- `revel/revel.github.io`:
  - [ ] additional doc for the magical Render() functions #[235](https://github.com/revel/revel/issues/235)

- `revel/modules`:
  - [ ] Minor improvement on testrunner module PR#[820](https://github.com/revel/revel/issues/820) **RETARGET**


- Cross-Platform Support
  - [ ] Support zero downtime restarts #[690](https://github.com/revel/revel/issues/690) #[747](https://github.com/revel/revel/issues/747)
  - [ ] Expose harness to allow control of hot reload #[758](https://github.com/revel/revel/issues/758)
  - [ ] Slashes should be normalized in paths #[260](https://github.com/revel/revel/issues/260) #[270](https://github.com/revel/revel/issues/270) #[505](https://github.com/revel/revel/issues/505)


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