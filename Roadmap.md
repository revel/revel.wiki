# The Roadmap

In order to reach v1.0 of Revel we must organize and prioritize the targeted features. This page is where that effort will be managed.

**DISCLAIMER** This is a rough draft. Expect it to change a bit before it settles down.

## v0.11 [see issues](https://github.com/revel/revel/issues?q=milestone%3Av0.11+is%3Aopen+-label%3Asupport)

### Focus: General Enhancements
So far we've been operating in maintenance mode by fixing bugs and adding progressive enhancements. The focus has been on responding to community feedback and needs while trying to gradually address larger topics (e.g. user authentication, ACL, RBAC, etc).

- [ ] General enhancements to the automated test suite, build time issues


## v0.12 [see issues](https://github.com/revel/revel/issues?q=milestone%3Av0.12+is%3Aopen+-label%3Asupport)

### Focus: Improve Internal Organization
The majority of our effort here is increasing the modularity of the code within Revel so that further development can be done more productively while keeping documentation up to date. 

- [ ] Move the `revel/revel/harness` to the `revel/cmd` repo since it's only used during build time.
- [ ] Create separate packages where possible:
 - [ ] `TestSuite`
- [ ] Move `revel/revel/modules` to the `revel/modules` repo
- [ ] Move `revel/revel/samples` to the `revel/samples` repo
 - This will likely break the Travis CI tests and may need some additional work to get it working again
- [ ] Update the Revel Manual to reflect current features
- [ ] Improve Revel's logger
- [ ] Improve Filter API
- [ ] Replace concept of interceptors with controller methods and controller hierarchy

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