> ### :information_source: INFO
> It is recommended you review the [build package requirements](build-package-requirements) and become familiar with the naming conventions within it prior to contributing Manufacturing files.

- [1. Installing required addons to Fusion](#1-installing-required-addons-to-fusion)
- [2. Preparation](#2-preparation)
  * [2.1. Verify you have access to the OpenHornet F360 repository](#21-verify-you-have-access-to-the-openhornet-f360-repository)
  * [2.2. Setting up your local GitHub fork for PRs](#22-setting-up-your-local-github-fork-for-prs)
  * [2.3. Pick and claim your issue](#23-pick-and-claim-your-issue)
- [3. Generating the Manufacturing (MFG) files](#3-generating-the-manufacturing--mfg--files)
  * [3.1. Example of MFG files](#31-example-of-mfg-files)
  * [3.2. SVG Files](#32-svg-files)
    + [3.2.a Parts with warning stripes](#32a-parts-with-warning-stripes)
    + [3.2.b MDF parts with angled edge cuts](#32b-mdf-parts-with-angled-edge-cuts)
    + [3.2.c Bent flat parts](#32c-bent-flat-parts)
    + [3.2.d Parts with Countersunk (CSK) holes](#32d-parts-with-countersunk--csk--holes)
  * [3.3. 3MF Files](#33-3mf-files)
  * [3.4. STEP files](#34-step-files)
  * [3.5. Decal (PDF) files](#35-decal--pdf--files)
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
> ### ⚠️ CAUTION
> If the issue has the `STATUS: BLOCKED` label, skip it - there is an outstanding issue that is blocking it and it must be resolved first.
> ![image](https://github.com/jrsteensen/OpenHornet/assets/2449496/fd6d5e06-ed5a-46d2-b6a6-1b8846a03bc5)

2. Make a comment on the issue of: `IN PROGRESS: <INSERT YOUR DISCORD USERNAME>`

## 3. Generating the Manufacturing (MFG) files
> ### ⚠️ WARNING
> Direct access to the repo is a privilege. Protecting the integrity of the data package is vitally important to OpenHornet. DO NOT save anything unless you are actively working an issue you have been approved to be working on that requires file modification. Generating manufacturing files does not. So please don't. Saving a low level component takes about 2 hours to update all the upper assemblies through the top level assembly. 
- Open the assembly you are going to generate MFG files for, and right click on the top level of the browser and click `Read-Only for Me`.

### 3.1. Example of MFG files
See (from your GitHub OH repo folder) `OpenHornet\release\OH1_Upper_Instrument_Panel\OH1A8 - ASSY, UPFRONT CONTROL PANEL\Manufacturing` for an example of how the MFG files should be arranged in the folder.
    ![image](https://github.com/jrsteensen/OpenHornet/assets/2449496/38ddb045-6b1d-4041-8671-a0ef26d883a4)

### 3.2. SVG Files
1. `Utilities Tab > Export to Shaper`
2. Select `Advanced` checkbox and `Single Solid Body` for Input type.
3. Select the "top" face of the part.
    - This will automatically orient the SVG with the selected face to the Z+ plane.
  ![image](https://github.com/jrsteensen/OpenHornet/assets/2449496/ceadd83b-8184-4fa7-9fb9-121f2253eaaa)
4. Click `OK` and navigate to the proper folder in your forked repo's `Release` folder.
    - If the manufacturing folder has not yet been created in the drawing's folder, create it now. All manufacturing files for this assembly will go directly into this folder.
5. Name the SVG per the [build package requirements](https://github.com/jrsteensen/OpenHornet/wiki/build-package-requirements#svg-files) and click `Save`.
6. Hide the part by right clicking on it in the browser, and selecting `Hide`. (NOTE: It's important to do it this way so you hide the component instead of the body.)
7. Select the next part, and repeat the process from step 3.2.1. Repeat this cycle until all 2D flat parts have been completed for this assembly.

#### 3.2.a Parts with warning stripes
1. For some reason, the parts with the yellow warning stripes do not export the warning stripes using this method. 
  1. First, generate the SVG per 3.1.
  2. Generate a second SVG by selecting `Faces` for the `Input Type` then selecting the faces of all the warning stripes.
  3. Use [inkscape](https://inkscape.org/release/inkscape-1.2.2/windows/64-bit/msi/dl/) or similar vector graphics editing program to manually insert the warning stripes to the correct location.

#### 3.2.b MDF parts with angled edge cuts
> ### ℹ️ NOTE
> Only 7 parts of the pit should meet this criteria: The 4X canopy rails (L/R Console and LIP,) 2X L/R Console Internal Aft Bulkheads, and the Center Tub Internal Wall
1. These parts may not provide a large enough base if the apparent "top" face is selected.
2. Instead, select whichever face provides a full stock material length as the Z+ face.
3. If a face that is not the top face as oriented when assembled is used, note the orientation of the model in the file name (i.e. `_BOTTOM_FACE_` in the description after the initial name.

#### 3.2.c Bent flat parts
> ### ℹ️ NOTE
> Only 5X parts of this pit should meet this criteria: L/R skins of the seat bucket, the cover below the headrest, L/R internal skins between the L/R consoles and LIP. The external skins and seat bucket back skin will be simply built to fit, and not be given a dimensioned flat pattern at this time.
1. TBD

#### 3.2.d Parts with Countersunk (CSK) holes
> ### ⚠️ CAUTION
> Shaper Export utility cuts a hole based on the CSK size. We want just the center drill with the intent being the user does the CSK after.
> Again, ensure you are `READ-ONLY FOR ME`!
    ![image](https://github.com/jrsteensen/OpenHornet/assets/2449496/ec031c39-0116-4ef8-b72c-d8b04e965394)
1. Hide the HW in all CSK holes.
    ![image](https://github.com/jrsteensen/OpenHornet/assets/2449496/f4adce27-9455-4ee6-9030-1b0422b80ed6)  
2. Select the inside surface of the CSKs.
    ![image](https://github.com/jrsteensen/OpenHornet/assets/2449496/1d9f2da1-ff17-4ed2-b83d-0afb350785c8)
3. Press the `delete` key.
    ![image](https://github.com/jrsteensen/OpenHornet/assets/2449496/dfc342b9-a135-4434-bf08-b3a835924fcc)
4. Repeat for all CSK holes.
5. Export the part per normal starting at step 3.2.1

### 3.3. 3MF Files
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
5. Select the next part, and repeat the process from step 3.3.1. Repeat this cycle until all 3D printed parts have been completed for this assembly.

### 3.4. STEP files
1. Right-click on the part in the model and select `Find in Browser`
2. Left-click on the body of the part in the browser.
    ![image](https://github.com/jrsteensen/OpenHornet/assets/2449496/1ccd0643-c4db-4a92-ae6d-79f713dd6394)
3. Select `File>Export...`
4. In the Export Dialog:
    1. Name STEP file IAW [build package requirements](https://github.com/jrsteensen/OpenHornet/wiki/Build-Package-Requirements#step-files).
    2. Navigate to the proper folder in your forked repo's `Release` folder.
      - If the manufacturing folder has not yet been created in the drawing's folder, create it now. All manufacturing files for this assembly will go directly into this folder.
    3. Click `Export`
5. Hide the part by right clicking on it in the browser, and selecting `Hide`. (NOTE: It's important to do it this way so you hide the component instead of the body.)
6. Select the next part, and repeat the process from step 3.4.1. Repeat this cycle until all 3D printed parts have been completed for this assembly.

### 3.5. Decal (PDF) files
1. Identify that a decal is required from the drawing (i.e. `-9XXX` part number`)
2. Find the decal's .PDF file in the correct artwork>end item folder (i.e. OpenHornet>artwork>Left Console)
3. Copy it to the proper folder in your forked repo's `Release` folder.

## 4. Self-Review
1. Verify against drawing parts list that all the relevant manufacturing files have been created.
1. Open each SVG in your browser and compare against part to ensure it appears the same and its filename is correct.
1. Open each 3MF in a slicer of your choice and verify geometry matches F360 model and its filename is correct.
1. Open each STEP in a STEP file viewer of your choice and verify geometry matches F360 model and its filename is correct.

## 5. Submission
1. Complete steps 5 thru 8 of the [Contributing Wiki Page](Contributing)
    1. Create a github PR against the beta 1 branch with the manufacturing files located in correct location of the release folder.
    1. Reference the applicable issue in the PR by typing the `#<issue number>` in the body.
    1. Request a review of the PR.