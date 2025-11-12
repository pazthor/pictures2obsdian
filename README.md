# Pictures to Obsidian

A full-stack application that allows users to extract text from images using OCR, edit the extracted content in Markdown format, and save it to an Obsidian vault with metadata.

## Quick Start

**Using Docker Compose (Easiest):**
```bash
# 1. Clone and navigate to the project
git clone <repository-url>
cd pictures2obsdian

# 2. Create .env file with your API keys (see "Getting API Keys" section below)
cp .env.example .env
# Edit .env and add your actual API keys

# 3. Update docker-compose.yml with your Obsidian vault path

# 4. Run the application
docker-compose up -d

# 5. Open your browser to http://localhost:8000
```

That's it! You're ready to start converting images to Obsidian notes.

---

## Project Overview

This application combines OCR (Optical Character Recognition) technology with Markdown editing capabilities to streamline the process of digitizing physical documents and storing them in an organized manner in Obsidian. The workflow is as follows:

1. Upload an image containing text
2. The backend processes the image using OCR (via Mistral AI)
3. The extracted text is returned as Markdown
4. The Markdown content is analyzed to suggest metadata (via OpenAI)
5. The user can edit the content and metadata
6. The final document is saved to an Obsidian vault

## Architecture

### Backend (FastAPI)

The backend is built with FastAPI and provides the following endpoints:

- `/api/ocr/process`: Processes an image using OCR and returns the extracted text as Markdown
- `/api/markdown/analyze`: Analyzes Markdown content to suggest metadata (title, category, tags)
- `/api/obsidian/save`: Saves the Markdown content and metadata to an Obsidian vault

The backend uses:
- Mistral AI for OCR processing
- OpenAI for Markdown analysis
- Custom Obsidian handler for saving to Obsidian vault

### Frontend (React)

The frontend is built with React and Vite and provides a user-friendly interface for:

- Uploading images via drag-and-drop
- Editing the extracted Markdown content
- Editing document metadata (title, category, tags)
- Saving the document to Obsidian

## Getting API Keys

Before you can use this application, you'll need to obtain API keys from two providers:

### 1. Mistral AI API Key (for OCR)

