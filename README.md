# पीजी साथी · PG Saathi

उत्तराखंड के उत्पादक समूहों (पीजी) के लिए मोबाइल ऐप — हिंदी और अंग्रेज़ी (ऊपर बटन से बदलें)।
A mobile app for producer groups (PGs) in Uttarakhand — Hindi and English (switch with the button at the top).

**Prepared for USRLM by Pratyaya Jagannath and Mohan Pandey**

**© 2026 Dr. Pratyaya Jagannath. All rights reserved.** See [LICENSE](LICENSE.txt): free to use and share the unmodified app for producer-group work; no copying, modifying or redistributing the code or content without written permission.

## डाउनलोड · Download

- 📱 **Android ऐप (APK):** https://github.com/pratyayajagannath/pg-saathi/releases/latest/download/PG_Saathi.apk
- 🌐 **बिना इंस्टॉल (वेब):** https://pratyayajagannath.github.io/pg-saathi/
- 📄 **ऑफ़लाइन फ़ाइल (WhatsApp पर भेजें):** [PG_Saathi.html](PG_Saathi.html)

## क्या है · What it does

- **सीखें · Learn** — 62 विषय: पीजी गठन, बैठक, नेतृत्व, भूमिकाएँ, हिसाब-किताब, वित्तीय साक्षरता, मूल्य श्रृंखला, ब्रांड, लेबल, मार्केटिंग, Instagram, पंजीकरण (उद्यम, FSSAI, GST, PAN, ट्रेडमार्क), उत्तराखंड विशेष, प्रशिक्षण "कारोबार का सफ़र"।
- **रिकॉर्ड · Records** — सदस्य, अंश, बैठक, वाउचर, कैश बुक, लेजर, क्रय पर्ची, बिक्री, स्टॉक, संपत्ति, लाभ वितरण, MIS रिपोर्ट। सब रजिस्टर आपस में जुड़े हैं: एक बार लिखें, बाकी अपने-आप। "हिसाब की जाँच" ग़लती पकड़ती है। हर रजिस्टर एक क्लिक में प्रिंट, हस्ताक्षर के साथ।
  Members, shares, meetings, vouchers, cash book, ledger, purchase slips, sales, stock, assets, profit sharing, MIS report. All registers are linked: write once, the rest fills itself. "Check the accounts" catches mistakes. Every register prints in one click with signature lines.
- **रजिस्टर भरना सीखें + अभ्यास मोड · Learn to fill registers + practice mode.**
- **औज़ार · Tools** — व्यवसाय योजना (UKSRLM प्रारूप, Word + PDF, WhatsApp), आज के मंडी भाव (Agmarknet, ऐप के अंदर), तैयार उत्पादों के दाम (ऑनलाइन दुकानें), फ़सल-वार नमी सीमा और नमी मीटर, बाज़ार की रणनीति, रास्ता योजना, मेरी मूल्य श्रृंखला, सौदों की तुलना, मूल्य संवर्धन, दाम की सीढ़ी, कार्यशील पूँजी, MRP, लेबल, लोगो, WhatsApp/Instagram प्रचार, मार्केटिंग योजना, पंजीकरण सहायक, ग्रुप की सेहत जाँच।
- **AI से पूछें · Ask AI** — बोलकर या लिखकर; ChatGPT, Perplexity, Meta AI (WhatsApp), Gemini, Google, YouTube — सवाल अपने-आप भर जाता है।
- **डेटा सुरक्षा · Data safety** — सारा डेटा इसी फ़ोन में; रोज़ की अपने-आप कॉपी (7 दिन); हफ़्ते का बैकअप Download फ़ोल्डर में; बैकअप WhatsApp पर भेजें।
  All data stays on the phone; automatic daily copies (7 days); weekly backup file in Download; send backup on WhatsApp.

## इस्तेमाल · Use

- **Android ऐप (APK):** GitHub पर "Releases" से `PG_Saathi.apk` डाउनलोड करें → फ़ोन में खोलें → "अनजान स्रोत से इंस्टॉल" की अनुमति दें।
- **बिना इंस्टॉल (HTML):** `PG_Saathi.html` फ़ाइल WhatsApp/फ़ोन में सेव करें और Chrome में खोलें — इंटरनेट के बिना चलती है, डेटा फ़ोन में ही रहता है, किसी वेबसाइट पर नहीं जाता।
  Save `PG_Saathi.html` on the phone and open it in Chrome — works offline; data stays on the phone and is not sent to any website.

## Copyright

© 2026 Dr. Pratyaya Jagannath. All rights reserved. Prepared for USRLM by Pratyaya Jagannath and Mohan Pandey. Unauthorised copying, modification or redistribution is prohibited.

## Build

GitHub Actions (`.github/workflows/build-saathi.yml`) unzips `PG_Saathi_App.zip`, builds with Gradle 8.7 / JDK 17 and publishes the APK as a release. Android WebView app (minSdk 21, target 34), package `com.pratyaya.pgplan`.

Live mandi prices come from the open government dataset on data.gov.in (Agmarknet). The sample key gives a few rows; a free personal key can be entered in "My PG".
