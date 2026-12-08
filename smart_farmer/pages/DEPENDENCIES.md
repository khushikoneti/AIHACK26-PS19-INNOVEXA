# Dependencies and Technology Stack

## 1. Project Overview
Sasyantra AI is built using a JavaScript and TypeScript-based technology stack. It does not require Python or separate Python ML libraries.

## 2. Frontend Dependencies

| Technology | Purpose |
|---|---|
| React | Building the user interface |
| React DOM | Rendering React components |
| TypeScript | Type-safe application development |
| Vite | Frontend development and build tool |
| Tailwind CSS | UI styling |
| Lucide React | Icons |
| Plotly.js | Data visualization and charts |
| Motion | UI animations |

## 3. Backend Dependencies

| Technology | Purpose |
|---|---|
| Node.js | Backend runtime |
| Express.js | Backend API and server |
| TSX | Running TypeScript server files |
| TypeScript | Backend development |

## 4. AI and Machine Learning

- Google GenAI SDK (`@google/genai`) for AI-powered functionality.
- Custom Holt-Winters seasonal forecasting algorithm implemented in TypeScript.
- Data preprocessing, missing-value handling, and outlier smoothing.
- MAPE and seasonal naive baseline evaluation.
- Rule-based emergency and long-term agricultural advisories.

## 5. Installation

Make sure Node.js and npm are installed.

Clone the repository and navigate to the project folder:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd YOUR_PROJECT_FOLDER
```

Install dependencies:

```bash
npm install
```

## 6. Run the Application

Start the development server:

```bash
npm run dev
```

Build the application:

```bash
npm run build
```

Start the application:

```bash
npm start
```

## 7. Dependency Management

All project dependencies and their version ranges are maintained in `package.json`.

The `package-lock.json` file records the resolved dependency versions for reproducible installations.

## 8. Runtime Requirements

- Node.js
- npm
- Modern web browser
- Internet connection for services that require online access

**Note:** The machine learning forecasting logic is implemented directly in TypeScript. No separate Python environment or `requirements.txt` file is required for the current implementation.

