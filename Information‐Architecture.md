# Information Architecture

The Design-to-Code Bridge is organized to mirror the natural workflow of a UX Engineer moving from design discovery to code implementation.

## Application Map

### 1. The Gateway (Landing)
The entry point provides an overview of the tool's capabilities and current design system health.

### 2. Token Extraction Console
The core engine where the connection to the Figma API is established. 
* **Input**: Figma File URL and Personal Access Token.
* **Logic**: The tool parses the file and presents a categorized view of Variables (Color, Spacing, Typography).

### 3. Transformation Workspace
A specialized editor where design intent is translated into code logic.
* **Normalization**: Toggle between absolute and relative units.
* **Naming Conventions**: Options to prefix tokens for specific framework compatibility (e.g., `ds-` prefix).

### 4. Export & Distribution
The final stage where the "Bridge" completes its task, providing the user with production-ready configuration files.

---
[Return to Home](https://github.com/mirabelledoiron/design-to-code-bridge-technical-documentation-hub/wiki/Home)