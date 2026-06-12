# SynBioSuite Tutorial: Test

This tutorial completes the handoff from **Build** to **Test**.

You will:

1. Finish the Build stage by creating a **Strain** record.
2. Create a **Sample Design** that describes what will be tested.
3. Create a **Study** that describe the experiments linked to measurement data.

All by downloading, filling, and uploading the required Excel templates.

By the end of this page, you should have:

- One Strain workbook imported into SynBioSuite and uploaded to SynBioHub.
- One Sample Design workbook imported into SynBioSuite and uploaded to SynBioHub.
- One Study Metadata workbook imported into SynBioSuite and uploaded to SynBioHub.
- One Study file on SynBioSuite created from those files.

> [!IMPORTANT]
> Strain creation is listed under **Build** in SynBioSuite. It appears in this Test tutorial because it is the final Build artifact needed before you can describe samples and create a study.

---

## Contents

1. [Before you begin](#1-before-you-begin)
2. [Finish Build: create the strain record](#2-finish-build-create-the-strain-record)
3. [Create the sample design](#3-create-the-sample-design)
4. [Create the study metadata](#4-create-the-study-metadata)
5. [Create and upload the study](#5-create-and-upload-the-study)
6. [Final checklist](#6-final-checklist)

---

## 1. Before you begin

You should already have completed the earlier tutorial stages:

- **Resources:** parts, chassis, media, chemicals, and other reusable resources have been imported.
- **Design:** the sc2 design has been created.
- **Build:** the sc2 plasmids have been created, annotated, saved, and uploaded.

You will also need:

- Chrome or another Chromium-based browser.
- Access to the same local SynBioSuite working folder used in the earlier tutorial pages.
- SynBioHub credentials.
- The blank Excel templates for:
  - Strains (Filled version)
  - Sample Designs (Filled version)
  - Study Metadata (Filled version)

> [!TIP]
> Use the same SynBioHub instance and collection style that you used in the Resources and Build tutorials so you have access to the linked components.
---

## Best Practice: names are for people, IDs are for links

SynBioSuite uses IDs to connect one workbook row to another workbook row.

Use **human-readable names** to help people understand the object.

Use **stable IDs** when one object needs to refer to another object.

Feel free to improve our suggestions.

For example:

| Thing | Human-readable name | Stable ID example |
|---|---|---|
| Strain | sc2 engineered E. coli strain | `sc2_strain` |
| Sample design | sc2 four-condition test | `sc2_sample_design` |
| Study | sc2 induction response study | `sc2_test_study` |
| Condition | No IPTG, no Ara | `sc2_cond_00` |
| Sample | sc2 condition 00 replicate 1 | `sc2_cond_00_r1` |

> [!WARNING]
> IDs must match exactly. `sc2_strain`, `SC2_strain`, and `sc2-strain` are three different IDs.

---

## Excel workbook rules

For every Excel template in this tutorial:

1. Fill only the visible data-entry sheets.
2. Do not delete sheets.
3. Do not rename sheets.
4. Do not overwrite formula cells.
5. Do not edit hidden columns unless the template specifically tells you to.
6. Leave optional fields blank if you do not know the correct value.
7. Save the file before returning to SynBioSuite.
8. Keep the file as `.xlsx` or `.xlsm`.

> [!TIP]
> A blank optional field is usually better than an invented value.

---

## 2. Finish Build: create the strain record

A strain describes the biological organism that will be tested. In this tutorial, the strain should connect the chassis (host strain) to the built plasmids from the Build stage.

### 2.1 Open the Build activity

1. Open SynBioSuite in Chrome.
2. Open the same local working folder used in the previous tutorial pages.
3. In the left sidebar, select **Build**.
4. Find the section called **Strains**.

You should see a Strains area where strain workbooks can be downloaded, imported, or opened.

### 2.2 Download the blank Strain template

1. In **Build > Strains**, download the blank Strain Excel template.
2. Save the file in your tutorial working folder.
3. Rename the file using a clear name.

Suggested filename:

```text
MD5_sc2_strains.xlsx
```

> [!NOTE]
> The filename helps you find the workbook on your computer. The IDs inside the workbook are what SynBioSuite uses to connect objects.

### 2.3 Fill the Strain workbook

Open the Strain workbook in Excel.

Start with the welcome or instructions sheet, if present. Fill any requested general information, such as:

| Field | Example value |
|---|---|
| Project or collection name | `MD5_sc2` |
| Author | Your name |
| Lab | Your lab or group |
| Description | `Strain records for the sc2 Build-to-Test tutorial.` |

Then go to the sheet where strains are entered.

Create one row for the strain that will be tested.

Use the exact column names in your template. The table below explains what each type of value should mean.

| Information type | What to enter |
|---|---|
| Strain ID | A stable ID, such as `sc2_strain` |
| Strain name | A human-readable name, such as `sc2 engineered E. coli strain` |
| Description | A short sentence explaining what the strain contains |
| Host or chassis | The exact chassis ID imported during Resources |
| Plasmids or build components | The exact plasmid IDs created during Build |
| Reference or citation | The paper, DOI, or source used for the strain or system |
| Notes | Any details needed to understand the strain |

Example row:

| Strain ID | Strain name | Host/chassis ID | Plasmid/build IDs | Description |
|---|---|---|---|---|
| `sc2_strain` | sc2 engineered E. coli strain | `ecoli_chassis_id_from_resources` | `plasmid_id_1; plasmid_id_2; plasmid_id_3; plasmid_id_4` | E. coli strain carrying the built sc2 circuit plasmids. |

> [!IMPORTANT]
> Replace the example chassis and plasmid IDs with the exact IDs from your Resources and Build workbooks.

### 2.4 Save and import the Strain workbook

1. Save the workbook in Excel.
2. Return to SynBioSuite.
3. In **Build > Strains**, import or upload the completed Strain workbook.
4. Select the file:

```text
MD5_sc2_strains.xlsx
```

5. Confirm the import.

### 2.5 Check the Strain import

After import, check that:

- The strain appears under **Build > Strains**.
- The displayed strain name is recognizable.
- The strain ID matches the ID used in the workbook.
- No error message appears.
- Any linked plasmids or chassis use the same IDs created earlier.

Do not continue to Sample Design until the strain record is visible in SynBioSuite.

---

## 3. Create the sample design

A sample design describes what biological samples will be tested. It should answer:

- Which strain is being tested?
- Which conditions are being tested?
- How many replicates are included?
- Which sample or well corresponds to each condition?
- What measurements will be collected?

For the sc2 tutorial, the design has four input combinations:

| Condition ID | IPTG | Ara |
|---|---:|---:|
| `sc2_cond_00` | low or absent | low or absent |
| `sc2_cond_10` | high or present | low or absent |
| `sc2_cond_01` | low or absent | high or present |
| `sc2_cond_11` | high or present | high or present |

Use the concentrations or units specified by your experimental protocol if they are known. If the tutorial uses only logical input states, use clear values such as `low`, `high`, `absent`, or `present`.

---

### 3.1 Open the Test activity

1. In SynBioSuite, select **Test** from the left sidebar.
2. Find the section called **Sample Designs**.

You should see a Sample Designs area where sample design workbooks can be downloaded, imported, or opened.

### 3.2 Download the blank Sample Design template

1. In **Test > Sample Designs**, download the blank Sample Design Excel template.
2. Save the file in your tutorial working folder.
3. Rename the file using a clear name.

Suggested filename:

```text
MD5_sc2_sample_design.xlsx
```

### 3.3 Fill the Sample Design workbook

Open the Sample Design workbook in Excel.

Start with the welcome or instructions sheet, if present.

Use the exact column names in the workbook. The following table explains the information that must be represented.

| Information type | What to enter |
|---|---|
| Sample Design ID | A stable ID, such as `sc2_sample_design` |
| Sample Design name | A human-readable name, such as `sc2 four-condition sample design` |
| Strain ID | The exact Strain ID from the Strain workbook |
| Condition ID | A stable ID for the test condition |
| Sample ID | A stable ID for each physical sample |
| Replicate | Replicate number, such as `1`, `2`, or `3` |
| Well or location | Plate well, tube ID, or other sample location |
| Measurements | What will be measured, such as fluorescence, OD600, or plate reader output |

A simple three-replicate example is shown below.

| Sample ID | Strain ID | Condition ID | IPTG | Ara | Replicate | Well |
|---|---|---|---|---|---:|---|
| `sc2_cond_00_r1` | `sc2_strain` | `sc2_cond_00` | absent | absent | 1 | A01 |
| `sc2_cond_00_r2` | `sc2_strain` | `sc2_cond_00` | absent | absent | 2 | A02 |
| `sc2_cond_00_r3` | `sc2_strain` | `sc2_cond_00` | absent | absent | 3 | A03 |
| `sc2_cond_10_r1` | `sc2_strain` | `sc2_cond_10` | present | absent | 1 | B01 |
| `sc2_cond_10_r2` | `sc2_strain` | `sc2_cond_10` | present | absent | 2 | B02 |
| `sc2_cond_10_r3` | `sc2_strain` | `sc2_cond_10` | present | absent | 3 | B03 |
| `sc2_cond_01_r1` | `sc2_strain` | `sc2_cond_01` | absent | present | 1 | C01 |
| `sc2_cond_01_r2` | `sc2_strain` | `sc2_cond_01` | absent | present | 2 | C02 |
| `sc2_cond_01_r3` | `sc2_strain` | `sc2_cond_01` | absent | present | 3 | C03 |
| `sc2_cond_11_r1` | `sc2_strain` | `sc2_cond_11` | present | present | 1 | D01 |
| `sc2_cond_11_r2` | `sc2_strain` | `sc2_cond_11` | present | present | 2 | D02 |
| `sc2_cond_11_r3` | `sc2_strain` | `sc2_cond_11` | present | present | 3 | D03 |

> [!NOTE]
> Your template may use separate sheets for conditions, samples, plates, or measurements. If so, enter the same information on the appropriate sheets instead of forcing it into one table.

### 3.4 Save and import the Sample Design workbook

1. Save the workbook in Excel.
2. Return to SynBioSuite.
3. In **Test > Sample Designs**, import or upload the completed Sample Design workbook.
4. Select the file:

```text
MD5_sc2_sample_design.xlsx
```

5. Confirm the import.

### 3.5 Check the Sample Design import

After import, check that:

- The sample design appears under **Test > Sample Designs**.
- The Sample Design ID is visible or recoverable.
- The Strain ID matches the Strain ID created in the previous section.
- Each sample has a unique Sample ID.
- Each replicate is clearly labeled.
- No error message appears.

Do not continue to Study Metadata until the sample design is visible in SynBioSuite.

---

## 4. Create the study metadata

Study metadata describes the experiment as a whole. It tells another researcher what the study is, who performed it, what samples were used, and how the study should be interpreted.

### 4.1 Open Study Metadata

1. In SynBioSuite, select **Test**.
2. Find the section called **Metadata** or **Study Metadata**.

You should see a metadata area where study metadata workbooks can be downloaded, imported, or opened.

### 4.2 Download the blank Study Metadata template

1. In **Test > Metadata**, download the blank Study Metadata Excel template.
2. Save the file in your tutorial working folder.
3. Rename the file using a clear name.

Suggested filename:

```text
MD5_sc2_study_metadata.xlsx
```

### 4.3 Fill the Study Metadata workbook

Open the Study Metadata workbook in Excel.

Start with the welcome or instructions sheet, if present.

Use the exact column names in your template. The following table explains the information that should be included.

| Information type | Example value |
|---|---|
| Study ID | `sc2_test_study` |
| Study name | `sc2 induction response study` |
| Description | `Test study for the sc2 circuit under four IPTG/Ara input conditions.` |
| Project or collection | `MD5_sc2` |
| Researcher | Your name |
| Lab or organization | Your lab or organization |
| Contact email | Your email |
| Date | Date of the experiment or planned experiment |
| Strain ID | `sc2_strain` |
| Sample Design ID | `sc2_sample_design` |
| Assay or measurement | Plate reader fluorescence and growth, if applicable |
| Instrument | Instrument name, if known |
| Protocol | Protocol name, URL, DOI, or short description |
| Notes | Any details needed to reproduce or interpret the study |

> [!IMPORTANT]
> The Study Metadata workbook should refer to the Sample Design by its ID, not just by the Excel filename.

### 4.4 Save and import the Study Metadata workbook

1. Save the workbook in Excel.
2. Return to SynBioSuite.
3. In **Test > Metadata** or **Test > Study Metadata**, import or upload the completed metadata workbook.
4. Select the file:

```text
MD5_sc2_study_metadata.xlsx
```

5. Confirm the import.

### 4.5 Check the Study Metadata import

After import, check that:

- The metadata file appears under **Test > Metadata** or **Test > Study Metadata**.
- The Study ID is correct.
- The Sample Design ID matches the Sample Design workbook.
- The Strain ID matches the Strain workbook.
- No error message appears.

---

## 5. Create and upload the study

A Study object connects the study metadata, and optionally experimental results or plate reader outputs, into one uploadable record.

In this tutorial, the Study Metadata workbook is required. Results and plate reader output can be added later if they are not available yet.

---

### 5.1 Open Studies

1. In SynBioSuite, select **Test**.
2. Find the section called **Studies**.
3. Create a new Study.

Suggested Study filename:

```text
MD5_sc2_test_study.xdc
```

### 5.2 Add files to the Study

The Study creation panel should ask for study-related files.

Add the files in this order:

1. **Study Metadata**  
   Add the completed metadata workbook:

   ```text
   MD5_sc2_study_metadata.xlsx
   ```

2. **Experimental Results**  
   Add this only if you already have a completed results workbook.

3. **Plate Reader Output**  
   Add this only if you already have plate reader output.

> [!IMPORTANT]
> Study Metadata is required. Experimental Results and Plate Reader Output are optional at this point unless the tutorial instructor has provided them.

After adding the Study Metadata file, continue to the next step in the Study creation panel.

---

### 5.3 Choose or create a collection

When prompted for collection information, use a clear collection name and description.

Example:

| Field | Example value |
|---|---|
| Collection ID | `MD5_sc2_test` |
| Collection name | `MD5 sc2 Test Study` |
| Description | `Test study for the sc2 circuit, including strain, sample design, and study metadata.` |

Use the same SynBioHub instance used earlier in the tutorial.

---

### 5.4 Upload the Study

1. Confirm that the selected SynBioHub instance is correct.
2. Confirm that you are logged in.
3. Choose the upload option.

Use:

- **Upload to SynBioHub** if you are uploading only Study Metadata.
- **Upload to SynBioHub and/or Flapjack** if you are also uploading Experimental Results or Plate Reader Output and the tutorial instructor has asked you to use Flapjack.

4. Start the upload.
5. Wait for the upload to finish.
6. Check for a success message.

> [!WARNING]
> Do not close the browser tab while the upload is running.

---

### 5.5 Check the Study upload

After upload, check that:

- The Study remains visible under **Test > Studies**.
- The uploaded collection has the expected name.
- The Study Metadata file is associated with the Study.
- Any results or plate reader files, if uploaded, are associated with the same Study.
- No error message appears.

If the upload fails, check:

- You are logged into the correct SynBioHub instance.
- The Study Metadata workbook was saved before upload.
- The Study ID, Sample Design ID, and Strain ID match exactly.
- The required fields in the template are filled.
- You did not rename sheets or overwrite formula columns in the workbook.

---

## 6. Final checklist

Before leaving the Test stage, confirm the following.

### Build handoff

- [ ] A Strain workbook was created.
- [ ] The Strain workbook was imported under **Build > Strains**.
- [ ] The Strain ID is stable and readable.
- [ ] The Strain record refers to the correct chassis or host.
- [ ] The Strain record refers to the correct built plasmids or build components.

### Sample design

- [ ] A Sample Design workbook was created.
- [ ] The Sample Design workbook was imported under **Test > Sample Designs**.
- [ ] The Sample Design refers to the correct Strain ID.
- [ ] Each condition has a clear Condition ID.
- [ ] Each sample has a unique Sample ID.
- [ ] Replicates are labeled clearly.
- [ ] Plate wells or sample locations are included if the experiment uses them.

### Study metadata

- [ ] A Study Metadata workbook was created.
- [ ] The Study Metadata workbook was imported under **Test > Metadata** or **Test > Study Metadata**.
- [ ] The Study has a stable Study ID.
- [ ] The Study Metadata refers to the correct Sample Design ID.
- [ ] The Study Metadata refers to the correct Strain ID.
- [ ] Contact, date, protocol, and measurement information are included where known.

### Study creation and upload

- [ ] A Study object was created under **Test > Studies**.
- [ ] Study Metadata was added to the Study.
- [ ] Experimental Results were added if available.
- [ ] Plate Reader Output was added if available.
- [ ] The Study was uploaded to the correct SynBioHub instance or prepared for upload.
- [ ] The uploaded collection name and description are understandable.

---

## Troubleshooting

### SynBioSuite cannot find my file

Check that the file is saved in the local working folder that SynBioSuite opened through Chrome.

### The upload fails

Check that:

- You are logged into SynBioHub.
- You selected the correct SynBioHub instance.
- The workbook is saved.
- The workbook is still `.xlsx` or `.xlsm`.
- Required fields are not blank.
- IDs match exactly across Strain, Sample Design, and Study Metadata.

### My strain does not appear in the Sample Design step

Check that the Strain workbook was imported under **Build > Strains** before starting the Sample Design.

### My Sample Design does not appear in the Study step

Check that the Sample Design workbook was imported under **Test > Sample Designs** before creating Study Metadata or the Study.

### I do not have results yet

You can create the Study with Study Metadata first. Add Experimental Results and Plate Reader Output later when they are available.

---

## Suggested files created in this tutorial

| File | Purpose |
|---|---|
| `MD5_sc2_strains.xlsx` | Strain workbook |
| `MD5_sc2_sample_design.xlsx` | Sample Design workbook |
| `MD5_sc2_study_metadata.xlsx` | Study Metadata workbook |
| `MD5_sc2_test_study.xdc` | Study object |

---
