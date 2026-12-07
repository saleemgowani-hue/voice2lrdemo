SN VOICE LR - DEMO VERSION
Bolkar Transport LR (Bilty) banayein - SN Softech Solutions
Sampark: 9993199719

Ye DEMO hai: LR PDF par "DEMO" watermark aata hai aur sirf 10 LR save hote hain.
Poora software (bina watermark, WhatsApp par PDF bhejna, QR se LR kholna, online surakshit storage) ke liye call karein.

====================================================
TARIKA 1: STREAMLIT CLOUD PAR CHALANE KE LIYE (phone/laptop dono, free)
====================================================
1. github.com par free account banayein (agar nahi hai).
2. "New repository" banayein (naam: voice-lr, Public rakhein).
3. "uploading an existing file" par click karke is folder ki ye files upload karein:
      app.py, requirements.txt, logo.png
   aur ".streamlit" folder ke andar ki config.toml bhi (folder ke saath).
   Phir "Commit changes" dabayein.
4. share.streamlit.io kholein, GitHub se login karein > "Create app" / "New app".
   - Repository: aapki voice-lr
   - Branch: main
   - Main file path: app.py
5. "Advanced settings" > Secrets mein ye daalein:
      GEMINI_API_KEY = "aapki-key"
   (Free key: aistudio.google.com/apikey par Google login se "Create API key".)
6. "Deploy" dabayein. 2-3 minute mein app ka link mil jaayega.

====================================================
TARIKA 2: WINDOWS LAPTOP PAR CHALANE KE LIYE
====================================================
1. Python 3.10+ install karein (python.org). Install karte waqt "Add Python to PATH" tick karein.
2. Is ZIP ko extract karein.
3. run.bat par double-click karein (pehli baar internet chahiye).
4. Jo notepad khule usme GEMINI_API_KEY daalein, save karein.
5. Browser mein http://localhost:8501 khulega.

====================================================
KAISE USE KAREIN
====================================================
- "Naya LR" par mic dabakar bolein, ya voice file upload karein, ya type karein. Phir "Form bharein" dabayein.
- Jo galat ho sirf wahi box edit karein. Packages/items ek se zyada jod sakte hain.
- Weight Actual/Charged mein KG, MT ya Fixed chunein.
- PDF download karein. LR apne aap "Saved LR" mein save ho jaata hai, wahan se edit karke dobara PDF bana sakte hain.
- "Company Details" page par apni company ka naam, address, GSTIN, mobile, logo aur signature daal sakte hain.

Dhyan: Streamlit Cloud ke free demo mein saved LR kuch der baad (app restart par) mit sakte hain. Isliye demo mein 10 LR hi rakhe gaye hain.
