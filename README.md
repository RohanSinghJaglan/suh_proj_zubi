## Edit Readme for using gemini api in the code and its available models.

### Overview

The Gemini API is a powerful tool for building AI-powered applications. In this guide, we will walk you through how to use the Gemini API in your code and explore its available models.

### Prerequisites

*   Make sure you have the necessary dependencies installed, including the Gemini API library.
*   Familiarize yourself with the Gemini API documentation and its usage guidelines.

### Using the Gemini API

To use the Gemini API in your code, follow these steps:

1.  Import the Gemini API library: `import { GeminiAPI } from 'gemini-api';`
2.  Initialize the Gemini API client: `const geminiClient = new GeminiAPI('YOUR_API_KEY');`
3.  Choose a model: The Gemini API offers various models, including `gemini-pro` and `gemini-ultra`. For example: `const model = 'gemini-pro';`
4.  Make API requests: Use the `geminiClient` to make requests to the Gemini API. For example: `const response = await geminiClient.chat(model, 'Hello, how are you?');`

### Available Models

The Gemini API offers a range of models to suit your needs. Here are some of the available models:

*   `gemini-pro`: A general-purpose model suitable for most applications.
*   `gemini-ultra`: A more advanced model for complex tasks and applications.

### Example Code

Here's an example of how to use the Gemini API in your code:

```javascript
import { GeminiAPI } from 'gemini-api';

const geminiClient = new GeminiAPI('YOUR_API_KEY');