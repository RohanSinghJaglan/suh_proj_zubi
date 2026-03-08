# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is currently not compatible with SWC. See [this issue](https://github.com/vitejs/vite-plugin-react/issues/428) for tracking the progress.

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.

## Using Gemini API

This project uses the Gemini API for various functionalities. To get started with the Gemini API, you'll need to obtain an API key and set up your environment.

### Available Models

The Gemini API offers several models, each optimized for different tasks. Some commonly used models include:

*   **`gemini-pro`**: Optimized for text-based prompts, good for general-purpose tasks like summarization, text generation, and question answering.
*   **`gemini-pro-vision`**: Designed for multimodal prompts that include both text and image input.
*   **`embedding-001`**: Used for generating embeddings from text, useful for semantic search and recommendation systems.

### Setup

1.  **Obtain an API Key**: Visit the Google AI Studio or Google Cloud Console to get your Gemini API key.
2.  **Environment Variable**: It's recommended to store your API key as an environment variable (e.g., `GEMINI_API_KEY`).
3.  **Client Library**: Install the appropriate client library for your programming language (e.g., `@google/generative-ai` for JavaScript).

### Example (JavaScript)

```javascript
import { GoogleGenerativeAI } from "@google/generative-ai";

// Access your API key (see "Setup" section above)
const API_KEY = process.env.GEMINI_API_KEY;
const genAI = new GoogleGenerativeAI(API_KEY);

async function run() {
  // For text-only input, use the gemini-pro model
  const model = genAI.getGenerativeModel({ model: "gemini-pro" });

  const prompt = "Write a short story about a robot exploring an ancient ruin.";

  const result = await model.generateContent(prompt);
  const response = await result.response;
  const text = response.text();
  console.log(text);
}

run();
```
