# SynBioSuite Architecture

SynBioSuite is a web-based application for designing and analyzing genetic circuits. The application is modular, leveraging modern JavaScript technologies and frameworks to ensure scalability and maintainability.

## Overview

SynBioSuite is composed of the following major architectural components:

1. **Frontend SPA (Single Page Application)**:
    - Built using **React** and **Mantine UI** for a responsive web interface.
    - Includes modular components for different functionalities like design, simulation, and analysis.

2. **Integration with External Tools**:
    - Utilizes **SBOLCanvas** for creating genetic circuit designs.
    - Connects to the **iBioSim API** for running simulations and analyzing genetic circuits.
    - Supports integration with registries like **SynBioHub** and **Flapjack**.

3. **State Management**:
    - Implements a centralized state management system using **Redux Toolkit**.
    - Modular slices manage various states like activities, working directories, and UI panels.

4. **File System Interaction**:
    - Allows users to interact with a local working directory on their device.
    - Supports file classifications, metadata management, and seamless file handling.

---

## Detailed Architectural Components

### 1. **Frontend SPA**

The frontend is built as a Single Page Application (SPA) using modern JavaScript frameworks. Here's how the frontend is structured:

#### **Core Directories**
- **`src/components`**:
  - Houses reusable and modular React components.
  - Examples:
    - `WelcomeScreen.jsx`: The landing screen for users.
    - `ExplorerList.jsx`: Displays file directories and components.
    - `AnalysisResults.jsx`: Visualizes simulation results.

- **`src/modules`**:
  - Contains specialized modules for additional functionalities:
    - **Modular Login**: Components for logging into external registries like SynBioHub and Flapjack.
    - **Export and Simulation**: Handles file exports and interaction with the iBioSim API.

#### **Styling and UI**
- Utilizes **Mantine UI** for consistent styling and component design.
- Responsive layouts ensure compatibility with various devices.

---

### 2. **Integration with External Tools**

SynBioSuite connects with several external tools to extend its functionality:
- **SBOLCanvas**:
  - Used for designing genetic circuits in the SBOL format.
  - Accessible via the `VITE_SBOL_CANVAS_URL` environment variable.

- **iBioSim API**:
  - Facilitates simulations and analyses.
  - Configured through the `VITE_IBIOSIM_API` environment variable.
  - Includes functionalities like polling for simulation status and terminating analyses.

- **SynBioHub and Flapjack Registries**:
  - Users can log in and interact with these registries.
  - Features include searching, uploading, and managing data.

---

### 3. **State Management**

Centralized state management is implemented using **Redux Toolkit**. The state is divided into logical slices:
- **`activitySlice`**:
  - Manages user activities, such as design and simulation tasks.
- **`workingDirectorySlice`**:
  - Handles the user's local working directory.
  - Tracks files, directories, and metadata.
- **`panelsSlice`**:
  - Manages the state of UI panels, ensuring a dynamic and interactive layout.

---

### 4. **File System Interaction**

SynBioSuite allows users to directly interact with their local file system. Key features include:
- **File Handling**:
  - Files are classified into types like SBOL, SBML, OMEX, and Plasmids.
  - Metadata is extracted and stored using helper functions.
- **Working Directory Management**:
  - Users can select a directory to use as their workspace.
  - Files in the directory are automatically categorized and displayed.
- **Hooks**:
  - Custom React hooks like `useFiles` and `useWorkingDirectory` simplify file operations.

---

### 5. **Supported Object Types**

The application supports multiple object types, each tailored for specific tasks:
- **SBOL (Synthetic Biology Open Language)**:
  - Used for genetic designs.
  - Files are identified by the `.xml` extension.
- **SBML (Systems Biology Markup Language)**:
  - Represents models for simulations.
  - Files are identified by specific XML content.
- **OMEX (Open Modeling EXchange)**:
  - Archives containing models and simulation parameters.
- **Plasmids**:
  - Genetic constructs identified by `.xml` files.
- **Experiments**:
  - Experimental setups identified by `.xdc` files.

---

## Workflow Overview

1. **Design**:
   - Users can create genetic circuit designs using SBOLCanvas.
   - The application enables editing and visualization of SBOL files.

2. **Build**:
   - Assembly planning tools help users construct plasmids and other genetic constructs.
   - Supports export in multiple formats.

3. **Test**:
   - Simulations are performed via the iBioSim API.
   - Results are visualized in interactive charts.

4. **Learn**:
   - Educational tools provide insights into genetic circuit behavior and design principles.

---

## Environment Variables

To set up the application, the following environment variables are required:
- **`VITE_IBIOSIM_API`**:
  - The endpoint for the iBioSim API.
  - Example: `https://ibiosimconnector-api.azurewebsites.net/api/orchestrators/analyze`
- **`VITE_SBOL_CANVAS_URL`**:
  - The URL for an instance of SBOLCanvas.
  - Example: `https://sbolcanvas.org`