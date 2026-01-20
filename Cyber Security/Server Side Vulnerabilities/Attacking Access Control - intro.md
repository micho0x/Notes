
## 🥠 Session & Cookie

### مثال بسيط:

- الشخص: **محمد**
    
- السيرفر خزن عنده معلومة إن محمد مسجل دخول كـ **Guest** بـ **sessionid=abc12300**
    

📩 أول ما محمد يدخل الموقع كـ **Guest**، السيرفر بيرجع في الـ Response:

```HTTP
Set-Cookie: sessionid=abc12300
```

---

### لما المتصفح يطلب صفحة تانية (مثال `/profile`):

```HTTP
GET /profile HTTP/1.1
HOST: example.com
Cookie: sessionid=abc12300
User-Agent: Mozilla/5.0
```

💡 المتصفح هنا بيبعت الكوكي أوتوماتيك من غير ما انت تكتبها.

---

### ⏳ مدة الكوكي (Cookie Lifetime)

- **Session Cookie** → تتمسح لما تقفل المتصفح.
    
- **Persistent Cookie** → تفضل موجودة لحد وقت محدد.
    

📌 مثال لكوكي بمدة صلاحية:

```HTTP
Set-Cookie: sessionid=abc12300; Expires=Wed, 10 May 2025 12:00:00 GMT;
```

---

### 🛡 خصائص حماية الكوكي

- `HttpOnly` → تمنع الـ JavaScript من قراءتها (حماية ضد XSS).
    
- `Secure` → تتبعت بس في HTTPS.
    
- `SameSite` → تحدد هل تتبعت مع الريكوستات من مواقع تانية ولا لأ (حماية ضد CSRF).
    

---

## 🔑 JWT Token

📌 مثال:

```HTTP
Authorization: Bearer eyJhbGci-iJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

💡 الـ **client** بعد ما يستلم التوكين بيخزنه في واحد من مكانين:

1. **localStorage**
    
    - بيبقى موجود حتى لو قفلت الصفحة أو المتصفح.
        
    - مناسب لو التوكين طويل الأمد (long-lived token).
        
    - خطر أكتر من ناحية XSS.
        
2. **sessionStorage**
    
    - بيتخزن لحد ما تقفل التبويب أو المتصفح.
        
    - آمن أكتر من ناحية التخزين المؤقت.
        

📌 في الحالتين، التوكين مش بيتبعت أوتوماتيك، إنت اللي بتحطه في الهيدر في كل ريكوست.

---

## ⚖ الفرق بين Cookie و Authorization Header

|المقارنة|Cookie|Authorization Header|
|---|---|---|
|**التخزين**|المتصفح بيخزنها أوتوماتيك|إنت بتقرر تخزنها فين (localStorage / sessionStorage)|
|**الإرسال**|بيتبعت أوتوماتيك مع كل ريكوست لنفس الدومين|لازم تضيفه في الهيدر يدويًا|
|**المدة**|حسب `Expires` أو `Max-Age`|حسب صلاحية التوكين نفسه|
|**الأمان**|عرضة لـ XSS و CSRF|عرضة لـ XSS لكن أقل عرضة لـ CSRF|
|**الاستخدام**|إدارة الـ Sessions|API Authentication / Bearer Token|
|**مثال**|`Cookie: sessionid=abc12300`|`Authorization: Bearer <token>`|

---

## 📌 ملاحظات مهمة للأمان

- الكوكي لو مش محمية بـ `HttpOnly` → JavaScript ممكن تقراها (خطر XSS).
    
- JWT لو متخزن في localStorage → ممكن يتسرق بـ XSS.
    
- الكوكي ممكن تكون `Secure + SameSite` لتقليل خطر CSRF.
    
- JWT مش بيتبعت أوتوماتيك → يقلل خطر CSRF لكن ما يمنعش XSS.
    

---

## 🎯 Access Control & Privilege Escalation

### 🔼 Vertical Access Control

- أدوار مختلفة:
    
    - **OWNER** → كل الصلاحيات
        
    - **ADMIN** → إدارة النظام
        
    - **EDITOR** → تعديل المحتوى
        
    - **VIEWER** → عرض فقط
        

📌 **مثال للهجوم:**  
لو **Viewer** قدر يعمل حاجة من صلاحيات **Editor** (زي النشر) أو واحد كان **Editor** ونزل رتبته لـ **Viewer** لكنه لسه يقدر يستخدم Requests قديمة للنشر → ده اسمه:  
**Vertical Privilege Escalation** (كسر التحكم الرأسي في الصلاحيات).

---

### ↔ Horizontal Access Control

- نفس نوع الصلاحيات لكن على بيانات مختلفة:
    
    - Project(Mohamed) → محمد يقدر يتحكم في مشروعه.
        
    - Project(Ahmed) → أحمد يقدر يتحكم في مشروعه.
        

📌 **مثال للهجوم:**  
لو محمد قدر يدخل على مشروع أحمد أو يعدل بياناته → ده اسمه:  
**Horizontal Privilege Escalation** (كسر التحكم الأفقي في الصلاحيات).

---

## ⚔ Privilege Escalation

📌 **مهم:** ده **Attack Vector** مش Vulnerability.

### 🛠 مثال شائع – IDOR (Insecure Direct Object Reference)

- التلاعب بالـ IDs في الريكوست (Replacing IDs) للوصول لبيانات أو صلاحيات مش من حقك.
    
![[Pasted image 20250809071250.png]]

---

 