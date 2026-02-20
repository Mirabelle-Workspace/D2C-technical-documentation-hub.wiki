# Figma API Integration and Data Transformation

The primary technical challenge of the Design-to-Code Bridge is the transformation of unstructured design data into structured, production-ready code. This document outlines the architectural decisions made to handle the Figma REST API efficiently.

## Data Orchestration
To maintain performance and security, the application uses a decoupled architecture:

1. **Proxy Layer**: All requests to the Figma API are routed through a Node.js and Express backend. This prevents exposing Personal Access Tokens (PAT) in the browser and allows for server-side caching and security.
2. **Recursive Traversal**: Figma files are represented as complex JSON trees. I implemented a depth-first search (DFS) algorithm to traverse these nodes, specifically targeting VARIABLE_COLLECTION and LOCAL_VARIABLE types.
3. **Transformation Engine**: Raw Figma values, such as 0-1 scale RGBA structures, are passed through a normalization layer to convert them into standard web formats including Hex, HSL, and Rem units.

## Technical Implementation: Token Normalization
One of the most critical functions in the codebase handles the conversion of design units. Below is a high-level conceptual representation of the logic used to transform Figma absolute pixel values into relative rem units:

* **Input**: Absolute pixel value from Figma (e.g., 16px).
* **Processing**: The engine checks for a configurable root font-size variable (default 16).
* **Output**: A standardized rem string (e.g., 1rem) used for scalable typography and spacing.

## Performance and Rate Limiting
Large design files can return massive JSON payloads. To ensure the UI remains responsive, the integration includes:

* **Selective Fetching**: Using the specific node ID parameters in the Figma API to fetch only the necessary design data.
* **Debounced State Updates**: Integration with Zustand to batch updates to the token store, preventing unnecessary React re-renders during large data imports.