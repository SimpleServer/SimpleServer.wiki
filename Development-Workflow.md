## General Guidelines
* Everyone has the right to change the master branch and release new versions.
* The master branch should be stable at all times, experiment on your own branches (or repos).
* Use the provided issue system.
* These are just guidelines, do what you think is best.

## Coding Standards
* Set your IDE/editor to use 2 spaces for indenting, not tabs! Otherwise it'll be a mess.
* When adding new features, try to build self-sufficient modules, loosely bound with the server, so that each module is more or less independent, hence replaceable and testable.

## Workflow
### Small changes (bugfixes)
1. Test them
1. Push to master branch
1. Update zip file

### New features, big changes
Including new commands, options, config files and behavior

1. Post your plans as an issue
1. Develop on a new branch
1. Get feedback (if available)
1. Merge into master branch
1. Update the wiki reflecting your change or new feature (the documentation must not become outdated!)
1. Delete old branch (it gets cluttered otherwise)
1. Update zip file

## Localization Development
see [[Localization Development Guidelines]]