# अरिहंत रोपवाटिका - वेबसाइट डिप्लॉयमेंट मार्गदर्शक

## वेबसाइट लाइव्ह करण्याचे पर्याय

### १. PythonAnywhere (सोपा आणि विनामूल्य पर्याय)

**फायदे:**
- विनामूल्य प्लॅन उपलब्ध
- Python आणि Flask सहज चालू होते
- कोणत्याही सेटअपची गरज नाही

**पायऱ्या:**
1. [PythonAnywhere] वर नोंदणी करा
2. "Web" टॅबवर जा आणि "Add a new web app" निवडा
3. Flask निवडा आणि Python 3.9+ निवडा
4. आपला कोड अपलोड करा
5. वेब अॅप स्टार्ट करा

### २. Vercel (आधुनिक आणि वेगवान)

**फायदे:**
- विनामूल्य SSL सर्टिफिकेट
- वेगवान डिलिव्हरी
- GitHub इंटिग्रेशन

**पायऱ्या:**
1. [Vercel] वर नोंदणी करा
2. GitHub ने कनेक्ट करा
3. रिपॉझिटरी इंपोर्ट करा
4. ऑटोमॅटिक डिप्लॉय होईल

### ३. Railway (सोपा आणि शक्तिशाली)

**फायदे:**
- विनामूल्य टायर उपलब्ध
- डेटाबेस सपोर्ट
- सोपा डिप्लॉयमेंट

**पायऱ्या:**
1. [Railway] वर नोंदणी करा
2. GitHub रिपॉझिटरी कनेक्ट करा
3. डिप्लॉय करा

### ४. Render (व्यावसायिक दर्जाचा)

**फायदे:**
- विनामूल्य प्लॅन
- SSL आणि कस्टम डोमेन
- चांगला परफॉर्मन्स

**पायऱ्या:**
1. [Render] वर नोंदणी करा
2. "New Web Service" निवडा
3. GitHub कनेक्ट करा
4. डिप्लॉय करा

---

## शिफारस: PythonAnywhere (सर्वात सोपा)

### तपशील पायऱ्या:

१. **नोंदणी करा:**
   - [pythonanywhere.com] वर जा
   - "Create a Beginner account" वर क्लिक करा

२. **नवीन वेब अॅप तयार करा:**
   - Dashboard वर "Web" टॅब निवडा
   - "Add a new web app" वर क्लिक करा
   - "Flask" निवडा
   - Python 3.9 निवडा

३. **कोड अपलोड करा:**
   - "Files" टॅब वर जा
   - "Upload a file" वर क्लिक करा
   - सर्व फायल्स अपलोड करा:
     - app.py
     - requirements.txt
     - templates/ फोल्डर
     - static/ फोल्डर

४. **डिपेंडन्सी इंस्टॉल करा:**
   - "Consoles" टॅब वर जा
   - "Bash" निवडा
   - रन करा: `pip install -r requirements.txt`

५. **वेब अॅप कॉन्फिगर करा:**
   - "Web" टॅब वर परत जा
   - WSGI configuration मध्ये:
     - Source code: `/home/yourusername/mysite/flask_app.py`
     - Working directory: `/home/yourusername/mysite`

६. **वेब अॅप रीलोड करा:**
   - "Web" टॅब वर "Reload" बटण दाबा

७. **आपली वेबसाइट तपासा:**
   - `yourusername.pythonanywhere.com` वर जा

---

## वेबसाइट URL उदाहरणे:

- PythonAnywhere: `arihantropvatika.pythonanywhere.com`
- Vercel: `arihant-ropvatika.vercel.app`
- Railway: `arihant-ropvatika.up.railway.app`
- Render: `arihant-ropvatika.onrender.com`

---

## अतिरिक्त टिप्स:

### कस्टम डोमेन सेटअप करणे:
१. डोमेन खरेदी करा (उदा. GoDaddy, BigRock)
२. DNS सेटिंग्ज अपडेट करा
३. होस्टिंग प्लॅटफॉर्मवर डोमेन जोडा

### SSL सर्टिफिकेट:
- बहुतेक प्लॅटफॉर्म विनामूल्य SSL प्रदान करतात
- HTTPS आवश्यक आहे ग्राहकांच्या विश्वासासाठी

### वेबसाइट ऑप्टिमाइझेशन:
- प्रतिमा कॉम्प्रेस करा
- CSS आणि JS मिनिफाय करा
- फास्ट लोडिंग सुनिश्चित करा

---

## तात्काळ डिप्लॉयमेंटसाठी:

आजच वेबसाइट लाइव्ह करण्यासाठी **PythonAnywhere** वर जा. हा सर्वात सोपा आणि वेगवान पर्याय आहे.

**फक्त १० मिनिटांत आपली वेबसाइट लाइव्ह होईल!**

[pythonanywhere.com]: https://www.pythonanywhere.com
[vercel.com]: https://vercel.com
[railway.app]: https://railway.app
[render.com]: https://render.com
