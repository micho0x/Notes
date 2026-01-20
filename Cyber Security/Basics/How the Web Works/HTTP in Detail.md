
# 🌐 HTTP & HTTPS - Full Notes

---

## 🔗 What is HTTP?

**HTTP** = _HyperText Transfer Protocol_  
هو بروتوكول (protocol) يعني **قواعد وتنظيمات** بتحدد إزاي جهازك يتكلم مع السيرفر.

📌 **بيعمل إيه؟**  
لما تفتح موقع (زي فيسبوك أو يوتيوب)، جهازك بيبعت "HTTP request" للسيرفر، والسيرفر بيرد بـ "HTTP response" فيها الصفحة اللي طلبتها.

❗ **عيبه:** HTTP مش بيأمن الداتا اللي بتتبعت (يعني أي حد يقدر يشوفها لو بيتجسس).

---

## 🔐 What is HTTPS?

**HTTPS** = _HTTP Secure_  
هو نفس البروتوكول، لكن بيأمن الاتصال باستخدام **تشفير (encryption)**.  
يعني محدش يقدر يشوف أو يعدل الداتا وأنت بتتصفح.

---

## 🧭 What is a URL?

**URL** = _Uniform Resource Locator_  
هو العنوان الكامل لأي صفحة على الإنترنت، وبيحدد للمتصفح يروح فين بالظبط.

### 📦 مكونات الـ URL:

|العنصر|الشرح|
|---|---|
|`Scheme`|نوع البروتوكول `http` أو `https`|
|`User`|اسم المستخدم والباسورد (لو الخدمة بتطلبهم في اللينك)|
|`Host/Domain`|اسم الدومين أو الـ IP الخاص بالسيرفر|
|`Port`|رقم المنفذ اللي السيرفر بيسمع عليه (افتراضي 80 للـ HTTP، و443 للـ HTTPS)|
|`Path`|المسار (اسم الملف أو الصفحة اللي عايز تدخلها)|
|`Query String`|البيانات اللي بتتبعت في اللينك بعد علامة `?`|
|`Fragment`|الجزء اللي المتصفح يوصله جوه الصفحة (بعد `#`)|

📌 **مثال على URL كامل:**

```
http://user:password@tryhackme.com:80/view-room?id=1#task3
```

---

## 📡 Requests & Responses

### ✅ Request Example:

```http
GET / HTTP/1.1
Host: tryhackme.com
User-Agent: Mozilla/5.0 Firefox/87.0
Referer: https://tryhackme.com/
```

### 📩 Response Example:

```http
HTTP/1.1 200 OK
Server: nginx/1.15.8
Date: Fri, 09 Apr 2021 13:34:03 GMT
Content-Type: text/html
Content-Length: 98

<html>
<head>
  <title>TryHackMe</title>
</head>
<body>
  Welcome To TryHackMe.com
</body>
</html>
```

---

## 🧰 HTTP Methods

|Method|بيعمل إيه؟|مثال عملي|
|---|---|---|
|**GET**|جلب بيانات بدون تعديل|لما تفتح صفحة أو تشوف بوست|
|**POST**|إرسال بيانات جديدة|لما تسجل أو تعمل كومنت|
|**PUT**|تعديل بيانات موجودة|لما تعدل بوست أو تحديث بيانات الحساب|
|**DELETE**|حذف بيانات|لما تمسح كومنت أو حساب|

---

## 🧾 HTTP Status Codes

### يعني إيه Status Code؟

هو رقم بيقول للعميل (client) حصل إيه في الطلب:

|المدى|المعنى|
|---|---|
|`100–199`|معلومات (Informational)|
|`200–299`|نجاح (Success)|
|`300–399`|تحويل (Redirection)|
|`400–499`|خطأ من العميل (Client Error)|
|`500–599`|خطأ من السيرفر (Server Error)|

### 📌 Common Status Codes

| Code                        | المعنى                                    |
| --------------------------- | ----------------------------------------- |
| `200 OK`                    | تم الطلب بنجاح.                           |
| `201 Created`               | تم إنشاء مورد جديد.                       |
| `301 Moved Permanently`     | الصفحة اتنقلت بشكل دائم.                  |
| `302 Found`                 | الصفحة اتحركت مؤقتًا (redirect مؤقت).     |
| `400 Bad Request`           | الطلب ناقص أو فيه حاجة غلط.               |
| `401 Unauthorized`          | محتاج تسجيل دخول (authentication).        |
| `403 Forbidden`             | مش مسموح لك تشوف الصفحة حتى لو سجلت دخول. |
| `404 Not Found`             | الصفحة مش موجودة.                         |
| `405 Method Not Allowed`    | الميثود اللي استخدمتها مش مسموح بيها.     |
| `500 Internal Server Error` | مشكلة داخلية في السيرفر.                  |
| `503 Service Unavailable`   | السيرفر مشغول أو تحت الصيانة.             |
| `429  A lot of Requests`    |                                           |

---

## 🧾 Headers

### ✅ Request Headers (من الجهاز → للسيرفر)

|Header|شرح|
|---|---|
|**Host**|بيحدد اسم الدومين اللي عاوز توصله.|
|**User-Agent**|اسم المتصفح وإصداره.|
|**Content-Length**|طول البيانات اللي بتبعتها (زي لما تبعت فورم).|
|**Accept-Encoding**|نوع الضغط اللي متصفحك بيدعمه.|
|**Cookie**|بيانات بتتبعت علشان السيرفر يفتكرك.|

---

### 📩 Response Headers (من السيرفر → للمتصفح)

|Header|شرح|
|---|---|
|**Set-Cookie**|السيرفر بيبعتلك الكوكيز اللي هيخزنها في جهازك.|
|**Cache-Control**|يحدد المتصفح يخزن الصفحة دي قد إيه قبل ما يطلبها تاني.|
|**Content-Type**|نوع المحتوى: HTML, CSS, JS, JSON, PDF... إلخ.|
|**Content-Encoding**|نوع الضغط المستخدم لتصغير حجم البيانات.|

---

## 🍪 Cookies

### 📌 يعني إيه Cookies؟

هي معلومات صغيرة السيرفر بيخزنها على جهازك عشان:

- يفتكرك لما تدخل تاني
    
- يعرف إنت مين (بعد ما تسجل دخول)
    
- يحتفظ بإعداداتك (زي اللغة أو التيم)
    

📦 بتتبعت لما السيرفر يرد بـ **Set-Cookie**، وبعد كده كل طلب بيبعت الكوكيز دي تاني.

### 🔐 مهمة في:

- تسجيل الدخول
    
- الـ sessions
    
- حفظ الحالة (state)
    

📸 **رابط الصورة التوضيحية**:  
[Cookies Diagram](https://tryhackme-images.s3.amazonaws.com/user-uploads/5c549500924ec576f953d9fc/room-content/a2117dc267fbb169e38be77c7af44027.png)

---

## 🔍 إزاي تشوف الكوكيز في متصفحك؟

1. افتح موقع معين
    
2. اضغط كليك يمين → "Inspect" أو F12
    
3. روح لـ تبويب **Network**
    
4. اختار أي request → شوف تبويب **Cookies**
    

---
