# State Management Strategy

To handle the complexity of real-time design token transformation, I implemented a reactive state management layer using **Zustand**. 

## Why Zustand?
As a UX Engineer, I prioritize performance and developer experience. Zustand was selected over Redux or Context API for several key reasons:

1. **Boilerplate Reduction**: Zustand allows for a highly focused store without the overhead of actions, reducers, and dispatchers.
2. **Performance**: It uses a publish-subscribe model that ensures only the components currently viewing a specific token are re-rendered when that token is edited.
3. **Middleware Integration**: I utilized the `persist` middleware to ensure that user configurations and API preferences remain cached across browser sessions.

## The Token Store Logic
The store is designed around a "Source of Truth" model. When the [Figma API Integration](https://github.com/mirabelledoiron/design-to-code-bridge-technical-documentation-hub/wiki/Figma-API-Integration) fetches data, it is normalized and injected into the store:

* **The Staging Area**: Users can audit the raw Figma data.
* **The Transformation Layer**: Real-time functions within the store apply math logic (e.g., pixel-to-rem) as the user toggles settings.
* **The Export Layer**: The final, transformed state is then serialized into CSS, Tailwind, or JSON formats for the developer.

---
[Return to Home](https://github.com/mirabelledoiron/design-to-code-bridge-technical-documentation-hub/wiki/Home)