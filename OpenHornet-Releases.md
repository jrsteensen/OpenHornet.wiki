This page documents the OpenHornet release process.

## Table Of Contents
- [General Information](#general-information)
  * [Versioning](#versioning)
- [BetaX Lifecycle (Post-Beta1)](#betax-lifecycle-post-beta1)
  * [BetaX Planning Phase](#betax-planning-phase)
  * [BetaX Hardware Development Phase](#betax-hardware-development-phase)
  * [BetaX Software Development Phase](#betax-software-development-phase)
  * [BetaX Delivery Phase](#betax-delivery-phase)
- [Basic Release Workflow](#basic-release-workflow)
  * [Initial Preparation](#initial-preparation)
  * [Compiling the Release](#compiling-the-release)
  * [Post-Release Actions](#post-release-actions)
- [Release Notes](#release-notes)
    + [Title](#title)
    + [Release Description](#release-description)
    + [Breaking Changes](#breaking-changes)
    + [New Features](#new-features)
    + [Bug Fixes](#bug-fixes)
    + [Improvements](#improvements)
    + [Other Changes](#other-changes)
    + [New Contributors](#new-contributors)
  * [Template](#template)
- [Release Checklist](#release-checklist)
  * [Template](#template-1)

## General Information
### Versioning
* OpenHornet uses [Semantic Versioning 2.0.0](https://semver.org/), i.e. `v1.3.4`

## BetaX Lifecycle (Post-Beta1)
### BetaX Planning Phase
1. Define list of issues to be incorporated for current release.
1. Generate appropriate GitHub milestones and projects, and assign issues as required.
1. Generate appropriate base branch for beta work.
1. Divide labor as appropriate.
### BetaX Hardware Development Phase
1. BetaX HardWare Freeze (BxHWF)
   - Process hardware related issues for BetaX HWF.
1. BetaX HardWare Documentation (BxHWD)
   - Update all mechanical and interconnect drawings as necessary.
1. BetaX Manufacturing File Generation (BxMFG)
   - Update all manufacturing files as necessary.
### BetaX Software Development Phase
1. BetaX SoftWare Freeze (BxSWF)
   - Generate/Update software related issues for BetaX SWF. Testing should be accomplished before pushing changes.
1. BetaX SoftWare Testing (BxSWT)
   - Test changes as a system, complete regression testing.
### BetaX Delivery Phase
1. Package Release Candidate (BxRC)
1. Review and Verify Release Candidate Package.
1. Release the Release Candidate (Bx Release)

## Basic Release Workflow
* All references to branch are the working new milestone branch (i.e. v0.3.0)
### Initial Preparation
1. Generate an issue named `<VERSION> Release Checklist`.
1. Copy the release checklist template from this page into the issue, and begin filling it out.
1. Ensure all needed changes are in the working milestone branch.
### Compiling the Release
1. Verify all changed drawings, MCAD and ECAD manufacturing files are in the `release` folder of the branch.
1. Set version milestone on Fusion models in Fusion repository, named same as release version.
1. Verify README.MD is updated in the `release` folder and all URLs are updated as appropriate.
1. Verify CHANGELOG.MD is updated in the `release` folder.
1. Verify LICENSE.MD is updated in the `release` folder.
1. Convert README.MD, CHANGELOG.MD, and LICENSE.MD to PDF and add to `release` folder.
1. Generate 3D PDF from top level Fusion Model
1. Add 3D PDF to `release` folder.
1. Merge branch to Master branch.
1. Manually create Release Package ZIP file to attach to the release.
1. Generate Release from Master branch, using release note template on this page, and attaching the release ZIP.
### Post-Release Actions
1. Generate article on website for new release with appropriate details.
1. Announce release on Discord **Announcements** channel.
1. Close Release issue once checklist is completed.

## Release Notes
* Omit any sections without entries. (i.e. if no Breaking Changes, delete the Breaking Changes section.)
#### Title
* Title is a h2 header consisting of the version number, prefixed with a `v` character, 3-5 word description of the release, and date of the release in the YYYY-MM-DD format.
#### Release Description
`This is a release of the OpenHornet Hardware Build Package. The OpenHornet Hardware Build Package contains instructions to fabricate and assembly all physical components of the simulator, including (but not limited to) structures, panels, PCBs, and cables.`

`<Insert summary/description of release here.>`
#### Breaking Changes
* A complete list of breaking changes (there should be none, unless this is a major or pre-v1.0.0 version).
#### New Features
* Describe the new feature and when/why to use it. Add some pictures! Call out any caveats/warnings? Is it a beta feature?
#### Bug Fixes
* Call out any existing feature/functionality that now works as intended or expected.
#### Improvements
* Improvements/enhancements to a workflow, performance, cost, manufacturability, or user experience
#### Other Changes
* Other miscellaneous changes that don't fit into any of the above categories. Try to leave this empty - ideally, all changes fit into the categories above
#### New Contributors
* Auto-generated new contributor list.

### Template
* Copy and paste this into the notes, and generate the automatic changelog.
```
![open_hornet_horizontal_final_hi_res](https://github.com/jrsteensen/OpenHornet/assets/2449496/b0b871df-95fa-4c9b-8c4d-14eccccc81a4)

# <Release title here>
This is a release of the OpenHornet Hardware Build Package. The OpenHornet Hardware Build Package contains instructions to fabricate and assembly all physical components of the simulator, including (but not limited to) structures, panels, PCBs, and cables. Software releases can be found [here in its own repository](https://github.com/jrsteensen/OpenHornet-Software).

<Summary of release changes here>

## Important Notices for Co-Pilots:
> [!CAUTION]
><details>
> <summary> Known Significant Issues</summary>
>
> 1. **<Significant Issue 1>**
>    <Issue details here>
>
> 2. **<Significant Issue 2>**
>    <Issue details here>
> </details>

### Our Squadron Leaders:
A thunderous round of applause for our Ultimate Supporters, whose unwavering support propels OpenHornet beyond the stratosphere:
- **<List Ultimate Supporters at time of release here>**

## What's Changed <Sort automatically generated changelog notes into here>
### Features
* <New feature related changelog PRs here>

### Ongoing Development
* <Ongoing development related changelog PRs here>

### Fixes
* <Bug/Obsolescene related changelog PRs here>

### User Mods
* <User mod related changelog PRs here>

## New Contributors
* <List new contributors this release here>

**Full Changelog**: <Link to full changelog>
```

## Release Checklist 
### Template
```
## Initial Preparation
- [ ] Generate an issue named `<VERSION> Release Checklist`.
- [ ] Copy the release checklist template from this page into the issue, and begin filling it out.
- [ ] Ensure all needed changes are in the working milestone branch.

## Compiling the Release
- [ ] Verify all changed drawings, MCAD and ECAD manufacturing files are in the `release` folder of the branch.
- [ ] Set version milestone on Fusion models in Fusion repository, named same as release version.
- [ ] Verify README.MD is updated in the `release` folder and all URLs are updated as appropriate. (To include listing all ultimate supporters.)
- [ ] Verify CHANGELOG.MD is updated in the `release` folder.
- [ ] Verify LICENSE.MD is updated in the `release` folder.
- [ ] Convert README.MD, CHANGELOG.MD, and LICENSE.MD to PDF and add to `release` folder.
- [ ] Create PR summarizing changes for release.
- [ ] Merge branch to Master branch.
- [ ] Delete development (i.e. v0.2.0) branch.
- [ ] Manually create Release Package ZIP file to attach to the release.
- [ ] Generate Tag by going to `GitHub Desktop>History Tab>Right-click on PR commit to master>Create Tag>Name Tag v<version number>`
- [ ] Generate Release from Tag, using release note template on this page, and attaching the release ZIP.

## Post-Release Actions
- [ ] Generate article on website for new release with appropriate details.
- [ ] Announce release on Discord **Announcements** channel.
- [ ] Close this issue once checklist is completed.
```