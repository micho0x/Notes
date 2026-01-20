

## 🧠 **HTTP Request Headers & Request Body**

---

### 🔹 **Request Headers**

> الهيدر في الريكوست بيكون معلومات إضافية بيتبعت مع الطلب (request) للسيرفر. الهدف منه إنه يعرف معلومات عن الطلب أو الجهاز اللي باعت الطلب.

#### 📌 Common Request Headers:

|Header Name|مثال|معناها|
|---|---|---|
|`Host`|`Host: tryhackme.com`|بيحدد اسم السيرفر اللي إحنا بنبعت له الريكوست.|
|`User-Agent`|`User-Agent: Mozilla/5.0`|بيقول للسيرفر نوع المتصفح أو الجهاز اللي بعت الريكوست.|
|`Referer`|`Referer: https://www.google.com/`|بيقول السيرفر إن الريكوست دي جاية من صفحة معينة.|
|`Cookie`|`Cookie: user_type=student; room=introtowebapplication;`|بيبعت معلومات السيرفر كان خزنها قبل كده في المتصفح (cookies).|
|`Content-Type`|`Content-Type: application/json`|بيشرح نوع الداتا اللي متبعتة في الريكوست.|

---

### 🔸 **Request Body**

> الـ **Body** هو المكان اللي بنحط فيه البيانات اللي عايزين نبعتها للسيرفر، وده بيكون في طلبات زي `POST` أو `PUT`.

#### 📦 Common Formats:

---

### ✅ **1. URL Encoded**

- النوع ده بيكون بالشكل:
    
    ```
    key=value&key2=value2
    ```
    
- اسمه `application/x-www-form-urlencoded`
    
- مثال:
    

```http
POST /profile HTTP/1.1
Host: tryhackme.com
Content-Type: application/x-www-form-urlencoded

name=Aleksandra&age=27&country=US
```

---

### 📑 **2. Form Data**

- اسمه `multipart/form-data`
    
- بيتستخدم لما نرفع ملفات أو صور.
    
- البيانات بتكون متقسمة بجزء اسمه boundary.
    
- مثال:
    

```http
POST /upload HTTP/1.1
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="username"

aleksandra
------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="profile_pic"; filename="aleksandra.jpg"
Content-Type: image/jpeg

[Binary Data Here]
------WebKitFormBoundary7MA4YWxkTrZu0gW--
```

---

### 🔧 **3. JSON**

- النوع ده مشهور جدًا في APIs.
    
- شكله بيكون زي object في JavaScript.
    
- اسمه `application/json`
    
- مثال:
    

```http
POST /api/user HTTP/1.1
Content-Type: application/json

{
    "name": "Aleksandra",
    "age": 27,
    "country": "US"
}
```

---

### 🧾 **4. XML**

- النوع ده قديم شوية بس لسه مستخدم.
    
- اسمه `application/xml`
    
- شكله بيكون Tags زي HTML.
    
- مثال:
    

```http
POST /api/user HTTP/1.1
Content-Type: application/xml

<user>
    <name>Aleksandra</name>
    <age>27</age>
    <country>US</country>
</user>
```

---

### 🔁 ملخص سريع

| النوع       | الشكل                   | الاستخدام                 |
| ----------- | ----------------------- | ------------------------- |
| URL Encoded | `key=value&key2=value2` | فورمات بسيط للـ form data |
| Form Data   | multipart + boundary    | رفع ملفات وصور            |
| JSON        | `{ "key": "value" }`    | APIs الحديثة              |
| XML         | `<key>value</key>`      | APIs قديمة أو أنظمة قديمة |

---

## 📥 HTTP Response Headers & Body

> لما السيرفر يرد على طلب HTTP، بيبعت مجموعة من **Response Headers** + **Response Body**.  
> الهيدرز بتكون معلومات بتوضح للبراوزر إزاي يتعامل مع الريسبونس، والـ Body فيه المحتوى الفعلي (زي HTML أو JSON).



### 🔑 **Required Response Headers**

دي أهم الهيدرز اللي بتتكرر في كل رد من السيرفر تقريبًا.

|Header|مثال|معناها|
|---|---|---|
|`Date`|`Date: Fri, 23 Aug 2024 10:43:21 GMT`|التاريخ والوقت اللي اتعمل فيه الريسبونس من السيرفر.|
|`Content-Type`|`Content-Type: text/html; charset=utf-8`|نوع المحتوى اللي السيرفر بيبعته (HTML, JSON, Image...)، وكمان الترميز (زي UTF-8).|
|`Server`|`Server: nginx`|نوع السوفتوير اللي بيشغل السيرفر. مفيد في الديباج، لكن ممكن يسرّب معلومات للمهاجم.|



### 🧩 **Other Common Response Headers**

|Header|مثال|معناها|
|---|---|---|
|`Set-Cookie`|`Set-Cookie: sessionId=38af1337es7a8`|السيرفر بيبعت كوكيز للبراوزر علشان يحتفظ بالجلسة (session). مهم جدًا تستخدم `HttpOnly` و `Secure` عشان الحماية.|
|`Cache-Control`|`Cache-Control: max-age=600`|بيحدد المدة اللي البراوزر يحتفظ فيها بالريسبونس قبل ما يطلبه تاني. ممكن كمان يمنع الكاش خالص باستخدام `no-cache`.|
|`Location`|`Location: /index.html`|بيتستخدم في الريدايركت (لما السيرفر ينقل المستخدم لصفحة تانية). لازم تتحقق من القيم دي كويس عشان تمنع **open redirect**.|



### 🛑 ملاحظات أمنية على Response Headers:

