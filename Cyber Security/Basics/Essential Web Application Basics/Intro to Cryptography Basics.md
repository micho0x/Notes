
---

# 🔐 Data Encoding, Hashing & Encryption

## ✅ What is Encoding?

**Encoding** means converting data from one format to another.  
🔄 الهدف مش الحماية، الهدف إننا نقدر **نرسل أو نخزن** البيانات من غير مشاكل.

### ✨ When do we use encoding?

- لما البروتوكول (زي HTTP أو URL) ميقدرش يفهم كل الرموز.
    
- لما نحتاج نبعت داتا زي الصور، الرموز، الحروف الغريبة.
    

---

## 🔠 URL Encoding

في URLs، في رموز لازم نبدلها.

مثال:

```url
https://example.com/search?name=ahmed&sons&id=1
```

❌ هنا `&sons` بيتفهم غلط كأنه parameter جديد.

✅ الحل:

```url
https://example.com/search?name=ahmed%26sons&id=1
```

🧠 Common Encodings:

|Character|Encoded|
|---|---|
|space|`%20`|
|`&`|`%26`|
|`+`|`%2B`|

---

## 📝 Form Encoding (Content-Type)

لما تبعت فورم عادي، النوع المشهور:

```http
Content-Type: application/x-www-form-urlencoded
```

البيانات بتتبعت كده:

```
message=hello+world
```

➡️ السيرفر بيقرأها كـ:

```
message = hello world
```

لو عاوز تبعت `+` كرمز، لازم تعمل له encode:

```
%2B
```

---

## 📦 Base64 Encoding

يُستخدم لما نحتاج نبعت بيانات غير نصية (زي الصور أو ملفات).

Base64 يتكون من:

- الحروف: `A-Z`, `a-z`, `0-9`
    
- الرموز: `+` و `/`
    
- `=` في النهاية (padding)
    

🔁 هو **قابل للفك** (decoding) مش تشفير حقيقي.

مثال:

```
hello => aGVsbG8=
```

---

## ⚠️ HTML Encoding

بنستخدمه عشان نحمي مواقعنا من XSS.

مثال:

```html
<img src="x" onerror="alert('xss')">
```

لو عملنا encode:

```html
&lt;img src=x&gt;
```

---

## 🧱 Hashing

الـ **Hashing** مش زي التشفير.  
هو **one-way function**: يعني _مفيش رجوع!_

🔐 الهدف: تخزين البيانات الحساسة (زي الباسوردات) بطريقة مفيش حد يقدر يرجعها تاني.

### 🔐 Example:

كلمة السر:

```
admin123
```

لو استخدمنا `MD5`:

```
0192923a7bbd73250516f069df18b500
```

### 🧂 Salting

عشان منبقاش ضحية لقاموس الـ hash الجاهز (rainbow tables)، بنضيف **salt**:

```plaintext
password + salt => hash
```

مثال:

```
admin123 + !@#salt => 18c1a8bd32...
```

💥 كل يوزر يكون ليه salt مختلف.

---

## 🔐 Encryption (تشفير)

هنا بنتكلم على حماية حقيقية، لأنك ممكن **تفك التشفير** لو معاك المفتاح.

الهدف: حماية البيانات وقت التخزين أو الإرسال.

### ✨ الفرق الأساسي بين التشفير والهاش:

||Hashing|Encryption|
|---|---|---|
|رجوع؟|❌ لا يمكن|✅ يمكن|
|حماية؟|✅ نسبيًا|✅✅✅ قوي جدًا|
|الاستخدام|كلمات سر|ملفات، داتا، رسائل|

---

## 🔁 Symmetric Encryption

🔐 **مفتاح واحد** يستخدم للتشفير وفك التشفير.

يعني:

- المفتاح اللي قفلت بيه هو اللي هتفتح بيه.
    

🧠 مثال:

```
Key: secret123
Message: hello
Encrypted: j32dS2u8==
Decrypted: hello
```

📦 أشهر الخوارزميات:

- AES (Advanced Encryption Standard)
    
- DES (قديم)
    

⚠️ المشكلة: لازم تحافظ على المفتاح ده بسرية تامة.

---

## 🔑 Asymmetric Encryption

ده أقوى وأذكى نوع.

🔐 فيه **مفتاحين**:

|المفتاح|الاستخدام|
|---|---|
|Public Key|أي حد يستخدمه للتشفير|
|Private Key|بس إنت تقدر تفك بيه الرسالة|

🧠 مثال واقعي:

- أنت معاك **Private Key**
    
- واحد عاوز يبعتلك رسالة سرية؟ يستخدم **Public Key**
    
- إنت بس تقدر تفك الرسالة بالـ **Private Key**
    

🎯 أشهر استخدام:  
HTTPS / SSL / Certificates / SSH

📦 أشهر الخوارزميات:

- RSA
    
- ECC
    

---

## 📌 Final Summary

|النوع|الهدف|قابل للفك؟|حماية؟|مثال|
|---|---|---|---|---|
|Encoding|تخزين/نقل|✅|❌|URL، Base64|
|Hashing|التحقق/تخزين|❌|✅ جزئي|MD5، SHA-256|
|Encryption|حماية حقيقية|✅|✅✅✅|AES، RSA|

---
