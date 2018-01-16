# The Roadmap

In order to reach v1.0 of Revel, we must organize and prioritize the targeted features.

## Unimplemented Features for 1.0
Assessment date 2018-01-15
- Main (revel/revel)
    - Modular Session management 
    - Add context to template, controller
- Dependency management (revel/cmd)
    - Removal of Revel/revel dependency in revel/cmd
    - Update revel/cmd to make use of skeletons that are in checked out code (not in revel/cmd)
    - Solidify parsing of source files, and use templates
    defined in revel/revel/src/template to generate main.go file and routes.go
- Resolve bugs / security issues as found
- Document code better
    - Add comments to all function body
    - Move documentation back into source tree
    - Update documentation builder to read from source tree (or switch to hugo)

### Completed Tasks
- Pluggable Server Engine
    - Added Fast Http
- Pluggable Template Engine
    - Added ace templates
    - Added pongo templates 
- New Logger
    - Added JSON output option
    - Added context logging to the controller
- Object Relational Management 
    - Added GORP module
    - Added GORM module