|الهيدر|المخاطر المحتملة|الحماية|
|---|---|---|
|`Server`|ممكن يكشف نوع السيرفر ونسخته للمهاجم.|الأفضل تخفيه أو تغيره لقيمة وهمية.|
|`Set-Cookie`|لو من غير `HttpOnly` و `Secure` ممكن يتسرّب أو يتسرق.|لازم تضيف: `HttpOnly; Secure; SameSite=Strict`|
|`Location`|ممكن يستغله المهاجم في تحويل المستخدمين لمواقع خبيثة.|تحقق كويس من القيم، وما تخليش المستخدم يعدّلها.|



### 📦 Response Body

> ده الجزء اللي بيحتوي على البيانات الفعلية اللي السيرفر بيبعته. ممكن يكون HTML، JSON، صورة، ملف PDF... إلخ.

#### 🧠 مثال:

```html
<!DOCTYPE html>
<html>
  <head><title>Welcome</title></head>
  <body><h1>Hello, user!</h1></body>
</html>
```

🛡️ **أمان الـ Body**:

- لو فيه بيانات جاية من المستخدم (user input)، لازم يتم:
    
    - **Sanitize** (تنضيفها من الأكواد الضارة)
        
    - **Escape** (الهروب من الرموز الخاصة زي `<`, `>`, `"`)
        
- ده بيمنع هجمات زي **XSS** (Cross-Site Scripting).
    



### 🔁 مقارنة سريعة

|العنصر|دوره|ملاحظات|
|---|---|---|
|**Response Headers**|معلومات عن الرد (نوعه، تاريخه، الكوكيز...)|بتساعد البراوزر يفهم ويتصرف صح.|
|**Response Body**|المحتوى الفعلي (HTML، JSON...)|لازم يتنضف كويس من أي مدخلات مستخدم.|

---


## 🛡️ HTTP Security Headers

> الهيدر دي بتتحط في الريسبونس من السيرفر علشان **تحمي الموقع** من هجمات زي XSS و Clickjacking وغيرها. بتدي تعليمات للبراوزر إزاي يتعامل مع المحتوى.



### 🔐 1. Content-Security-Policy (CSP)

> الهدف الأساسي من الـ CSP إنه يحدد إيه المصادر المسموح للموقع يستخدمها (زي سكربتات، ستايلات...).

#### ✅ مثال:

```http
Content-Security-Policy: default-src 'self'; script-src 'self' https://cdn.tryhackme.com; style-src 'self'
```

#### 🧠 شرح العناصر:

|Directive|معناها|
|---|---|
|`default-src 'self'`|يعني أي حاجة مش متحدد ليها مصدر، يتم تحميلها فقط من نفس الموقع (self).|
|`script-src 'self' https://cdn.tryhackme.com`|السكربتات المسموح بيها لازم تكون من نفس الموقع أو من `cdn.tryhackme.com`.|
|`style-src 'self'`|الـ CSS Styles لازم تيجي من نفس الموقع بس.|

🔒 الـ CSP بيساعد في منع XSS لأنه بيمنع تحميل سكربتات من مواقع مش موثوقة.



### 🧷 2. Strict-Transport-Security (HSTS)

> بيجبر البراوزر يستخدم **HTTPS** دايمًا، حتى لو المستخدم كتب العنوان بدون HTTPS.

#### ✅ مثال:

```http
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
```

#### 🧠 شرح العناصر:

|Directive|معناها|
|---|---|
|`max-age=63072000`|المدة الزمنية بالثواني (هنا: سنتين) اللي البراوزر يفتكر فيها يستخدم HTTPS فقط.|
|`includeSubDomains`|يطبق نفس القاعدة على كل الساب دومينز.|
|`preload`|ممكن ينضاف لقائمة جاهزة داخل المتصفحات عشان تطبق HSTS من أول زيارة.|

⚠️ مفيد جدًا ضد الهجمات اللي بتحاول تخلي الاتصال يرجع HTTP بدل HTTPS.



### 📛 3. X-Content-Type-Options

> بيمنع البراوزر إنه "يتوقع" نوع الملف من نفسه.

#### ✅ مثال:

```http
X-Content-Type-Options: nosniff
```

#### 🧠 شرح:

|Directive|معناها|
|---|---|
|`nosniff`|البراوزر ما يحاولش يتخمن نوع الملف (MIME Type)، ولازم يعتمد على `Content-Type`.|

🔒 مفيد جدًا ضد بعض أنواع XSS اللي بتشتغل بسبب غلط في نوع الملف.



### 🔍 4. Referrer-Policy

> بتحكم في كمية المعلومات اللي بتتبعت عن الصفحة الأصل لما المستخدم يروح لرابط خارجي.

#### ✅ أمثلة:

```http
Referrer-Policy: no-referrer
Referrer-Policy: same-origin
Referrer-Policy: strict-origin
Referrer-Policy: strict-origin-when-cross-origin
```

#### 🧠 شرح السياسات:

|Policy|معناها|
|---|---|
|`no-referrer`|مش هيبعت أي معلومات عن الصفحة اللي جا منها المستخدم.|
|`same-origin`|يبعّت الريفرر بس لو الرابط الجديد في نفس الدومين.|
|`strict-origin`|يبعّت الدومين بس (مش المسار الكامل) لو البروتوكول هو HTTPS.|
|`strict-origin-when-cross-origin`|يبعّت الدومين الكامل بس في نفس الأصل، ولو كان مختلف يبعّت بس الدومين.|

🔐 مفيدة لحماية خصوصية المستخدم ومنع تسريب معلومات عن الروابط.


### 🔍 أدوات تساعدك

- جرب موقع [https://securityheaders.io](https://securityheaders.io) 🔎  
    تقدر تحط فيه أي موقع، وهو هيحلل لك الهيدرز الأمنية ويقولك إيه اللي ناقص.
    

---

