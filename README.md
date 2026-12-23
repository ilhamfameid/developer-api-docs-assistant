\# Developer API Documentation Assistant



Chatbot RAG berbasis Langflow yang menjawab pertanyaan developer pemula

dari dokumentasi API (Gemini API), dengan guardrail anti-halusinasi.



\## Alur

\- Flow 1: Read File → Split Text → Embedding → Astra DB

\- Flow 2: Chat Input → Astra DB (search) → Parser → Prompt Template → Gemini → Chat Output



\## Tech

Langflow, Astra DB (vector, 3072 dim), Google Gemini



\## Cara pakai

1\. Import file JSON di folder `flow/` ke Langflow.

2\. Isi token Astra DB dan Gemini API key sendiri di komponen.

3\. Buat collection (Bring your own, dimension sesuai model embedding).

4\. Upload dokumen di Read File, jalankan Flow 1 sekali, lalu tes di Playground.





