## 1. Introduction to XSS 🤔

**Cross-Site Scripting (XSS)**

- هي ثغرة Web Security بتسمح للمهاجم إنه يشغل **JavaScript** أو كود ضار في متصفح المستخدم.
    
- السبب: الموقع بيرجع بيانات المستخدم من غير ما يعمل **Validation / Escaping** صح.
    
- النتيجة: المهاجم ممكن:
    
    - يسرق **Cookies** و **Session Tokens**.
        
    - يشغل أوامر بالنيابة عن الضحية.
        
    - يغير شكل الموقع أو يحط فيه أكواد خبيثة.
        

---

![[Pasted image 20250724014929.png]]

## 2. How XSS Works ⚙️

1. المهاجم يلاقي نقطة إدخال (Input) زي:
    
    - Search Box, Comment, Profile Name, URL Parameter
        
2. المهاجم يحط Payload (كود JavaScript).
    
3. السيرفر أو الكود (Client-Side) يرجع البيانات من غير فلترة.
    
4. المتصفح يشغل الكود على إنه جزء من الموقع.
    
5. النتيجة: المهاجم يتحكم في Session الضحية.
    

---

## 3. Types of XSS 🧩

في 3 أنواع رئيسية:

---

### 3.1 Reflected XSS (Non-Persistent)

- **Source**: البيانات بتيجي من **HTTP Request** وبتنعكس مباشرة في الـ Response.
    
- **Example**:
    
    ```url
    https://site.com/search?q=<script>alert('XSS')</script>
    ```
    
- **Execution**: لازم الضحية يضغط على لينك المهاجم.
    
- **Impact**: سريع، لكن لازم Social Engineering.
    

---

### 3.2 Stored XSS (Persistent)

- **Source**: البيانات بتتخزن في **Database** أو Files وبعدين بتتعرض تاني للمستخدمين.
    
- **Example** (زي Comments):
    
    ```html
    <p><script>alert('Hacked!')</script></p>
    ```
    
- **Execution**: أي شخص يزور الصفحة يتأثر، حتى بعد أيام.
    
- **Impact**: أخطر من Reflected لأنه Self-Contained.
    

---

### 3.3 DOM-Based XSS

- **Source**: المشكلة في **Client-Side JavaScript** نفسه.
    
- **Example**:
    
    ```javascript
    var input = location.hash;
    document.getElementById('result').innerHTML = input;
    ```
    
- **Execution**: بيتحكم في الـ DOM مباشرة.
    
- **Impact**: بيشتغل حتى لو السيرفر نفسه آمن.
    

---

## 4. Client-Side vs Server-Side Validation 🛡️ (من الصورة)

### Client-Side Validation

- Validation بيتم في المتصفح (JavaScript).
    
- سهل يتخطى: المهاجم ممكن يوقف JavaScript أو يعدل الـ Request.
    
- ممكن يؤدي إلى:
    
    - **DOM Based XSS**
        
    - **DOM Based HTML Injection**
        

### Server-Side Validation

- Validation بيتم على السيرفر.
    
- أقوى لأنه ما يقدرش المهاجم يتخطاه بسهولة.
    
- ممكن لو فشل يؤدي إلى:
    
    - **Reflected XSS**
        
    - **Stored XSS**
        

---

## 5. Real Examples 📝

### Example 1: Reflected XSS

Request:

```url
https://vulnerable.com/status?msg=<script>alert('XSS')</script>
```

Response:

```html
<p>Status: <script>alert('XSS')</script></p>
```

### Example 2: Stored XSS

User يكتب Comment:

```html
Nice post! <script>alert('Hacked')</script>
```

أي شخص يشوف التعليق → يتأثر.

### Example 3: DOM XSS

```javascript
var search = location.hash;
document.getElementById('result').innerHTML = search;
```

Payload:

```
#<img src=x onerror=alert(1)>
```

---

## 6. Impact of XSS 💥

- سرقة **Session Cookies** → الدخول كأنك الضحية.
    
- تنفيذ أفعال (Transfer Money, Change Password, Delete Data).
    
- تغيير محتوى الموقع (Defacement).
    
- نشر Malware (Keyloggers, Crypto-Miners).
    
- لو الضحية **Admin** → سيطرة كاملة على النظام.
    

---

## 7. How to Prevent XSS 🔒

1. **Validate Input** (خاصة على السيرفر).
    
2. **Escape Output** (HTML, JS, CSS, URL).
    
3. **Use Security Headers**:
    
    - **Content Security Policy (CSP)**
        
    - **HttpOnly + Secure Cookies**
        
4. **Use Safe Frameworks**:
    
    - React, Angular (بيعملوا Escape تلقائي).
        
5. **Regular Security Testing** (Burp Suite, OWASP ZAP).
    

---

## 8. Useful Terms 📚

- **Payload** → الكود الضار اللي المهاجم بيستخدمه.
    
- **Entry Point** → المكان اللي يدخل فيه البيانات.
    
- **Sink** → المكان اللي البيانات بتتعرض فيه في DOM أو HTML.
    
- **Sanitization** → عملية تنظيف البيانات من أي أكواد غير مرغوبة.
    

---

## 9. Tools for Testing 🛠️

- **Burp Suite** (لتحليل الـ Requests & Responses).
    
- **OWASP ZAP** (Automated Scanning).
    
- **Browser DevTools** (Inspect & Debug DOM).
    

---

## 10. Summary 📌

- XSS = Injection of malicious JavaScript.
    
- أنواع: **Reflected – Stored – DOM**.
    
- Validation مهم لكن لازم يكون **Server-Side**.
    
- التأثير يعتمد على البيانات وحساب الضحية.
    
- الحماية: Validation + Escaping + Security Headers.
    

---

