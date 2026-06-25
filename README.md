# ELTarekFlight - AI-Powered Flight Assistant

ELTarekFlight is an intelligent, conversational flight booking and inquiry assistant. Powered by Large Language Models (via the OpenAI SDK compatible with Groq/Gemini) and equipped with **Function Calling (Tools)**, the assistant can seamlessly query an internal SQLite database to fetch flight availability and book tickets on behalf of the user.

## 🚀 Features

* **Conversational AI:** A polite, concise assistant that follows a strict 1-sentence answer constraint for quick customer service.
* **Function Calling / Tool Use:** The LLM dynamically detects when it needs to search flights or book a ticket and executes the backend Python code automatically.
* **Database Persistence:** Automatically initializes and manages local SQLite tables for `flight` and `ticket` records, pre-seeding sample flights on startup.
* **Interactive Web UI:** Built with a clean, conversational user interface via Gradio.

---

## 🛠️ Architecture & Tools Available to the AI

The assistant has access to the following native Python functions via the OpenAI Tool API:

1.  `get_all_flights`: Fetches every active flight route stored in the database.
2.  `get_flights(city)`: Filters and displays flight details for a specific destination city.
3.  `book_ticket(user_national_id, user_name, user_number, flight_id)`: Books a specific flight and logs the user's information securely in the database.
