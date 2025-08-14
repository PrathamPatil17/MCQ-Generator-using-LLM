🚀 Built an AI-Powered MCQ Generator Using LangChain + OpenAI API<br>
I recently built a powerful tool that leverages the capabilities of LLMs and LangChain to automatically generate Multiple Choice Questions (MCQs) from any uploaded document — making content creation easier for educators, trainers, and exam designers. 📚🤖

![image alt](https://github.com/Narendra8767/MCQ-Generator-Using-LangChain/blob/9dc19eb26f69e395460bf370cde62efcc5e263f2/image/index.png)

![image](https://github.com/Narendra8767/MCQ-Generator-Using-LangChain/blob/9253cbbbbd14903012caa7a252a5d80fefc2abb4/image/result.png)

![image](https://github.com/Narendra8767/MCQ-Generator-Using-LangChain/blob/8758a7d8e212741605521ead747cb3ec4705bca2/image/workflow.png)

🛠️ Tech Stack:
LangChain – for prompt templating and OpenAI model interaction<br>
OpenAI GPT-4 API – for natural language generation<br>
Flask – to build the web interface<br>
pdfplumber, python-docx – for extracting text from PDFs and DOCX files<br>
FPDF – for generating downloadable PDF quiz files<br>

📈 Project Workflow:<br>
1️⃣ File Upload<br>
Users can upload .pdf, .docx, or .txt files through a simple web interface.<br>
2️⃣ Text Extraction<br>
The backend parses the document and extracts clean, structured text using file-type specific libraries.<br>
3️⃣ MCQ Generation (LLM + LangChain)<br>
A custom LangChain prompt is used to instruct GPT-4 to:<br>
Generate clear, relevant questions<br>
Provide four answer options<br>
Indicate the correct answer explicitly<br>
Users can choose how many questions to generate (num_questions input).<br>
4️⃣ Results Display + Export<br>
The MCQs are:<br>
Displayed on-screen for review<br>
Saved as .txt and .pdf for easy download<br>
Made accessible via a one-click download link<br>

---

## � Getting Started

### Local Setup

1. **Clone the repository:**
   ```sh
   git clone https://github.com/Narendra8767/MCQ-Generator-Using-LangChain.git
   cd MCQ-Generator-Using-LangChain
   ```
2. **Install dependencies:**
   ```sh
   pip install -r requirements.txt
   ```
3. **Set your OpenAI API key:**
   - Create a `.env` file in the project root:
     ```
     OPENAI_API_KEY=your_openai_api_key_here
     ```
4. **Run the app:**
   ```sh
   python app.py
   ```
   - Visit `http://127.0.0.1:5000` in your browser.

### Docker Setup

1. **Build and run the container:**
   ```sh
   docker build -t mcq-generator .
   docker run -p 5000:5000 --env OPENAI_API_KEY=your_openai_api_key_here mcq-generator
   ```
   - Visit `http://localhost:5000` in your browser.

### DigitalOcean App Platform Deployment

1. **Add a `Procfile` to your repo:**
   ```
   web: python app.py
   ```
2. **Push your code to GitHub.**
3. **Create a new app on DigitalOcean App Platform:**
   - Connect your GitHub repo.
   - Set the environment variable `OPENAI_API_KEY` in the App Platform dashboard.
   - The platform will detect the `Procfile` and run your app.

---

## Usage

1. Upload a `.pdf`, `.docx`, or `.txt` file.
2. Enter the number of MCQs to generate.
3. Click "Generate" to view, download, or export your MCQs as `.txt` or `.pdf`.

---

## License

MIT
