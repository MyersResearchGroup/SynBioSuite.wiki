# SBOLCanvas Tutorial: Modelling and Simulating the sc2 Subcircuit

## Contents

1. Introduction to the sc2 subcircuit of the MD5-hashing genetic circuit.
2. Getting started with SBOLCanvas.
3. Modelling sc2 subcircuit on SBOLCanvas:
   - 3.1 Creating transcriptional units on SBOLCanvas
   - 3.2 Importing components (genetic parts) from SynbioHub to SBOLCanvas
   - 3.3 Creating molecular interactions on SBOLCanvas
   - 3.4 Creating events to represent the addition/withdrawal of input inducer molecules
4. Simulating sc2 subcircuit on SynbioSuite model analysis tool:
   - 4.1 Running ODE simulations of sc2 subcircuit design
   - 4.2 Analysis of circuit behavior using model simulation
5. Uploading sc2 subcircuit design to SynBioHub

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image25.png" alt="sc2 subcircuit design in SBOLCanvas" width="774">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image4.png" alt="sc2 subcircuit simulation output" width="700">

---

## 1- Introduction to the sc2 subcircuit of the MD5-hashing genetic circuit

In this tutorial, we will learn how to model and simulate a combinatorial genetic logic circuit consisting of a NOT gate and a NOR gate connected in series such that the NOT gate inverts one of the inputs of the two-input NOR gate.

This circuit takes two chemical inducers (IPTG and Ara) as circuit inputs, performs boolean logic operations using transcriptional repressors and their cognate promoters, and then produces two small diffusible molecules (DAPG and OC6) as circuit outputs. OC6 is the output of the NOR gate while DAPG is the output of the NOT gate and is also one of the inputs of the NOR gate.

This circuit, also called sc2 subcircuit, is part of a larger multicellular genetic logic circuit created by Voigt's lab at MIT using the CelloCAD tool, which genetically implements a 2-bit version of the MD5 hashing algorithm using 110 NOT and NOR gates partitioned across 66 communicating *Escherichia coli* cells [1].

> **[1]** Padmakumar, J.P., Sun, J.J., Cho, W. *et al.* **Partitioning of a 2-bit hash function across 66 communicating cells.** *Nat Chem Biol* **21**, 268–279 (2025). https://doi.org/10.1038/s41589-024-01730-1

### Sc2 subcircuit wiring diagram

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image47.png" alt="sc2 subcircuit wiring diagram" width="641">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image58.png" alt="NOT gate" width="286">
<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image10.png" alt="NOR gate" width="293">

**NOT Gate** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **NOR gate**

### Steady-state behavior of sc2 subcircuit

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image33.png" alt="Steady-state behavior of sc2 subcircuit" width="318">
<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image14.png" alt="Steady-state behavior of sc2 subcircuit" width="416">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image8.png" alt="Steady-state behavior of sc2 subcircuit" width="380">
<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image13.png" alt="Steady-state behavior of sc2 subcircuit" width="399">

### Genetic implementation of sc2 subcircuit

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image31.png" alt="Genetic implementation of sc2 subcircuit" width="659">

### Genetic parts

1. Promoters: pTac, pBAD, pJR7, and pJR11
2. Ribonuclease sites (ribozyme insulators): PImJ, SarJ, and RiboJ
3. Ribosome binding sites: Rj72, Rj111, B0034, and CHRBS3c
4. CDSs:
   1. Transcriptional repressors: LacI, AraC, jr7 and jr11
   2. Fluorescent reporter: yfp
   3. Output biosynthesis enzymes: luxI, phIA, phIC, phIB, phID
5. Terminators: DT36, D19, DT65, and B0015

pTac and pBAD are the input inducible promoters that fire only in the presence of IPTG and Ara inducers, respectively. LuxI is an autoinducer synthase enzyme responsible for synthesizing the output signaling molecule: OC6 (N-(3-oxohexanoyl)-L-homoserine lactone) while the enzymes phIA, phIC, phIB, phID are responsible for synthesizing the other output molecule: 2,4-diacetylphloroglucinol (2,4-DAPG).

Please note that the rest of the parts shown in the diagram belong to the backbone and will not be used to create the sc2 subcircuit as they do not participate in circuit interactions. Please also note that LacI and AraC are not explicitly shown in the diagram above. However, as we will learn later in this tutorial, they should be explicitly represented during circuit modelling on SBOLCanvas. More precisely, we will represent their complexes with the input inducers (IPTG-LacI and Ara-AraC).

---

## 2- Getting started with SBOLCanvas

Quick notes before we start the tutorial to avoid any issues:

