# CorAI

CorAI is a web application for generating RPP/lesson plans and checking text or PDF plagiarism.

## Requirements

- [Node.js](https://nodejs.org/) 18 or newer
- npm, included with Node.js
- Internet connection
- OpenRouter API key for AI features

## Run the Project

1. Open a terminal inside the project folder.

```powershell
cd path\to\CorAI\Corai
```

2. Install dependencies.

```powershell
npm install
```

3. Create a `.env` file in the project root next to `package.json`.

```env
OPENROUTER_API_KEY=your_openrouter_api_key
```

The key is required for RPP generation and AI plagiarism analysis. Do not share or commit this key.

4. Start the application.

```powershell
npm start
```

5. Open the application:

- Home: http://localhost:3001/
- RPP generator: http://localhost:3001/rpp
- Plagiarism checker: http://localhost:3001/plagiasi

To stop the server, press `Ctrl+C`.

## Development

Restart the server automatically when files change:

```powershell
npm run dev
```

## Tailwind CSS

The compiled stylesheet is already included. Only rebuild it if you change `src/tailwind.css`:

```powershell
npm run build:css
```

## Common Problems

### AI features do not work

- Make sure `OPENROUTER_API_KEY` is set in `.env`.
- Restart the server after changing `.env`.
- Check that the API key has OpenRouter credits.

### Port 3001 is already in use

Stop the other server using port `3001`, or change this line in `backend/server.js`:

```js
const PORT = 3001;
```

### PDF plagiarism check fails

Upload at least two PDFs containing extractable text. Image-only scanned PDFs are not supported.
