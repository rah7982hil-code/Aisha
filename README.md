# 📲 AISHA AI – Android Installable PWA Guide

यह फ़ोल्डर (`aisha-ai-pwa/`) **अशोक जी** के लिए तैयार एक पूरा **Offline-First Progressive Web App (PWA)** है।

## फ़ोल्डर में क्या है?
- `index.html` — पूरा AISHA AI v2.0 ऐप (Voice, Wake Word, Notes, Reminders, Expense Tracker, Hindi-English Dictionary, Planner, Calculator, Writing Studio)
- `manifest.webmanifest` — Android होम-स्क्रीन ऐप नाम, रंग, आइकन और शॉर्टकट
- `sw.js` — Offline Service Worker (इंटरनेट बंद होने पर भी ऐप खुलता है और काम करता है)
- `icons/` — Aisha के प्यारे Avatar वाले `192×192`, `512×512` और Android Adaptive `maskable-512.png` आइकन

## Android फ़ोन में इंस्टॉल करने के 3 आसान चरण
1. इस `aisha-ai-pwa/` फ़ोल्डर को किसी भी मुफ़्त HTTPS होस्टिंग पर अपलोड करें:
   - **GitHub Pages**, **Netlify Drop**, या **Vercel**
2. अपने **Android फ़ोन के Chrome ब्राउज़र** में वह लिंक खोलें।
3. ऊपर दिखने वाले **"📲 इंस्टॉल करें"** बटन पर दबाएँ (या Chrome के `⋮` मेनू → **"Install app" / "Add to Home screen"** चुनें)।

एक बार इंस्टॉल होने के बाद:
- होम स्क्रीन पर **AISHA AI** का असली ऐप आइकन दिखने लगेगा।
- बिना एड्रेस बार के फुल-स्क्रीन खुलेगा।
- पहली बार खुलने के बाद **बिना इंटरनेट (Offline)** भी पूरा ऐप चलेगा!
- नोट्स, रिमाइंडर, खर्च, शब्दकोश और चैट आपके फ़ोन में निजी व सुरक्षित रहेंगे।

## लोकल कंप्यूटर पर टेस्ट करना
```bash
cd aisha-ai-pwa
python3 -m http.server 8080
```
फिर ब्राउज़र में `http://localhost:8080` खोलें।

---
Created with ❤️ for Ashok Ji.
