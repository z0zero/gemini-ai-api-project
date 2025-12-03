# Gemini AI API Project

A Node.js Express API that provides endpoints for interacting with Google's Gemini AI models. This project supports text generation, image analysis, document processing, and audio transcription using the Gemini 2.5 Flash model.

## Features

- **Text Generation**: Generate AI responses from text prompts
- **Image Analysis**: Generate content based on uploaded images
- **Document Processing**: Extract and summarize information from documents
- **Audio Transcription**: Transcribe and analyze audio files
- **RESTful API**: Easy-to-use HTTP endpoints
- **File Upload Support**: Handle multipart form data for media files

## Prerequisites

Before you begin, ensure you have the following installed:

- [Node.js](https://nodejs.org/) (version 14 or higher)
- [npm](https://www.npmjs.com/) (comes with Node.js)
- A Google Gemini API key (get one from [Google AI Studio](https://makersuite.google.com/app/apikey))

## Installation

1. Clone the repository:
```bash
git clone https://github.com/z0zero/gemini-ai-api-project.git
cd gemini-ai-api-project
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the root directory:
```bash
touch .env
```

4. Add your Gemini API key to the `.env` file:
```
API_KEY=your_gemini_api_key_here
PORT=3000
```

## Configuration

The project uses environment variables for configuration:

- `API_KEY`: Your Google Gemini API key (required)
- `PORT`: Server port (default: 3000)

You can modify the Gemini model by editing the `GEMINI_MODEL` constant in `index.js`. The default model is `gemini-2.5-flash`.

## Usage

Start the server:

```bash
node index.js
```

The server will start on `http://localhost:3000` (or your configured PORT).

## API Endpoints

### 1. Generate Text

Generate AI responses from text prompts.

**Endpoint**: `POST /generate-text`

**Request Body**:
```json
{
  "prompt": "Your text prompt here"
}
```

**Example using cURL**:
```bash
curl -X POST http://localhost:3000/generate-text \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Explain quantum computing in simple terms"}'
```

**Response**:
```json
{
  "result": "AI generated response..."
}
```

### 2. Generate from Image

Analyze images and generate content based on them.

**Endpoint**: `POST /generate-from-image`

**Request**: Multipart form data
- `prompt`: Text prompt (string)
- `image`: Image file (file upload)

**Example using cURL**:
```bash
curl -X POST http://localhost:3000/generate-from-image \
  -F "prompt=Describe this image in detail" \
  -F "image=@/path/to/your/image.jpg"
```

**Response**:
```json
{
  "result": "AI generated image description..."
}
```

### 3. Generate from Document

Extract and analyze information from documents.

**Endpoint**: `POST /generate-from-document`

**Request**: Multipart form data
- `prompt`: Text prompt (string, optional - defaults to "Tolong buat ringkasan dari dokumen berikut.")
- `document`: Document file (file upload)

**Example using cURL**:
```bash
curl -X POST http://localhost:3000/generate-from-document \
  -F "prompt=Summarize this document" \
  -F "document=@/path/to/your/document.pdf"
```

**Response**:
```json
{
  "result": "AI generated document summary..."
}
```

### 4. Generate from Audio

Transcribe and analyze audio files.

**Endpoint**: `POST /generate-from-audio`

**Request**: Multipart form data
- `prompt`: Text prompt (string, optional - defaults to "Tolong buatkan transkrip dari rekaman berikut.")
- `audio`: Audio file (file upload)

**Example using cURL**:
```bash
curl -X POST http://localhost:3000/generate-from-audio \
  -F "prompt=Transcribe this audio" \
  -F "audio=@/path/to/your/audio.mp3"
```

**Response**:
```json
{
  "result": "AI generated transcription..."
}
```

## Error Handling

All endpoints return appropriate HTTP status codes:

- `200`: Success
- `500`: Server error (with error message in response)

Error response format:
```json
{
  "message": "Error description"
}
```

## Supported File Types

- **Images**: JPEG, PNG, GIF, WebP, etc.
- **Documents**: PDF, DOC, DOCX, TXT, etc.
- **Audio**: MP3, WAV, OGG, etc.

*(Supported formats depend on the Gemini API capabilities)*

## Project Structure

```
gemini-ai-api-project/
├── index.js           # Main application file
├── package.json       # Project dependencies and scripts
├── package-lock.json  # Locked dependency versions
├── .env              # Environment variables (not in repo)
├── .gitignore        # Git ignore rules
└── README.md         # This file
```

## Dependencies

- **express**: Web framework for Node.js
- **@google/genai**: Google Generative AI SDK
- **dotenv**: Environment variable management
- **multer**: Middleware for handling multipart/form-data

## Development

To contribute to this project:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

ISC

## Author

[z0zero](https://github.com/z0zero)

## Troubleshooting

### Common Issues

1. **API Key Error**: Ensure your `.env` file contains a valid `API_KEY`
2. **Port Already in Use**: Change the `PORT` in your `.env` file
3. **File Upload Issues**: Check file size limits and MIME types

### Getting Help

If you encounter issues:
- Check the [Google Generative AI documentation](https://ai.google.dev/)
- Open an issue on the GitHub repository
- Review server logs for error details

## Acknowledgments

This project uses Google's Gemini AI API. Special thanks to the Google AI team for providing access to these powerful models.
