# 🧠 LangGraph Agent for Candidate Information Extraction

This project is a **LangGraph-based conversational agent** built using Python. It interacts with users via a structured series of prompts to extract essential candidate information, such as their name, contact details, job title, location, salary expectations, and willingness to relocate.

## 📌 Features

- Interactive conversational agent
- Modular LangGraph architecture
- Extracts structured data from unstructured user inputs
- Environment managed with [`uv`](https://github.com/astral-sh/uv)
- Supports OpenAI API with environment variable configuration

---

## 🧭 Architecture

Below is the high-level flow of the LangGraph agent:

```
                 +-----------+          
                 | __start__ |          
                 +-----------+          
                        *               
                        *               
                        *               
            +----------------------+    
            | decide_next_question |    
            +----------------------+    
               ***            ...       
             **                  ..     
           **                      ..   
+----------------+                   .. 
| get_user_input |                 ..   
+----------------+               ..     
               ***            ...       
                  **        ..          
                    **    ..            
            +---------------------+     
            | extract_information |     
            +---------------------+     
                        .               
                        .               
                        .               
                  +---------+           
                  | __end__ |           
                  +---------+           

```

---

## 🗣️ Example Chat History

```

AI: Could you please share your full name and email address with us?
USER: My fullname is G Vibu Vignesh and my email address is [myemail@gmail.com](mailto:myemail@gmail.com)

AI: Thank you, G Vibu Vignesh. Could you please provide your current job title and location?
USER: I currently work as AI Engineer in Annur

AI: Could you please share your phone number with us? Additionally, it would be helpful to know your current salary range and your desired salary range for this position.
USER: My Phone number is 9123590550. My current salary is 12LPA and desired salary range would be 20+LPA

AI: Could you please let us know your notice period in days? Additionally, are you willing to relocate to Bangalore for this position?
USER: My notice period is 30 days and I would be willing to relocate to Bangalore

````

### ✅ Extracted Information:

```json
{
  "full_name": "G Vibu Vignesh",
  "email": "myemail@gmail.com",
  "phone_number": "9123590550",
  "current_salary_range": "12LPA",
  "desired_salary_range": "20+LPA",
  "current_job_title": "AI Engineer",
  "current_location": "Annur",
  "willing_to_relocate": true,
  "notice_period_days": 30
}
````

---

## ⚙️ Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/viboognesh/langgraph-interviewer.git
cd langgraph-agent
```

### 2. Install `uv` (Python package manager)

#### macOS/Linux:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

#### Windows (PowerShell):

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

---

### 3. Create a Virtual Environment & Install Dependencies

```bash
uv sync
```

This will automatically create a virtual environment and install dependencies listed in `pyproject.toml`.

---

### 4. Run the Application

```bash
uv run main.py
```

* You must set your `OPENAI_API_KEY` environment variable before running the app.
* If not set, the application will prompt you to enter it manually.

#### Example:

```bash
export OPENAI_API_KEY=your-api-key-here   # macOS/Linux
$env:OPENAI_API_KEY="your-api-key-here"   # Windows PowerShell
```

---

## 📂 Project Structure

```text
.
├── main.py                     # Entry point to run the LangGraph agent
├── pyproject.toml              # Project metadata and dependencies
├── README.md                   # Project documentation
└── uv.lock                     # uv lock file to create venv
```

---

## 🧪 Example Use Cases

* **HR Tech Tools**: Automate initial candidate screening.
* **Conversational Bots**: Plug into a larger recruitment assistant.
* **Information Extraction**: Demo NLP capability on structured tasks.

---

## 🧠 Tech Stack

* [LangGraph](https://github.com/langchain-ai/langgraph)
* [OpenAI GPT API](https://platform.openai.com/)
* [uv](https://github.com/astral-sh/uv) for dependency management
* Python 3.9+

---
## 🙋‍♂️ Questions?

Feel free to open an [issue](https://github.com/viboognesh/langgraph-interviewer/issues) or reach out if you need help using or extending the project.

---
