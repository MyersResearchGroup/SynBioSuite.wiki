# SBOLCanvas Tutorial: Modelling and Simulating the sc2 Subcircuit

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image62.png" alt="SynBioSuite banner" width="660"><br>
  <img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image42.png" alt="SBOLCanvas banner" width="660">
</p>

<p align="center"><em>Tutorial author: Hatem Abdelrahman<br>BME PhD Student, University of Colorado Boulder<br>IWBDA 2026</em></p>

## Contents

1. [Introduction to the sc2 subcircuit of the MD5-hashing genetic circuit](#1--introduction-to-the-sc2-subcircuit-of-the-md5-hashing-genetic-circuit)
2. [Getting started with SBOLCanvas](#2--getting-started-with-sbolcanvas)
3. [Modelling the sc2 subcircuit on SBOLCanvas](#3--modelling-the-sc2-subcircuit-on-sbolcanvas)
   - [3.1 Creating transcriptional units on SBOLCanvas](#31-creating-transcriptional-units-on-sbolcanvas)
   - [3.2 Creating protein production, degradation reactions, and regulatory interactions](#32-creating-protein-production-degradation-reactions-and-regulatory-interactions-repression-and-induction-between-promoters-and-repressors)
   - [3.3 Importing components (genetic parts) from SynBioHub to SBOLCanvas](#33-importing-components-genetic-parts-from-synbiohub-to-sbolcanvas)
   - [3.4 Creating events for the addition/withdrawal of input inducer molecules](#34-creating-events-for-the-additionwithdrawal-of-input-inducer-molecules-to-simulate-circuit-behavior)
4. [Simulating circuit behavior on SynBioSuite Model Analysis (iBioSim backend)](#4--simulating-circuit-behavior-on-synbiosuite-model-analysis-ibiosim-backend)
   - [4.1 Running ODE simulations of sc2 subcircuit design](#41-running-ode-simulations-of-sc2-subcircuit-design)
   - [4.2 Analysis of circuit behavior using model simulation](#42-analysis-of-circuit-behavior-using-model-simulation)
5. [Uploading sc2 circuit design to SynBioHub](#5--uploading-sc2-circuit-design-to-synbiohub)

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image64.png" alt="sc2 subcircuit overview" width="810"></p>

---

## 1- Introduction to the sc2 subcircuit of the MD5-hashing genetic circuit

In this tutorial, we will learn how to model and simulate a combinatorial genetic logic circuit consisting of a NOT gate and a NOR gate connected in series such that the NOT gate inverts one of the inputs of the two-input NOR gate.

This circuit takes two chemical inducers (IPTG and Ara) as circuit inputs, performs boolean logic operations using transcriptional repressors and their cognate promoters, and then produces two small diffusible molecules (DAPG and OC6) as circuit outputs. OC6 is the output of the NOR gate while DAPG is the output of the NOT gate and is also one of the inputs of the NOR gate.

This circuit, also called sc2 subcircuit, is part of a larger multicellular genetic logic circuit created by Voigt's lab at MIT using the CelloCAD tool, which genetically implements a 2-bit version of the MD5 hashing algorithm using 110 NOT and NOR gates partitioned across 66 communicating Escherichia coli cells [1].

> **[1]** Padmakumar, J.P., Sun, J.J., Cho, W. *et al.* **Partitioning of a 2-bit hash function across 66 communicating cells.** *Nat Chem Biol* **21**, 268–279 (2025). https://doi.org/10.1038/s41589-024-01730-1

### Sc2 subcircuit wiring diagram

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image50.png" alt="sc2 subcircuit wiring diagram" width="816"></p>

| NOT Gate | NOR gate |
|:--------:|:--------:|
| <img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image21.png" alt="NOT gate" width="314"> | <img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image74.png" alt="NOR gate" width="293"> |

### Steady-state behavior of sc2 subcircuit

<table align="center"><tr>
<td><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image56.png" alt="Communication from E. coli sc2 to receiver cells" width="456"></td>
<td><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image14.png" alt="Inputs and DAPG/OC6 outputs truth table" width="472"></td>
</tr></table>

<table align="center"><tr>
<td><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image72.png" alt="Fluorescent reporter output" width="382"></td>
<td><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image54.png" alt="Inputs and YFP reporter truth table" width="449"></td>
</tr></table>

### Genetic implementation of the sc2 subcircuit

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image25.png" alt="Genetic implementation of the sc2 subcircuit" width="915"></p>

### Genetic parts

1. Promoters: pTac, pBAD, pJR7, and pJR11
2. Ribonuclease sites (ribozyme insulators): PlmJ, SarJ, and RiboJ
3. Ribosome binding sites: Rj72, Rj111, B0034, and CHRBS3c
4. CDSs:
   1. Transcriptional repressors: LacI, AraC, jr7 and jr11
   2. Fluorescent reporter: yfp
   3. Output biosynthesis enzymes: luxI, phlA, phlC, phlB, phlD
5. Terminators: DT36, D19, DT65, and B0015

pTac and pBAD are the input inducible promoters that fire only in the presence of IPTG and Ara inducers, respectively.  LuxI is an autoinducer synthase enzyme responsible for synthesizing the output signaling molecule: OC6 (N-(3-oxohexanoyl)-L-homoserine lactone) while the enzymes phlA, phlC, phlB, phlD are responsible for synthesizing the other output molecule: 2,4-diacetylphloroglucinol (2,4-DAPG).

Please note that the rest of the parts shown in the diagram belong to the backbone and will not be used to create the sc2 subcircuit as they do not participate in circuit interactions. Please also note that LacI and AraC are not explicitly shown in the diagram above. However, as we will learn later in this tutorial, they should be explicitly represented during circuit modelling on SBOLCanvas. More precisely, we will represent their complexes with the input inducers (IPTG-LacI and Ara-AraC).

---

## 2- Getting started with SBOLCanvas

Quick notes before we start the tutorial to avoid any issues:

1. Please use Google Chrome browser for this tutorial (Safari/Firefox are not supported)
2. Create a folder on your computer for the circuit design and name it "sc2"

Let's get started!

1. Go to https://synbiosuite.org/ and click on "Use my local file system through Chrome".

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image67.png" alt="SynBioSuite landing page - Use my local file system through Chrome" width="800"></p>

2. Go to the "Design" tab on the side toolbar and click "Open Folder"

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image70.png" alt="Design tab - Open Folder" width="1254"></p>

And select the folder you created earlier: "sc2"

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image58.png" alt="Selecting the sc2 folder" width="987"></p>

3. Once you open the "sc2" folder, click on "New Design" to open SBOLCanvas from SynBioSuite (name the new design: sc2).

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image28.png" alt="New Design in SynBioSuite" width="417"></p>

Your screen should now look like this:

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image10.png" alt="SBOLCanvas opened from SynBioSuite" width="803"></p>

Let's take a moment to familiarize ourselves with the SBOLCanvas UI. https://sbolcanvas.org/tutorial

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image52.png" alt="SBOLCanvas UI overview" width="1003"></p>

---

## 3- Modelling the sc2 subcircuit on SBOLCanvas

To model the sc2 genetic circuit on SBOLCanvas, we will use the glyphs on the left side glyph menu to represent the genetic parts and their regulatory interactions. Please take a moment to familiarize yourself with the glyphs by hovering the cursor over some of them to see what genetic part/interaction they represent. We will also learn how to import genetic parts from SynBioHub to SBOLCanvas and how to create "events" to represent the addition/withdrawal of circuit inputs which will be later used for circuit simulations.

### 3.1 Creating transcriptional units on SBOLCanvas

First, we will build 6 transcriptional units (TUs).  To compose a TU, we need to click on each of the following glyphs consecutively:

1. a DNA backbone: <img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image43.png" alt="DNA backbone glyph" width="77" style="vertical-align:middle">
2. a promoter: <img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image20.png" alt="Promoter glyph" width="60" style="vertical-align:middle">
3. a ribonuclease site (RS) (also called ribozyme insulator): <img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image59.png" alt="Ribonuclease site (ribozyme insulator) glyph" width="54" style="vertical-align:middle">
4. a ribosome binding site (RBS) <img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image9.png" alt="Ribosome binding site (RBS) glyph" width="68" style="vertical-align:middle">
5. a coding sequence (CDS): <img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image33.png" alt="Coding sequence (CDS) glyph" width="80" style="vertical-align:middle">
6. a terminator: <img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image24.png" alt="Terminator glyph" width="64" style="vertical-align:middle">

Repeat the TU creation process for the first five transcriptional units. Each one should look like this:

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image38.png" alt="A single transcriptional unit" width="800"></p>

The last (sixth) TU is polycistronic so we need to modify the TU creation process so that we have three RBS-CDS pairs instead of one RBS-CDS pair. This TU should look like this:

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image60.png" alt="Building the polycistronic transcriptional unit" width="800"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image7.png" alt="Building the polycistronic transcriptional unit" width="800"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image6.png" alt="Building the polycistronic transcriptional unit" width="800"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image13.png" alt="Building the polycistronic transcriptional unit" width="800"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image66.png" alt="Building the polycistronic transcriptional unit" width="800"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image53.png" alt="Building the polycistronic transcriptional unit" width="800"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image12.png" alt="Polycistronic transcriptional unit with three RBS-CDS pairs" width="800"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image11.png" alt="Polycistronic transcriptional unit detail" width="800"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image23.png" alt="Polycistronic transcriptional unit detail" width="800"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image4.png" alt="Polycistronic transcriptional unit detail" width="590"></p>

So far we have built 6 transcriptional units and your Canvas should now look similar to this:
To avoid any confusion, please make sure to follow the same order of the TUs from top to bottom as shown in the genetic implementation diagram of the sc2 subcircuit in the introduction section:

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image57.png" alt="Canvas with all six transcriptional units" width="660"></p>

### 3.2 Creating protein production, degradation reactions, and regulatory interactions (repression and induction) between promoters and repressors

So far, we have built 6 transcriptional units. Now, we need to represent the production and degradation of the proteins encoded by each TU. We also need to represent the repression/induction of the promoters of these TUs by repressor proteins and chemical inducers, respectively.

1. For each CDS, we will create:

**1.1-** a macromolecule species to represent the encoded protein (transcriptional repressors, fluorescent protein, and output enzymes). In case the same protein is encoded by multiple CDSs, we should create ONLY ONE macromolecule species to represent that protein. For example, jr11 repressor is encoded by two CDSs so we create only one protein (macromolecular species) to represent it.

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image47.png" alt="Macromolecule (protein) species glyph" width="91" style="vertical-align:middle">

In order to connect a CDS to its encoded protein (macromolecular species), we need to create a genetic production reaction as shown in step 2.

**1.2-** a genetic production reaction to represent the transcription/translation process from that CDS.

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image35.png" alt="Genetic production reaction glyph" width="80" style="vertical-align:middle">

To do this, you need to co-select CDS and its corresponding protein species from above. Once both are selected, click on the Process glyph "solid arrow" which from the molecular interactions section of the glyph menu to add it to the circuit diagram. The Process glyph has the genetic production as the default interaction type.  You can confirm this interaction, by dragging around the CDS or protein species where the arrow should follow along. Please note, you should select the CDS first then the protein before clicking on Process interaction glyph otherwise you will run into an error.

**1.3-** a protein degradation reaction for each macromolecule species/protein. To do this, you just need to click on the protein species to select it and then click on the degradation arrow from the left side panel (in the molecular interactions of the glyph menu).

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image48.png" alt="Protein degradation reaction glyph" width="118" style="vertical-align:middle">

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image39.png" alt="Creating production and degradation reactions" width="800"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image29.png" alt="Creating production and degradation reactions" width="800"></p>

Repeat the above steps for each CDS and until each CDS looks like this:

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image15.png" alt="Completed CDS with production and degradation reactions" width="462"></p>

So far we have built 6 TUs and represented the production and degradation reactions of their encoded proteins. Your circuit diagram should now look similar to this:

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image22.png" alt="Circuit diagram with all production and degradation reactions" width="746"></p>

The next step is to link these proteins (transcriptional repressors) to their cognate promoters by adding the repression interactions to the circuit diagram. But before we start adding any regulatory interactions, let's take a moment to import the genetic parts for all the 6 TUs and their encoded proteins from SynBioHub using the "Import Component" from the "Info Menu" of each genetic part (you need to select the part first to view its Info Menu). The detailed steps/screenshots for importing parts from SynBioHub are shown in section 3.3. Your screen should now looks like this:

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image1.png" alt="Circuit before importing parts from SynBioHub" width="634"></p>

After importing parts from SynBioHub, we will use the "Design Menu" of each part to color code the CDS and protein species of each repressor and its cognate promoter to guide us when connecting them together using the repression/inhibition interaction glyph. For example, jr11 CDS produces j11_protein which represses the PJR11 promoter so we give them the same color (blue). In the "Design Menu", for the CDS/proteins we need to change the color in "Fill" while for promoters we change the color in "Stroke".

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image51.png" alt="Color coding components in the Design Menu" width="660"></p>

So far, we have created 6 TUs and their encoded protein species. We also created the production and degradation reactions of each protein. We also imported genetic parts from SynBioHub and color coded the CDS/protein species of each repressor and their cognate promoters to guide us while connecting them. Now, we are ready to create regulatory interactions between each repressor and its cognate promoter. Your screen should now look like this:

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image44.png" alt="Color coded circuit ready for regulatory interactions" width="653"></p>

2. For each promoter we need to create the repression/induction reactions as follows:

Except for pTac and pBAD promoters, we will create a repression interaction between each transcriptional repressor ( jr7 and jr11) and its cognate promoter (pJR7 and pJR11) using the inhibition glyph from the molecular interactions section of the glyph menu. To do this, we need to co-select the transcriptional repressor and its cognate promoter by holding the CMD key on MacOS or Ctrl key on Win.  Please make sure to select the repressor protein species first before selecting the promoter otherwise you would run into an error when creating the interaction.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image26.png" alt="Creating a repression interaction between repressor and promoter" width="880"></p>

For the two input inducible promoters (pTac and pBAD), we will create stimulation interactions to represent IPTG and Ara inductions, respectively. But first we need to create two complex species to represent the inducer-repressor complexes (IPTG-LacI and Ara-AraC). For simplicity, we will name the IPTG-LacI complex as just "IPTG" and the Ara-AraC complex as just "Ara".

To represent induction, we need to select each complex and its cognate promoter simultaneously and click on the stimulation reaction glyph. You should select the complex first before selecting the cognate promoter before clicking on the Stimulation interaction glyph (otherwise you will run into an error).

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image75.png" alt="Creating a stimulation interaction for induction" width="896"></p>

After adding the repression and induction interactions, now we have completely modelled  the sc2 subcircuit on SBOLCanvas and it should look like the screenshot below. The next step is to simulate this model on SynBioSuite to analyze its logical behavior. But before we do the simulation, we need to add "Events" to represent the addition and withdrawal of inducer molecules (IPTG and Ara) at different time points. Event creation is covered in section 3.4 of this tutorial.

This is the complete circuit diagram of the sc2 subcircuit

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image77.png" alt="Complete circuit diagram of the sc2 subcircuit" width="688"></p>

### 3.3 Importing components (genetic parts) from SynBioHub to SBOLCanvas

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image45.png" alt="Importing components from SynBioHub" width="570"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image61.png" alt="SynBioHub part import step" width="800"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image17.png" alt="SynBioHub part import step" width="800"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image41.png" alt="SynBioHub part import step" width="800"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image31.png" alt="SynBioHub part import step" width="800"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image69.png" alt="Imported part placed on the canvas" width="800"></p>

### 3.4 Creating events for the addition/withdrawal of input inducer molecules to simulate circuit behavior

Before we can simulate circuit behavior on SynBioSuite (using the iBioSim backend), we need first to represent the addition/withdrawal of inducer molecules (circuit inputs) over time. An event is used to assign specific values to target molecules after a specific delay time. For example, we can create an event to represent IPTG induction by setting IPTG concentration to 50 mM after a delay time of 4000 ms. We can also create another event to withdraw/washout IPTG by setting its concentration to 0 after a delay time of 8000 ms. We can set these event parameters using the Model Menu of the event as shown below.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image40.png" alt="Setting event parameters in the Model Menu" width="945"></p>

To find out what events should be created, we need to take a look at the truth table and take note of all the possible combinations of inputs (IPTG and Ara).

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image54.png" alt="Inputs and YFP reporter truth table" width="450"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image14.png" alt="Inputs and DAPG/OC6 outputs truth table" width="472"></p>

From the above truth table we can see that there are four possible input combinations:

1. IPTG low, Ara low
2. IPTG high, Ara low
3. IPTG low, Ara high
4. IPTG high, Ara high

Let's explain how to represent the above input combinations using events:

1. IPTG low, Ara low: No events are needed at the beginning of the simulation as both inputs are low by default assuming we started the simulation with 0 initial values for IPTG and Ara.

2. IPTG high, Ara low: We need to create only one event to set IPTG to high concentration (50 mM) after a delay time of 4000 ms (IPTG induction). No event is needed for Ara because it already exists in low initial concentration.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image76.png" alt="Event for IPTG induction" width="322"></p>

3. IPTG low, Ara high: We need to create two events to represent the withdrawal/washout of IPTG as well as the addition of Ara (Arabinose induction). For IPTG washout, we need to set IPTG concentration to 0 after a delay time of 8000 ms. For Ara induction, we need to set Ara concentration to 50 mM after a delay time of 8000 ms.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image8.png" alt="Events for IPTG washout and Ara induction" width="614"></p>

4. IPTG high, Ara high: We need to create only one event to represent IPTG induction by setting IPTG concentration to 50 mM after a delay time of 12000 ms. Please note that we do not have to create an Ara induction event because Ara is already high starting from the previous induction event  at 8000 ms.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image68.png" alt="Event for IPTG induction at high Ara" width="312"></p>

We are interested in measuring the time evolution of circuit response to not only the levels of the input inducers (high vs low) but also the transitions between different inducer levels (e.g. high to low vs low to high). It is important to verify circuit logic when both IPTG/Ara simultaneously transition from high to low states at the end of the simulation. For that, we need to create two additional events to represent the withdrawal/washout of both IPTG and Ara. To do so, we need to create two events to set IPTG and Ara to 0 after a time delay of 16000 ms.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image63.png" alt="Events for simultaneous IPTG and Ara washout" width="660"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image32.png" alt="Simulation timeline of induction and washout events" width="862"></p>

Now, we have completed sc2 subcircuit modelling on SBOLCanvas with all the events necessary for running circuit simulation on SynBioSuite. Your circuit model should now look like this:

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image36.png" alt="Completed sc2 model with all events" width="810"></p>

---

## 4- Simulating circuit behavior on SynBioSuite Model Analysis (iBioSim backend)

### 4.1 Running ODE simulations of sc2 subcircuit design

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image37.png" alt="Model Analysis setup in SynBioSuite" width="908"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image27.png" alt="Model Analysis setup in SynBioSuite" width="705"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image5.png" alt="Model Analysis simulation parameters" width="800"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image16.png" alt="Model Analysis simulation parameters" width="800"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image46.png" alt="Running the ODE simulation" width="800"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image34.png" alt="Running the ODE simulation" width="800"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image55.png" alt="Simulation in progress" width="822"></p>

### 4.2 Analysis of circuit behavior using model simulation

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image19.png" alt="Simulation output: yfp reporter" width="850"></p>

By comparing model prediction to experimental data, we can see yfp reporter is only produced in the presence of IPTG and absence of Ara (High IPTG, Low Ara) (4000 ms to 8000 ms).

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image49.png" alt="Simulation output: phlA and luxI proteins" width="850"></p>

By comparing model prediction to experimental data, we can see phlA_protein (and hence its output DAPG) is only produced in two input combinations: (Low IPTG, Low Ara) (first 4000 ms) and (Low IPTG, High Ara) (8000 ms to 12,000 ms). Similarly, luxI_protein (and hence its output OC6) is only produced in one input combination: High IPTG, Low Ara ( 4000 ms to 8000 ms).

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image30.png" alt="sc2 subcircuit simulation output" width="772"></p>

---

## 5- Uploading sc2 circuit design to SynBioHub

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image73.png" alt="Uploading the design to SynBioHub" width="928"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image65.png" alt="Uploading the design to SynBioHub" width="890"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image3.png" alt="Uploading the design to SynBioHub" width="800"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image2.png" alt="Uploading the design to SynBioHub" width="800"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image18.png" alt="Design uploaded to SynBioHub" width="800"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image71.png" alt="Design uploaded to SynBioHub" width="779"></p>