1. Please use Google Chrome browser for this tutorial (Safari/Firefox are not supported)
2. Create a folder on your computer for the circuit design and name it "sc2"

Let's get started!

1. Go to https://synbiosuite.org/ and click on "Use my local file system through Chrome".

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image57.png" alt="SynBioSuite landing page - Use my local file system through Chrome" width="624">

2. Go to the "Design" tab on the side toolbar and click "Open Folder"

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image19.png" alt="Design tab - Open Folder" width="624">

And select the folder you created earlier: "sc2"

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image65.png" alt="Selecting the sc2 folder" width="624">

3. Once you open the "sc2" folder, click on "New Design" to open SBOLCanvas from SynbioSuite (name the new design: sc2).

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image32.png" alt="New Design in SynBioSuite" width="464">

Your screen should now look like this:

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image7.png" alt="SBOLCanvas opened from SynBioSuite" width="622">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image11.png" alt="SBOLCanvas UI overview" width="660">

Let's take a moment to get familiar with the SBOLCanvas UI. https://sbolcanvas.org/tutorial

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image66.png" alt="SBOLCanvas UI - toolbars" width="660">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image15.png" alt="SBOLCanvas UI - panels" width="660">

---

## 3- Modelling sc2 subcircuit on SBOLCanvas

To model the sc2 genetic circuit on SBOLCanvas, we will use the glyphs on the left side toolbar to represent the genetic parts and their regulatory interactions. Please take a moment to familiarize yourself with the glyphs by hovering over some of them to see what genetic part/interaction they represent. We will also learn how to import genetic parts from SynbioHub to SBOLCanvas and how to create "events" to represent the addition/withdrawal of circuit inputs which will be used later for circuit simulations.

### 3.1 Creating transcriptional units on SBOLCanvas

First, we will build **6 transcriptional units (TUs).** To compose a TU, you need to click on each of the following glyphs consecutively:

1. a DNA backbone:

   <img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image42.png" alt="DNA backbone glyph" width="77">

2. a promoter:

   <img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image23.png" alt="Promoter glyph" width="60">

3. a ribonuclease site (RS) (also called ribozyme insulator):

   <img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image52.png" alt="Ribonuclease site (ribozyme insulator) glyph" width="54">

4. a ribosome binding site (RBS)

   <img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image6.png" alt="Ribosome binding site (RBS) glyph" width="68">

5. a coding sequence (CDS):

   <img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image36.png" alt="Coding sequence (CDS) glyph" width="80">

6. a terminator:

   <img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image27.png" alt="Terminator glyph" width="64">

Repeat the TU creation process for the first five transcriptional units. Each one should look like this:

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image40.png" alt="A single transcriptional unit" width="561">

The last TU is polycistronic so we need to modify the TU creation process so that we have **three RBS-CDS pairs** instead of one RBS-CDS pair. This TU should look like this:

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image53.png" alt="Polycistronic transcriptional unit with three RBS-CDS pairs" width="624">

#### Creating protein production, degradation reactions, and regulatory interactions (repression and induction) between promoters and repressors

Second, we will represent the biochemical species and reactions/interactions involved in sc2 circuit by following these steps:

1. **For each CDS**, we will create:

   1. **a macromolecule species** to represent the encoded protein (transcriptional repressors, fluorescent protein, and output enzymes). In case the same protein is encoded by multiple CDSs, we should create ONLY ONE macromolecule species to represent that protein.

      <img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image45.png" alt="Macromolecule (protein) species glyph" width="91">

      In order to connect a CDS to its encoded protein (macromolecular species), we need to create a genetic production reaction as shown in step 2.

   2. **a genetic production reaction** to represent the transcription/translation process from that CDS.

      <img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image37.png" alt="Genetic production reaction glyph" width="80">

      To do this, you need to simultaneously select CDS and its corresponding protein species from above. Once both are highlighted, click on the genetic production arrow from the side panel to add it to the circuit diagram. You can confirm this interaction, by dragging around the CDS or protein species where the arrow should follow along.

   3. **a protein degradation reaction** for each macromolecule species. To do this, you just need to click on the protein species and then click on the degradation arrow from the left side panel.

      <img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image46.png" alt="Protein degradation reaction glyph" width="118">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image22.png" alt="Selecting CDS and protein species" width="548">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image54.png" alt="Creating a genetic production reaction" width="509">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image62.png" alt="Process interaction error (wrong selection order)" width="660">

You should select the CDS first then the protein before clicking on Process interaction glyph otherwise you will run into the above error

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image17.png" alt="CDS with production and degradation reactions" width="524">

Repeat the above steps for CDS and until each CDS looks like this

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image49.png" alt="Completed CDS with production and degradation reactions" width="390">

