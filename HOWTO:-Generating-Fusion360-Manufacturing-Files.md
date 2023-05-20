> ### :information_source: INFO
> It is recommended you review the [build package requirements](build-package-requirements) and become familiar with the naming conventions within it prior to contributing Manufacturing files.

- [1. Installing required addons to Fusion](#1-installing-required-addons-to-fusion)
- [2. Preparation](#2-preparation)
  * [2.1. Verify you have access to the OpenHornet F360 repository](#21-verify-you-have-access-to-the-openhornet-f360-repository)
  * [2.2. Setting up your local GitHub fork for PRs](#22-setting-up-your-local-github-fork-for-prs)
  * [2.3. Pick and claim your issue](#23-pick-and-claim-your-issue)
- [3. Generating the Manufacturing (MFG) files](#3-generating-the-manufacturing--mfg--files)
  * [3.1. SVG Files](#31-svg-files)
    + [3.1.a Parts with warning stripes](#31a-parts-with-warning-stripes)
    + [3.1.b MDF parts with angled edge cuts](#31b-mdf-parts-with-angled-edge-cuts)
  * [3.2. 3MF Files](#32-3mf-files)
  * [3.3. STEP files](#33-step-files)
  * [3.4. Decal (PDF) files](#34-decal--pdf--files)
- [4. Self-Review](#4-self-review)
- [5. Submission](#5-submission)

## 1. Installing required addons to Fusion
> ### :information_source: INFO
> This section only has to be completed once prior to starting any manufacturing file generation the first time.

1. Download and install the Shaper Origin plugin (used for generating SVG files,) then restart Fusion. - [Download Link](https://apps.autodesk.com/FUSION/en/Detail/Index?id=3662665235866169729&os=Win64&appLang=en)

    ![image](https://github.com/jrsteensen/OpenHornet/assets/2449496/5b6987b2-0eba-42ae-865a-6147bad8bbe9)

2. Once installed, you should see the following on the Utilities tab of Fusion.

    ![image](https://github.com/jrsteensen/OpenHornet/assets/2449496/b5bbf108-bce7-4085-879f-be6edf37cb6e)

## 2. Preparation

### 2.1. Verify you have access to the OpenHornet F360 repository
> ### ⚠️ WARNING
> Do not submit any previously generated manufacturing file that was not created from the latest models in the OH F360 repository. Only submit manufacturing files generated directly from the OH A360 Repository. This will prevent out-of-date or otherwise incorrect manufacturing files from being included with the release.
1. Fire up Fusion and check that you are accessing the OpenHornet repo.
  ![image](https://github.com/jrsteensen/OpenHornet/assets/2449496/44b2581e-7a59-41ba-87fd-12e71c31218b)
  - If you do not, PM Noctum on the OH Discord and request access. He will need the email address you registered with Fusion to provide you access.

### 2.2. Setting up your local GitHub fork for PRs
1. Please follow steps 1 thru 4 of the [Contributing Wiki Page](Contributing). 

### 2.3. Pick and claim your issue
1. Pick your issue from the [beta1 project MFG File TODO column](https://github.com/users/jrsteensen/projects/3/views/1) and verify that nobody else has claimed it already.
2. Make a comment on the issue of: `IN PROGRESS: <INSERT YOUR DISCORD USERNAME>`

## 3. Generating the Manufacturing (MFG) files
> ### ⚠️ WARNING
> Direct access to the repo is a privilege. Protecting the integrity of the data package is vitally important to OpenHornet. DO NOT save anything unless you are actively working an issue you have been approved to be working on that requires file modification. Generating manufacturing files does not. So please don't. Saving a low level component takes about 2 hours to update all the upper assemblies through the top level assembly. 
- Open the assembly you are going to generate MFG files for, and right click on the top level of the browser and click `Read-Only for Me`.

### 3.1. SVG Files
1. `Utilities Tab > Export to Shaper`
2. Select `Advanced` checkbox and `Single Solid Body` for Input type.
3. Select the "top" face of the part.
    - This will automatically orient the SVG with the selected face to the Z+ plane.
  ![image](https://github.com/jrsteensen/OpenHornet/assets/2449496/ceadd83b-8184-4fa7-9fb9-121f2253eaaa)
4. Click `OK` and navigate to the proper folder in your forked repo's `Release` folder.
    - If the manufacturing folder has not yet been created in the drawing's folder, create it now. All manufacturing files for this assembly will go directly into this folder.
5. Name the SVG per the [build package requirements](https://github.com/jrsteensen/OpenHornet/wiki/build-package-requirements#svg-files) and click `Save`.
6. Hide the part by right clicking on it in the browser, and selecting `Hide`. (NOTE: It's important to do it this way so you hide the component instead of the body.)
7. Select the next part, and repeat the process from step 3.1.1. Repeat this cycle until all 2D flat parts have been completed for this assembly.
#### 3.1.a Parts with warning stripes
1. For some reason, the parts with the yellow warning stripes do not export the warning stripes using this method. 
  1. First, generate the SVG per 3.1.
  2. Generate a second SVG by selecting `Faces` for the `Input Type` then selecting the faces of all the warning stripes.
  3. Use [inkscape](https://inkscape.org/release/inkscape-1.2.2/windows/64-bit/msi/dl/) or similar vector graphics editing program to manually insert the warning stripes to the correct location.
#### 3.1.b MDF parts with angled edge cuts
1. These parts may not provide a large enough base if the apparent "top" face is selected.
2. Instead, select whichever face provides a full stock material length as the Z+ face.
### 3.2. 3MF Files
1. `Utilities Tab>3D Print`

![image](https://github.com/jrsteensen/OpenHornet/assets/2449496/48563892-a5af-4dc3-a2ad-84b2f134c5b6)

2. Configuration
    1. Format: `3MF`.
    2. Refinement: `High`.
    3. Deselect `Send to 3D Print Utility`.
    4. Click `OK`.
3. In the Fusion Save As dialog:
    1. Name 3MF file IAW [build package requirements](https://github.com/jrsteensen/OpenHornet/wiki/build-package-requirements#3mf-files).
    2. Navigate to the proper folder in your forked repo's `Release` folder.
      - If the manufacturing folder has not yet been created in the drawing's folder, create it now. All manufacturing files for this assembly will go directly into this folder.
    3. Click `Save`
4. Hide the part by right clicking on it in the browser, and selecting `Hide`. (NOTE: It's important to do it this way so you hide the component instead of the body.)
5. Select the next part, and repeat the process from step 3.2.1. Repeat this cycle until all 3D printed parts have been completed for this assembly.
### 3.3. STEP files
### 3.4. Decal (PDF) files
## 4. Self-Review
1. Verify against drawing parts list that all the relevant manufacturing files have been created.
1. Open each SVG in your browser and compare against part to ensure it appears the same and its filename is correct.
1. Open each 3MF in a slicer of your choice and verify geometry matches F360 model and its filename is correct.
1. Open each STEP in a STEP file viewer of your choice and verify geometry matches F360 model and its filename is correct.
## 5. Submission
1. Create a github PR against the beta 1 branch with the manufacturing files located in correct location of the release folder.
1. Request a review of the PR.