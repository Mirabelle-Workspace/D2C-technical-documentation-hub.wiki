# State Management Strategy

To handle the complexity of real-time design token transformation and prevent UI lag during large Figma file imports, I implemented a reactive state management layer using **Zustand**.

## Architectural Decision: Why Zustand?
As a UX Engineer, I prioritize a balance between performance and developer experience. Zustand was selected over Redux or the native Context API for three key reasons:

1. **Atomic Updates**: It uses a publish-subscribe model. This ensures that when a user edits a single color token, only the corresponding "Preview Card" re-renders, rather than the entire token list.
2. **Middleware Integration**: I leveraged the `persist` middleware to sync the user's Figma API keys and preference settings (like REM vs PX) to `localStorage`, ensuring a seamless experience across browser sessions.
3. **External Store Access**: Zustand allows me to update state from outside the React lifecycle, which is critical when processing the heavy recursive logic of the Figma API parser.

## The Token Life Cycle
The store is architected as a unidirectional data flow to maintain a "Single Source of Truth":

* **Ingestion Layer**: Raw JSON data from the [Figma API Integration](https://github.com/mirabelledoiron/design-to-code-bridge-technical-documentation-hub/wiki/Figma-API-Integration) is fetched and stored in an immutable "Raw" state.
* **Transformation Layer (The Bridge)**: Pure functions within the store apply normalization logic. For example, converting Figma's 0-1 RGB values into standard Hex strings:
  * *Formula*: `Math.round(value * 255)`
* **Output Layer**: Selectors pull the transformed data into the UI components, formatting them specifically for the CSS or Tailwind preview windows.

## Handling Complexity
During the development of the **Component Generator** roadmap item, the state management strategy will expand to include a "Node Tree" store, which will map Figma's spatial coordinates to a localized Flexbox grid system in real-time.

---
[Return to Home](https://github.com/mirabelledoiron/design-to-code-bridge-technical-documentation-hub/wiki/Home)