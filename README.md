# Gemini Clone

A beautiful, modern clone of Google's Gemini chatbot built with React and Tailwind CSS.

## Features

- 🎨 Modern and intuitive UI with gradient design
- 💬 Real-time chat interface
- ⚡ Fast and responsive
- 🤖 Powered by Google's Gemini API
- 📱 Mobile-friendly design

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- A Gemini API key from [Google AI Studio](https://makersuite.google.com/app/apikey)

### Installation

1. Clone or download this repository

2. Install dependencies:

```bash
npm install
```

3. Set up your API key:

```bash
# Copy the example environment file
cp .env.example .env

# Edit .env and add your Gemini API key
# VITE_GEMINI_API_KEY=your_api_key_here
```

4. Start the development server:

```bash
npm run dev
```

5. Open your browser to `http://localhost:5173`

## Usage

1. Enter your message in the text box at the bottom
2. Press Enter or click the send button to send your message
3. The AI will respond to your queries

You can also click on the suggested prompts on the welcome screen to get started quickly.

## Building for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

## Technologies Used

- **React** - UI framework
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Styling
- **Axios** - HTTP client for API requests
- **Google Gemini API** - AI model

## License

MIT
