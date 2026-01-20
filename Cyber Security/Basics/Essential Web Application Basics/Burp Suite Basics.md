
# 🧰 Burp Suite — Overview, Tools, and Versions

---

## 🌐 What is Burp Suite?

**Burp Suite** هي أداة (Framework) معمولة بلغة **Java**.  
بتُستخدم في **اختبار اختراق تطبيقات الويب (Web Application Pentesting)**.

🎯 تعتبر من **الأساسيات لأي حد داخل مجال Web Security**، ومش بس للويب، لكن أهم وأقوى استخدام ليها في الويب.

> ✨ هي عبارة عن **وسيط (Proxy)** بين المتصفح (Browser) والسيرفر (Server)  
> يعني بتقدر **تشوف، تعترض، وتعدّل الترافيك** اللي رايح أو جاي من الموقع.

Burp Suite فيها **أدوات كتيرة (Plugins/Modules)** كل أداة ليها وظيفة محددة، وهنشرحهم تحت.

---

## 🧪 Burp Suite Core Tools

---

### 🔌 1. **Proxy** — أداة الاعتراض

- بتسمحلك **تعترض الـ HTTP Requests والـ Responses**.
    
- تقدر **توقف الترافيك، تعدل فيه، تبعته أو تمنعه**.
    
- أساسي جدًا في أي تحليل Web App.
    

> 🎯 مثال: لو المستخدم بعت Cookie أو token، تقدر تعدّل عليه قبل ما يوصله للسيرفر.

---

### 🔁 2. **Repeater** — أداة التكرار

- بتستخدمها علشان **تجرب نفس الطلب (request) أكتر من مرة**.
    
- تقدر تعدّل فيه وتعيد إرساله وتشوف الرد مباشرة.
    

> 🔍 مفيد في تجربة Payloads زي SQLi أو XSS يدويًا.

🔗 [TryHackMe Repeater Room](https://tryhackme.com/room/burpsuiterepeater)

---

### 💥 3. **Intruder** — أداة الهجوم

- بتستخدمها علشان تبعت **عدد كبير من الريكويستات بسرعة**.
    
- مفيدة جدًا في:
    
    - Brute Force 🪓
        
    - Fuzzing 💣
        

⚠️ النسخة المجانية بطيئة جدًا في Intruder، لكن شغالة للتجريب.

🔗 [TryHackMe Intruder Room](https://tryhackme.com/room/burpsuiteintruder)

---

### 🔐 4. **Decoder** — أداة التشفير/الفك

- تقدر تفك تشفير (decode) أو تعمل encode للبيانات.
    
- مفيد لما تقابل بيانات مش مفهومة (زي Base64, URL encoding).
    

> ✨ سريعة وسهلة بدل ما تروح تستخدم موقع خارجي.

🔗 [TryHackMe Decoder Room](https://tryhackme.com/room/burpsuiteom)

---

### 🆚 5. **Comparer** — أداة المقارنة

- بتقارن بين **requestين أو responseين**.
    
- تقدر تشوف الفرق على مستوى الكلمات أو البايت.
    

> 💡 مفيد جدًا لما تجرب Payloads وعاوز تعرف رد السيرفر اتغير إزاي.

🔗 [TryHackMe Comparer Room](https://tryhackme.com/room/burpsuiteom)

---

### 🎲 6. **Sequencer** — أداة تحليل العشوائية

- بتحلل الـ **tokens** أو **session IDs** اللي السيرفر بيبعتهالك.
    
- بتحدد هل القيم دي **عشوائية وآمنة ولا لأ**.
    

> 😈 لو التوكن سهل التنبؤ به، ممكن يتكسر بسهولة وتتحكم في جلسات المستخدمين.

🔗 [TryHackMe Sequencer Room](https://tryhackme.com/room/burpsuiteom)

---

## 🧩 Burp Suite Versions — أنواع برب سويت

Burp Suite متقسّمة لـ 3 نسخ:

|النوع|مجاني؟|وصف الاستخدام|
|---|---|---|
|**Community**|✅ مجاني|النسخة المجانية للمبتدئين، فيها أدوات أساسية بس ببعض القيود (Intruder بطيء، مفيش Scanner).|
|**Professional**|❌ مدفوعة|النسخة الكاملة للمحترفين، فيها كل الأدوات + سرعة + Scanner + Extensions.|
|**Enterprise**|❌ مدفوعة|مخصصة للشركات، بتعمل اختبار تلقائي (Automated Scanning) لعدد كبير من المواقع.|

---

### 📌 مقارنة سريعة بين النسخ:

|الأداة|Community|Professional|Enterprise|
|---|---|---|---|
|Proxy|✅|✅|✅|
|Repeater|✅|✅|✅|
|Intruder|⏳ بطيء|⚡ سريع|✅|
|Scanner|❌|✅|✅|
|Extensions|محدود|✅|❌|
|Automation|❌|❌|✅|

---

## ✅ Summary

|العنصر|التفاصيل|
|---|---|
|ما هي Burp Suite؟|أداة اختراق لتطبيقات الويب – وسيط بين المتصفح والسيرفر – فيها أدوات كثيرة|
|أهم الأدوات|Proxy – Repeater – Intruder – Decoder – Comparer – Sequencer|
|النسخ المتوفرة|Community (مجاني) – Professional (مدفوع) – Enterprise (لشركات)|

---

