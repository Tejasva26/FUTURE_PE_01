# LOCALCOPY-AI-PRO

## Overview

LOCALCOPY-AI-PRO is an AI-powered application designed to help users interact with, analyze, and extract insights from locally stored files using advanced Large Language Models (LLMs). The platform provides a secure and efficient way to process documents while maintaining a clean and modern user experience.

## Features

* 🤖 AI-powered document analysis
* 📄 Local file upload and processing
* 🔍 Intelligent content extraction
* 💬 Interactive chat interface
* ⚡ Fast and responsive user experience
* 🔐 Secure API key management through environment variables
* 🌐 Cloud deployment support (Vercel, Netlify, Cloudflare, and Node-based hosting)

## Tech Stack

### Frontend

* React
* TypeScript
* Vite
* TanStack Start
* Tailwind CSS

### AI Integration

* Google Gemini API

### Deployment

* Vercel
* Netlify
* Cloudflare Workers
* Node.js Hosting Platforms

## Installation

### Clone the Repository

```bash
git clone https://github.com/Tejasva26/LOCALCOPY-AI-PRO.git
cd LOCALCOPY-AI-PRO
```

### Install Dependencies

```bash
npm install
```

### Configure Environment Variables

Create a `.env` file in the root directory:

```env
GEMINI_API_KEY=your_gemini_api_key
```

### Run Development Server

```bash
npm run dev
```

The application will start on:

```text
http://localhost:8080
```

## Build for Production

```bash
npm run build
```

## Deployment

### Vercel

1. Push the project to GitHub.
2. Import the repository into Vercel.
3. Add the following environment variable:

```env
GEMINI_API_KEY=your_gemini_api_key
```

4. Click Deploy.

### Other Supported Platforms

* Cloudflare Workers
* Netlify
* Render
* Railway

Deployment targets can be configured using:

```env
DEPLOY_TARGET=vercel
```

Available options:

```text
cloudflare
vercel
netlify
node
```

## Project Structure

```text
LOCALCOPY-AI-PRO/
│
├── src/
├── public/
├── components/
├── routes/
├── server/
├── vite.config.ts
├── vercel.json
├── package.json
└── README.md
```

## Environment Variables

| Variable       | Description                |
| -------------- | -------------------------- |
| GEMINI_API_KEY | Google Gemini API Key      |
| DEPLOY_TARGET  | Deployment platform target |

## Future Enhancements

* Multi-document support
* Advanced file indexing
* Vector database integration
* User authentication
* Workspace management
* Enhanced AI workflows

## Contributing

Contributions, issues, and feature requests are welcome. Feel free to fork the repository and submit a pull request.

## License

This project is licensed under the MIT License.

## Author

**Tejasva Jain**

B.Tech Computer Science and Engineering
SRM Institute of Science and Technology (SRMIST)
