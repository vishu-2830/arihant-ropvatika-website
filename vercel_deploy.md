# Vercel वर अरिहंत रोपवाटिका वेबसाइट डिप्लॉय करणे

## Vercel चे फायदे:
- ✅ विनामूल्य SSL सर्टिफिकेट
- ✅ वेगवान ग्लोबल CDN
- ✅ GitHub इंटिग्रेशन
- ✅ ऑटोमॅटिक डिप्लॉयमेंट
- ✅ कस्टम डोमेन सपोर्ट

---

## डिप्लॉयमेंट पायऱ्या:

### पायरी १: GitHub रिपॉझिटरी तयार करा

१. [GitHub] वर नोंदणी करा / लॉगिन करा
२. "New repository" वर क्लिक करा
३. Repository name: `arihant-ropvatika-website`
४. Public निवडा
५. "Create repository" वर क्लिक करा

६. आपल्या कंप्युटरवरून कोड अपलोड करा:
```bash
git init
git add .
git commit -m "Initial commit - Arihant Ropvatika Website"
git remote add origin https://github.com/yourusername/arihant-ropvatika-website.git
git push -u origin main
```

### पायरी २: Vercel वर डिप्लॉय करा

१. [Vercel] वर जा
२. "Sign up" वर क्लिक करा आणि GitHub ने कनेक्ट करा
३. "Add New..." → "Project" वर क्लिक करा
४. आपली GitHub रिपॉझिटरी निवडा (`arihant-ropvatika-website`)
५. "Deploy" वर क्लिक करा

### पायरी ३: कॉन्फिगरेशन अपडेट करा

Vercel ला Flask साठी कॉन्फिगरेशन आवश्यक आहे:

**vercel.json** फाइल तयार करा:
```json
{
  "version": 2,
  "builds": [
    {
      "src": "app.py",
      "psci": "python3"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "app.py"
    }
  ]
}
```

**requirements.txt** फाइल तपासा:
```
Flask==2.3.3
Werkzeug==2.3.7
Jinja2==3.1.2
itsdangerous==2.1.2
click==8.1.7
MarkupSafe==2.1.3
blinker==1.6.3
gunicorn==20.1.0
```

### पायरी ४: रीडिप्लॉय करा

१. GitHub वर नवीन फायल्स पुश करा:
```bash
git add .
git commit -m "Add Vercel configuration"
git push
```

२. Vercel ऑटोमॅटिक रीडिप्लॉय होईल

---

## आपली वेबसाइट URL:

डिप्लॉयमेंटनंतर आपली वेबसाइट:
`https://arihant-ropvatika-website.vercel.app`

---

## कस्टम डोमेन सेटअप (ऐच्छिक):

१. Vercel Dashboard वर "Settings" → "Domains" वर जा
२. आपला डोमेन जोडा (उदा. `arihantropvatika.com`)
३. DNS रेकॉर्ड्स अपडेट करा:
```
Type: CNAME
Name: @
Value: cname.vercel-dns.com
```

---

## ट्रबलशूटिंग:

### समस्या: "Build failed"
**सोल्यूशन:** requirements.txt मध्ये सर्व dependencies तपासा

### समस्या: "404 Error"
**सोल्यूशन:** vercel.json रूट्स तपासा

### समस्या: "Internal Server Error"
**सोल्यूशन:** Vercel logs तपासा

---

## वेबसाइट ऑप्टिमाइझेशन टिप्स:

१. **प्रतिमा ऑप्टिमाइझ करा:**
   - static/images/ फोल्डरमध्ये compressed images वापरा

२. **CSS मिनिफाय करा:**
   - फाइल आकार कमी करण्यासाठी

३. **मोबाइल ऑप्टिमाइझेशन:**
   - सर्व डिव्हाइसेसवर चांगले दिसणे

---

## तात्काळ डिप्लॉयमेंटसाठी:

**आजच डिप्लॉय करण्यासाठी:**
१. GitHub रिपॉझिटरी तयार करा (५ मिनिट)
२. Vercel वर डिप्लॉय करा (३ मिनिट)
३. आपली वेबसाइट लाइव्ह! (२ मिनिट)

**एकूण वेळ: १० मिनिट**

---

## सपोर्ट:

डिप्लॉयमेंटमध्ये कोणतीही अडचण आल्यास:
- Vercel docs: [vercel.com/docs]
- GitHub सपोर्ट
- किंवा मला विचारा

[github.com]: https://github.com
[vercel.com]: https://vercel.com