1. Visit [Mistral AI Console](https://console.mistral.ai/)
2. Sign up for an account or log in
3. Navigate to **API Keys** section
4. Click **Create new key**
5. Copy your API key and save it securely
6. **Pricing**: Mistral AI offers free credits for new users. Check their [pricing page](https://mistral.ai/technology/#pricing) for details.

### 2. OpenAI API Key (for Metadata Analysis)

1. Visit [OpenAI Platform](https://platform.openai.com/)
2. Sign up for an account or log in
3. Navigate to **API Keys** in your account settings
4. Click **Create new secret key**
5. Copy your API key and save it securely
6. **Pricing**: OpenAI charges per token used. This application uses GPT-4 which is approximately $0.03 per 1K input tokens. Check [OpenAI pricing](https://openai.com/api/pricing/) for current rates.

### 3. Obsidian Vault

- You need an existing Obsidian vault or create a new one
- Note the absolute path to your vault directory
- **Example paths:**
  - Windows: `C:\Users\YourName\Documents\ObsidianVault`
  - macOS: `/Users/YourName/Documents/ObsidianVault`
  - Linux: `/home/yourname/Documents/ObsidianVault`

---

## Setup Instructions

There are three ways to run this application: using Docker Compose (easiest), Docker (recommended for production), or local development setup.

### Option 1: Docker Compose (Easiest)

#### Prerequisites
- Docker and Docker Compose installed on your system
- An Obsidian vault
- API keys for Mistral AI and OpenAI (see "Getting API Keys" section above)

#### Steps

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd pictures2obsdian
   ```

2. **Create environment file:**
   ```bash
   cp .env.example .env
   ```
   Edit `.env` and add your actual API keys:
   ```env
   OPENAI_API_KEY=sk-proj-xxxxxxxxxxxxxxxx
   MISTRAL_API_KEY=xxxxxxxxxxxxxxxx
   OBSIDIAN_VAULT_PATH=/path/to/your/obsidian/vault
   ```

3. **Update docker-compose.yml with your Obsidian vault path:**

   Edit line 32 in `docker-compose.yml`:
   ```yaml
   # Change this line:
   device: "${OBSIDIAN_VAULT_PATH:-/tmp/obsidian-vault}"

   # To your actual path:
   # Windows example:
   device: "C:\\Users\\YourName\\Documents\\ObsidianVault"

   # Linux/macOS example:
   device: "/home/yourname/Documents/ObsidianVault"
   ```

4. **Start the application:**
   ```bash
   docker-compose up -d
   ```

5. **Access the application:**
   - Open your browser and navigate to `http://localhost:8000`
   - The application is now ready to use!

6. **View logs (optional):**
   ```bash
   docker-compose logs -f
   ```

7. **Stop the application:**
   ```bash
   docker-compose down
   ```

### Option 2: Docker Setup (Manual)

#### Prerequisites
- Docker installed on your system
- An Obsidian vault
- API keys for Mistral AI and OpenAI

#### Steps

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd pictures2obsdian
   ```

2. **Create environment file:**
   - Create a `.env` file in the root directory (next to Dockerfile)
   - Add your API keys:
     ```
     OPENAI_API_KEY=your_openai_api_key
     MISTRAL_API_KEY=your_mistral_api_key
     ```

3. **Create Docker volume for Obsidian vault:**
   ```bash
   # Replace the path with your actual Obsidian vault path
   docker volume create --driver local \
     --opt type=none \
     --opt device="C:\Users\isaac\Documents\Obsidian Vault\OCR" \
     --opt o=bind obsidian-ocr-volume
   ```

4. **Build and run the Docker container:**
   ```bash
   # Build the image
   docker build -t pictures2obsidian .
   
   # Run the container
   docker run -p 8000:8000 -v obsidian-ocr-volume:/app/api_vault pictures2obsidian
   ```

5. **Access the application:**
   - Open `http://localhost:8000` in your browser
   - The application serves both frontend and API from the same port

### Option 3: Local Development Setup

#### Prerequisites
- Python 3.8+ for the backend
- Node.js 14+ for the frontend
- An Obsidian vault
- API keys for Mistral AI and OpenAI

#### Backend Setup

1. **Clone and setup environment:**
   ```bash
   git clone <repository-url>
   cd pictures2obsdian
   python -m venv .venv
   .venv\Scripts\activate  # On Windows
   source .venv/bin/activate  # On macOS/Linux
   ```

2. **Install dependencies:**
   ```bash
   pip install -r back_end/requirements.txt
   ```

3. **Environment variables:**
   - Create a `.env` file in the `back_end` directory
   - Add your API keys:
     ```
     OPENAI_API_KEY=your_openai_api_key
     MISTRAL_API_KEY=your_mistral_api_key
     ```

4. **Start the backend:**
   ```bash
   cd back_end
   python main.py
   ```
   Server runs on `http://localhost:8000`

#### Frontend Setup

1. **Setup frontend:**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
   Frontend runs on `http://localhost:5173`

## Usage Instructions

### Accessing the Application

- **Docker/Docker Compose**: Navigate to `http://localhost:8000`
- **Local Development**: Navigate to `http://localhost:5173` (frontend) with backend on `http://localhost:8000`

### Step-by-Step Workflow

#### 1. Upload an Image 📤

- **Drag and drop** an image onto the upload area, or **click to browse** and select a file
- **Supported formats**: JPEG, PNG, GIF, BMP, WebP
- **Maximum file size**: 5MB
- **Best practices**:
  - Use clear, high-contrast images for better OCR accuracy
  - Images with printed text work better than handwritten text
  - Good examples: book pages, documents, slides, whiteboard photos

#### 2. OCR Processing ⚙️

- The application sends your image to Mistral AI's OCR service
- Processing typically takes 5-15 seconds depending on image complexity
- You'll see a loading indicator while processing
- The extracted text will be displayed in Markdown format

#### 3. Edit Extracted Content ✏️

- Review the extracted text in the **Markdown editor**
- Switch between **"Write"** and **"Preview"** modes:
  - **Write mode**: Edit the raw Markdown
  - **Preview mode**: See how it will render in Obsidian
- Make any necessary corrections or formatting adjustments
- The editor supports full Markdown syntax (headers, lists, links, code blocks, etc.)

#### 4. Review AI-Suggested Metadata 🏷️

The system automatically analyzes your content and suggests:

- **Title**: A descriptive name for your document
- **Category**: Classification (e.g., Tutorial, Reference, Book, Research Paper, Technical Report)
- **Tags**: 3-6 relevant keywords

**Editing metadata:**
- Click any field to edit suggestions
- **Tags**:
  - Type a tag and press **Enter** or click **"Add"** to add it
  - Click the **"×"** button next to a tag to remove it
  - Tags will be formatted with # prefix in Obsidian (e.g., `#python` `#machine_learning`)

#### 5. Save to Obsidian 💾

- Click the **"Save to Obsidian"** button
- The document will be saved to: `your-vault/[category]/[title].md`
- Any images extracted from the document will be saved alongside the markdown file
- Image references in the markdown will be automatically updated

**Example:**
```
Title: "Getting Started with PyTorch"
Category: "tutorial"
Tags: ["pytorch", "deep learning", "python"]

Saved to: tutorial/getting_started_with_pytorch.md
Images saved: tutorial/getting_started_with_pytorchimage_001.png
```

#### 6. Start Over 🔄

- Click the **"Clear & Start Over"** button to process a new image
- This resets the entire form and takes you back to the upload screen

---

## Obsidian Vault Structure

The application automatically organizes your documents in a structured way:

```
your-obsidian-vault/
├── tutorial/
│   ├── getting_started_with_pytorch.md
│   ├── getting_started_with_pytorchimage_001.png
│   └── python_basics_for_beginners.md
├── reference/
│   ├── api_documentation.md
│   └── command_cheat_sheet.md
├── book/
│   ├── chapter_1_introduction.md
│   └── chapter_1_introductionimage_001.png
├── research_paper/
│   └── transformer_architecture_explained.md
└── technical_report/
    └── quarterly_performance_analysis.md
```

### File Naming Convention

- **Titles** are converted to snake_case (lowercase with underscores)
- **Categories** become subdirectories
- **Images** are named: `[document_title]image_[number].png`
- **Tags** are added at the top of the markdown file in Obsidian format:
  ```markdown
  #python #pytorch #deep_learning #machine_learning

  # Getting Started with PyTorch

  Your content here...
  ```

### Supported Categories

The AI will typically suggest one of these categories:
- `tutorial` - Step-by-step guides and how-tos
- `reference` - Quick reference materials, cheat sheets
- `book` - Book chapters or excerpts
- `research_paper` - Academic papers and articles
- `technical_report` - Technical documentation and reports
- `notes` - General notes and miscellaneous content

You can also create custom categories by typing your own!

## Technologies Used

### Backend
- FastAPI: Web framework for building APIs
- Pydantic: Data validation and settings management
- Mistral AI: OCR processing
- OpenAI: Markdown analysis
- CORS middleware: For handling cross-origin requests

### Frontend
- React: UI library
- Vite: Build tool and development server
- Axios: HTTP client for API requests
- React Dropzone: Drag-and-drop file upload
- React MDE: Markdown editor component
- React Spinners: Loading indicators
- Showdown: Markdown to HTML conversion

## Features

- Drag-and-drop image upload
- OCR processing of images
- Markdown editing with live preview
- Automatic metadata suggestion
- Tag management (add/remove)
- Saving to Obsidian vault
- Error handling and validation
- Responsive design
- **Single-container deployment** (frontend + backend)
- **Embedded environment variables** (no need to pass API keys at runtime)

## Docker Commands Reference

### Create Obsidian Volume
```bash
# Windows path example - replace with your actual Obsidian vault path
docker volume create --driver local \
  --opt type=none \
  --opt device="C:\Users\isaac\Documents\Obsidian Vault\OCR" \
  --opt o=bind obsidian-ocr-volume

# Linux/macOS path example
docker volume create --driver local \
  --opt type=none \
  --opt device="/path/to/your/obsidian/vault" \
  --opt o=bind obsidian-ocr-volume
```

### Build and Run Container
```bash
# Build the image
docker build -t pictures2obsidian .

# Run the container
docker run -p 8000:8000 -v obsidian-ocr-volume:/app/api_vault pictures2obsidian

```

## Troubleshooting

### Common Issues and Solutions

#### Docker Issues

**Problem: Docker build fails with "no such file or directory: .env"**
```
Solution: Create a .env file in the root directory with your API keys:
cp .env.example .env
# Then edit .env with your actual API keys
```

**Problem: Volume mount fails or vault path not found**
```
Solution: Verify your Obsidian vault path in docker-compose.yml line 32:
- Check the path exists and is accessible
- Use absolute paths, not relative
- Windows users: Use double backslashes (C:\\Users\\...)
- Linux/macOS: Ensure proper permissions (chmod 755)
```

**Problem: Port 8000 is already in use**
```
Solution: Change the port mapping in docker-compose.yml:
ports:
  - "8001:8000"  # Use 8001 instead
Then access at http://localhost:8001
```

**Problem: Container starts but application doesn't respond**
```
Solution: Check the logs:
docker-compose logs -f

Common issues:
- Missing API keys in .env file
- Invalid API keys
- Network connectivity issues
```

#### API Issues

**Problem: "Invalid API key" or "Authentication failed"**
```
Solution:
1. Verify API keys are correct in your .env file
2. Check for extra spaces or newlines in the API key
3. Ensure keys are still active (not expired or revoked)
4. For OpenAI: Verify you have credits in your account
5. For Mistral: Check your quota hasn't been exceeded
```

**Problem: "Rate limit exceeded"**
```
Solution:
- You've hit the API rate limit
- Wait a few minutes before trying again
- Consider upgrading your API plan for higher limits
- For OpenAI: Check https://platform.openai.com/account/rate-limits
```

**Problem: "Image size too large"**
```
Solution:
- Maximum file size is 5MB
- Compress your image before uploading
- Use tools like TinyPNG or reduce image dimensions
```

**Problem: "Request timeout" or "Connection error"**
```
Solution:
- Check your internet connection
- API services might be temporarily down (check status pages)
- Try again in a few minutes
- Verify firewall isn't blocking API requests
```

#### OCR Quality Issues

**Problem: Poor text extraction or lots of errors**
```
Solution:
- Use higher resolution images (at least 300 DPI for scanned documents)
- Ensure good lighting and contrast
- Avoid blurry or tilted images
- Printed text works better than handwritten
- Try preprocessing the image (increase contrast, straighten)
```

**Problem: Some text is missing or images aren't extracted**
```
Solution:
- Mistral AI's OCR may not detect all content
- Manually add missing text in the editing stage
- Complex layouts may require manual correction
```

#### Obsidian Integration Issues

**Problem: Files aren't appearing in Obsidian**
```
Solution:
1. Check the vault path is correct (verify in .env or docker-compose.yml)
2. Ensure Obsidian vault is open in the Obsidian app
3. Try refreshing the vault in Obsidian (Ctrl+R or Cmd+R)
4. Check file permissions on the vault directory
5. Verify the category subdirectory was created
```

**Problem: Images show as broken links in Obsidian**
```
Solution:
- Check that image files were saved in the same directory
- Verify image references use correct format: ![](filename.png)
- Try absolute paths if relative paths don't work
```

**Problem: Tags aren't recognized in Obsidian**
```
Solution:
- Tags should be at the top of the file with # prefix
- Ensure no spaces in tags (use underscores: #machine_learning)
- Tags with spaces need format: #[[tag with spaces]]
```

#### Development Issues

**Problem: CORS errors in browser console**
```
Solution:
- In development mode, frontend and backend run separately
- Ensure backend is running on port 8000
- Check CORS settings in back_end/main.py
- Allowed origins: http://localhost:3000 and http://localhost:5173
```

**Problem: Frontend shows but can't connect to backend**
```
Solution:
1. Verify backend is running: http://localhost:8000/docs
2. Check API URLs in frontend configuration
3. Ensure no firewall blocking localhost connections
4. Try restarting both frontend and backend
```

**Problem: Python dependencies fail to install**
```
Solution:
pip install --upgrade pip
pip install -r back_end/requirements.txt --no-cache-dir

If specific packages fail, try installing them individually
```

**Problem: npm install fails**
```
Solution:
1. Clear npm cache: npm cache clean --force
2. Delete node_modules and package-lock.json
3. Run npm install again
4. If still fails, try: npm install --legacy-peer-deps
```

### Getting Help

If you're still experiencing issues:

1. **Check the logs**:
   - Docker: `docker-compose logs -f`
   - Backend: Check console output from `python main.py`
   - Frontend: Check browser console (F12)

2. **Verify configuration**:
   - API keys are valid and have credits
   - Paths are correct (Obsidian vault exists)
   - All services are running

3. **Test components individually**:
   - Test OCR: POST to `http://localhost:8000/api/ocr/process`
   - Test metadata analysis: POST to `http://localhost:8000/api/markdown/analyze`
   - Check API docs: `http://localhost:8000/docs`

4. **Create an issue**: If nothing works, create a GitHub issue with:
   - Your operating system
   - Docker/local setup
   - Error messages from logs
   - Steps to reproduce the problem

## Future Improvements

- Support for multiple image uploads
- Rich text for the markdown content
- Support for MistralAI in /api/ocr/process