2. **For each promoter** we need to create the repression/induction reactions as follows:

   Except for pTac and pBAD, we will create a repression reaction to represent the interaction between each transcriptional repressor (jr7 and jr11) and its cognate promoter (pJR7 and pJR11).

   <img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image12.png" alt="Genetic repression/inhibition glyph" width="126">

   To do this, we need to simultaneously select the transcriptional repressor and its cognate promoter and then click on the genetic repression/inhibition glyph

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image20.png" alt="Selecting repressor and cognate promoter" width="660">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image12.png" alt="Genetic repression/inhibition glyph" width="126">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image1.png" alt="Repression reaction between repressor and promoter" width="420">

For the two input inducible promoters (pTac and pBAD) we will create stimulation interactions to represent IPTG and Ara inductions, respectively. But first we need to create two macromolecular species to represent the inducer-repressor complexes (IPTG-LacI and Ara-AraC). To represent the induction reaction, we need to select each complex and its cognate promoter simultaneously and click on the stimulation reaction glyph.

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image24.png" alt="Creating inducer-repressor complex species" width="472">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image2.png" alt="Stimulation interaction for induction" width="562">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image28.png" alt="Induction reaction setup" width="473">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image48.png" alt="Stimulation error (promoter selected before complex)" width="552">

An error you get if the promoter is selected first before the complex when creating stimulation

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image63.png" alt="Customizing component colors in the Design tab" width="547">

**Customizing the color of the circuit components from the Design tab on SBOLCanvas.**

### 3.2 Importing components (genetic parts) from SynbioHub to SBOLCanvas

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image18.png" alt="Importing components from SynBioHub" width="316">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image41.png" alt="SynBioHub part search" width="624">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image43.png" alt="SynBioHub part import" width="624">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image51.png" alt="Importing a genetic part into SBOLCanvas" width="624">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image30.png" alt="Imported part placed on the canvas" width="624">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image25.png" alt="Circuit with imported parts" width="661">

### 3.4 Creating events for the addition/withdrawal of input inducer molecules to simulate circuit behavior

3. Before we can simulate circuit behavior SynbioSuite (iBioSim backend), we need first to represent the addition/withdrawal of inducer molecules (circuit inputs) over time. To do this, we need to create events by clicking on their green glyph in SBOLCanvas:

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image3.png" alt="Event glyph in SBOLCanvas" width="124">

To find out what events should be created, we need to take a look at the truth table and take note of all the possible combinations of inputs (IPTG and Ara). There are four possible combinations:

1. IPTG low, Ara low
2. IPTG high, Ara low
3. IPTG low, Ara high
4. IPTG high, Ara high

For each inducer molecule, we need to create separate inducer addition and withdrawal events over the time course of circuit simulation (25,000 ms total with 5000 ms time intervals).

For each possible input combination, we need to create two events (one for each inducer molecule) except when the level one input remains unchanged when transitioning between different input combinations. For example, transitioning from (IPTG low, Ara high) to (IPTG high, Ara high) needs only one event for IPTG as Ara level remains unchanged.

For example:

**2- IPTG high, Ara high:**
We need to create an event that represents the addition of IPTG

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image14.png" alt="Event example" width="326">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image13.png" alt="Event example" width="399">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image50.png" alt="Creating an event for IPTG addition" width="382">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image55.png" alt="Creating an event for IPTG addition" width="356">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image16.png" alt="Event configuration" width="361">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image9.png" alt="Event configuration" width="424">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image26.png" alt="Event configuration" width="464">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image38.png" alt="Event configuration" width="624">

---

## 4- Simulating circuit behavior on SynbioSuite Model Analysis (iBioSim backend)

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image35.png" alt="Model Analysis setup in SynBioSuite" width="485">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image21.png" alt="Model Analysis setup in SynBioSuite" width="624">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image60.png" alt="Model Analysis setup in SynBioSuite" width="624">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image59.png" alt="Model Analysis setup in SynBioSuite" width="624">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image64.png" alt="Simulation parameters" width="624">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image39.png" alt="Simulation parameters" width="624">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image29.png" alt="Simulation results" width="604">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image4.png" alt="sc2 subcircuit simulation output" width="591">

---

## 5- Uploading sc2 circuit design to SynbioHub

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image56.png" alt="Uploading to SynBioHub" width="520">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image44.png" alt="Uploading to SynBioHub" width="624">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image34.png" alt="Uploading to SynBioHub" width="624">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image5.png" alt="Design uploaded to SynBioHub" width="624">

<img src="https://raw.githubusercontent.com/wiki/MyersResearchGroup/SynBioSuite/design-images/image61.png" alt="Design uploaded to SynBioHub" width="624">
