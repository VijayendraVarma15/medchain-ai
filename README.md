# medchain-ai
🩺 MedChain AI
A beginner-friendly AI + Blockchain-based health diagnostics tool that empowers users to analyze medical prescriptions, detect conditions like PCOS, and securely store results on the blockchain for tamper-proof health verification.

▶️ Live Demo: Coming Soon
🧠 Built for: BlackDog AI Hackathon 2025
⏳ Status: In Progress | Submission Deadline: July 22, 2025

🚀 Overview
MedChain AI bridges AI-powered medical analysis with blockchain integrity. It allows users—especially from remote or underserved areas—to upload medical documents or prescriptions, which are then analyzed by AI models for early diagnosis (like PCOS detection or medicine validation). The result is securely stored via a smart contract on an EVM-compatible blockchain, creating transparent, immutable, and patient-owned medical records.
🖼️ How It Works
User uploads a prescription or medical image.

AI backend (Flask + OCR) extracts and analyzes text for key indicators.

Diagnosis result is returned (e.g., "Possible PCOS Detected").

The result is optionally pushed to a smart contract on Polygon Mumbai.

Health data is stored immutably and associated with the user wallet.
