# Releasing

This pages describes the release strategy for this repository.

## Versioning

Semantic versioning is used.
1. Major: Backward incompatible changes.
2. Minor: Backward compatible additions or changes.
3. Patch: Backward compatible fixes.

### Naming Scheme

Tag:
* `v<Major>.<Minor>.<Patch>`

Branch:
* `releases/<tag>`

## Structure

Release are created using two mechanisms of git:
1. Release branch
2. Tags

Releases branches are used because some CI/CD systems do not support tags as an input repository configuration.

Tags are used because this is the general way of releasing fixed repository states.

### Release Notes

A general template shall be used:
1. Overview
   1. Summary of the release
   2. _Included Versions_ of terraform, nomad, consul, fabio
   3. _Release Branch_
2. _Conclusion_
3. _DISCLAIMER_

Each release shall contain release notes lining out the nature of this release, for example motivating and description of outstanding changes. It should become clear what to expect from this release.

Furthermore a reference to the release branch has to be added.