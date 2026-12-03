# 🧾 Sales Recording Using OCR

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://sales-recording-using-ocr.vercel.app)
[![Backend](https://img.shields.io/badge/Backend-Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)](https://render.com)
[![OCR Engine](https://img.shields.io/badge/OCR-PaddleOCR-2932E1?style=for-the-badge)](https://github.com/PaddlePaddle/PaddleOCR)
[![Database](https://img.shields.io/badge/Database-Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com)

An end-to-end automated data extraction pipeline and full-stack web application that digitizes sales receipts and invoices. The system extracts raw text using **PaddleOCR**, leverages a **Large Language Model (LLM)** to parse unstructured text into clean JSON schemas, and persists validated sales records directly into **Supabase**.

---

## ✨ Key Features

* **Automated Text Extraction:** High-accuracy receipt and invoice scanning powered by **PaddleOCR**.
* **LLM-Powered Structuring:** Transforms noisy, unstructured OCR output into normalized, schema-validated JSON (merchant details, invoice numbers, line items, taxes, and totals).
* **Persistent Storage:** Automatically stores structured sales records in **Supabase** for querying, auditing, and reporting.
* **Full-Stack Web Interface:** Responsive frontend hosted on **Vercel** connected to a Python backend API deployed on **Render**.

---

## 🏗️ System Architecture

```text
┌───────────────────┐     ┌──────────────────┐     ┌──────────────────┐     ┌───────────────────┐
│  Frontend (UI)    │────▶│  Backend API     │────▶│   PaddleOCR      │────▶│    LLM Parser     │
│  (Vercel)         │     │  (Render/Python) │     │  (Text Extract)  │     │ (JSON Structure)  │
└───────────────────┘     └──────────────────┘     └──────────────────┘     └─────────┬─────────┘
                                                                                      │
┌───────────────────┐                                                                 │
│  Supabase DB      │◀────────────────────────────────────────────────────────────────┘
│  (Sales Records)  │
└───────────────────┘
```

### Pipeline Workflow
1. **Document Upload:** The user uploads an image or scan of a receipt/invoice via the web interface.
2. **OCR Processing:** The backend preprocesses the image and runs **PaddleOCR** to extract raw text lines and bounding coordinates.
3. **Semantic Parsing:** Raw text is sent to an **LLM** with structured output instructions to extract key financial fields.
4. **Database Persistence:** The structured payload is validated and inserted into **Supabase**.

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | HTML5, CSS3, JavaScript (Deployed on [Vercel](https://sales-recording-using-ocr.vercel.app)) |
| **Backend** | Python (`main.py` & `backend/`, Deployed on Render) |
| **OCR Engine** | PaddleOCR |
| **AI / Structuring** | Large Language Model (LLM) API |
| **Database** | Supabase (PostgreSQL) |

---

## 📂 Repository Structure

```text
Sales-Recording-Using-OCR/
├── backend/              # API routes, OCR processing, LLM parser, and DB handlers
├── frontend/             # Client-side web application files
├── main.py               # Main application entry point
├── render.yaml           # Render deployment configuration
├── runtime.txt           # Python runtime specification
├── DEPLOYMENT.md         # Detailed deployment instructions
├── project_tree.txt      # Full directory tree reference
└── README.md             # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites

* **Python 3.9+**
* **Supabase Account & Project** (URL and Service/Anon Key)
* **LLM API Key** (e.g., Gemini / OpenAI / Groq)

### Local Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/abhishek052005/Sales-Recording-Using-OCR.git](https://github.com/abhishek052005/Sales-Recording-Using-OCR.git)
   cd Sales-Recording-Using-OCR
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate        # On Linux/macOS
   venv\Scripts\activate           # On Windows
   ```

3. **Install dependencies:**
   ```bash
   pip install -r backend/requirements.txt
   ```
   *(Note: Update the path above if your `requirements.txt` is located in the root directory.)*

4. **Configure environment variables:**
   Create a `.env` file in the root (or `backend/`) directory:
   ```env
   LLM_API_KEY=your_llm_api_key_here
   SUPABASE_URL=[https://your-project-id.supabase.co](https://your-project-id.supabase.co)
   SUPABASE_KEY=your_supabase_anon_or_service_key
   ```

5. **Run the backend server:**
   ```bash
   python main.py
   ```

6. **Launch the frontend:**
   Open `frontend/index.html` in your browser or serve it using a local development server (e.g., VS Code Live Server).

---

## 📊 Sample Structured Output

Given a raw receipt image, the pipeline outputs and stores structured JSON in the following format:

```json
{
  "merchant_name": "Metro Cash & Carry",
  "invoice_number": "INV-2026-0914",
  "date": "2026-12-03",
  "items": [
    {
      "item_name": "Thermal Receipt Paper (Pack of 10)",
      "quantity": 2,
      "unit_price": 450.00,
      "total_price": 900.00
    },
    {
      "item_name": "Handheld Barcode Scanner",
      "quantity": 1,
      "unit_price": 1850.00,
      "total_price": 1850.00
    }
  ],
  "subtotal": 2750.00,
  "tax": 495.00,
  "grand_total": 3245.00,
  "currency": "INR"
}
```

---

## 🌐 Deployment

* **Frontend:** Automatically deployed via **Vercel** at [sales-recording-using-ocr.vercel.app](https://sales-recording-using-ocr.vercel.app).
* **Backend:** Configured via `render.yaml` and `runtime.txt` for **Render**. See [DEPLOYMENT.md](./DEPLOYMENT.md) for step-by-step deployment and CORS configuration details.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/abhishek052005/Sales-Recording-Using-OCR/issues).

---

## 👤 Author

**Abhishek Tiwari**
* GitHub: [@abhishek052005](https://github.com/abhishek052005)
