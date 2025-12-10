# Getting Started

To get a local copy up and running, follow these simple steps.

## Prerequisites

-   Node.js (v18 or newer recommended)
-   npm, yarn, or pnpm

## Installation

1.  **Clone the repository:**
    ```bash
    git clone <your-repository-url>
    cd comrent
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Set up environment variables:**
    Create a `.env` file in the root of the project and add the necessary API keys.
    ```.env
    RESEND_API_KEY=your_resend_api_key
    GEMINI_API_KEY=your_google_ai_api_key
    ```

4.  **Run the development server:**
    ```bash
    npm run dev
    ```
    Open [http://localhost:9002](http://localhost:9002) to view it in your browser.