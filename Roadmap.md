# The Roadmap

In order to reach v1.0 of Revel we must organize and prioritize the targeted features. This page is where that effort will be managed.

**DISCLAIMER** This is a rough draft. Expect it to change a bit before it settles down.

## v0.11 [see issues](https://github.com/revel/revel/issues?q=milestone%3Av0.11+is%3Aopen+-label%3Asupport)

### Focus: General Enhancements
So far we've been operating in maintenance mode by fixing bugs and adding progressive enhancements. The focus has been on responding to community feedback and needs while trying to gradually address larger topics (e.g. user authentication, ACL, RBAC, etc).

- [x] General enhancements to the automated test suite, build time issues


## v0.12 [see issues](https://github.com/revel/revel/issues?q=milestone%3Av0.12+is%3Aopen+-label%3Asupport)

### Focus: Improve Internal Organization
The majority of our effort here is increasing the modularity of the code within Revel so that further development can be done more productively while keeping documentation up to date. 

- [x] Move the `revel/revel/harness` to the `revel/cmd` repo since it's only used during build time. #714
- [x] Move `revel/revel/modules` to the `revel/modules` repo #785
- [x] Move `revel/revel/samples` to the `revel/samples` repo #784
- [ ] Create sub-packages: #614
 - [ ] `TestSuite` #737
 - [ ] `Binder`
 - [ ] `Router`
 - [ ] `Server`
 - [ ] `Validation`
 - [ ] `Watcher`
 - [ ] `Session`
 - [ ] `Controller`
 - [ ] `Filter`
- [ ] Update the Revel Manual to reflect current features revel/revel.github.io/32 revel/revel.github.io/39
- [ ] Improve Revel's logger #316 #554 #557 #676
- [ ] Improve Filter API #353 #600
- [ ] Improve session handling #741 #743
- [ ] Add basic `revel debug` support #294
- [ ] Replace concept of interceptors with controller methods and controller hierarchy #420
- [ ] Misc:
 - [ ] Slashes should be normalized in paths #260
 - [ ] Remove Out variable in Response struct and embed http.ResponseWriter #186
 - [ ] cmd:
  - [ ] Create new application in current directory #348
  - [ ] Feature: `revel run` default to current detected package #389
  - [ ] Feature: revel command terminal color support #407
  - [ ] track current Revel version #418
 - [ ] Uncommented functions #419
 - [ ] Fully qualified controller naming #445
 - [ ] Add IPv6 address support for jobs module access control #481
 - [ ] Overwrite generated app files instead of deleting directory #551
 - [ ] Remove 30 second sleeps from CI #613
  - [ ] Support for zero downtime upgrades #261
  - [ ] Feature/graceful shutdown #772
 - [ ] ValidationResult for struct's #628
 - [ ] Feature/expose revel http handler #648
  - [ ] Expose http.Handler #553
  - [ ] Remove HTTPS from Revel #549
 - [ ] Symbolic Walker #673
 - [ ] Routes does not respect extensions #659
 - [ ] Websockets on Internet Explorer 11 #682
 - [ ] Wrapping ResponseWriter to access StatusCode #704
 - [ ] Rename `public` folder #710
 - [ ] Add default http.Status code for render methods. #728
 - [ ] revel package doesn't read from go env #742
 - [ ] Binder: Multipart io.Reader parameters needs to be closed. #756
 - [ ] Should the validation " Range" func validate the float data type #760
 - [ ] Filesystem Cache #762
 - [ ] log path error After revel build? #763
 - [ ] add domain for cookie #770
 - [ ] Add bower support to skeleton app #727
 - [ ] Missing error checks #713
- [ ] Misc Support:
 - [ ] [DIGEST] Config #677
- [ ] Community Goals:
 - [ ] Revel Code Styleguide #752
 - [ ] Revel Speed Run #748
 - [ ] Issue labels #545
   - [ ] Sync up labels/milestones in other repos #721
 - [ ] Revel screencasts #617
 - [ ] Security Review #627

## v0.13 [see issues](https://github.com/revel/revel/issues?q=milestone%3Av0.13+is%3Aopen+-label%3Asupport)

### Focus: Template Engine, Asset Pipeline, View Models
We need to add support for additional content markups (e.g. HAML, Mustache, etc) and refactor the way we represent the generated views. While we're at it, we should add support for asset pre-processing like SCSS and CoffeeScript.

- [ ] Implement a pluggable template engine
- [ ] Implement a convention for controllers to have a view model which can be populated
- [ ] Integrate all template related issues

## v0.14 [see issues](https://github.com/revel/revel/issues?q=milestone%3Av0.14+is%3Aopen+-label%3Asupport)

### Focus: Add Models, ORM, User Auth and API's
One critical piece of functionality that Revel is missing is the ability to quickly support user management. In order to do this, we need to decide on an official model and ORM implementation. While we're dealing with models, we should add model/controller generation for API's in the `revel` command.

- [ ] Add `models` folder to `revel/revel/skeleton`
- [ ] Choose official Revel ORM (e.g. [STORM](https://github.com/brendensoares/storm))
- [ ] Add model/controller generation

## v0.15 [see issues](https://github.com/revel/revel/issues?q=milestone%3Av0.15+is%3Aopen+-label%3Asupport)

### Focus: Improve Modularity
It's important that we provide various ways for app config, routes, etc to be accessed by the app. The goal here is to abstract the interface for loading such data using various methods.

- [ ] `app.conf` parsing abstraction
- [ ] `routes` parsing abstraction
- [ ] YAML `app.conf`
- [ ] YAML `routes`
- [ ] Various router improvements