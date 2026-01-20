
---

# 🌐 What is DNS?

**DNS = Domain Name System**  
هو نظام بيسهّل علينا التواصل مع المواقع على الإنترنت.  
بدل ما تكتب IP طويل زي `142.250.185.206`، تكتب ببساطة:

```
google.com
```

يعني هو زي **دليل تليفونات الإنترنت** 📖 بيحوّل **الاسم** إلى **رقم IP** علشان الجهاز يقدر يفهمه ويوصل للموقع.

---

# 🛠️ How DNS Works (إزاي بيشتغل؟)

مثال:

1. بتفتح المتصفح وتكتب:
    
    ```
    google.com
    ```
    
2. الجهاز بيقول: "أنا محتاج أعرف الـ IP بتاع google.com"  
    فبيروح يسأل الـ **DNS Server**:
    
    ```
    What's the public IP of google.com?
    ```
    
3. الـ DNS Server بيرجع بـ IP الحقيقي للموقع، والجهاز يستخدمه علشان يوصل للموقع.
    

---

# 🏷️ Domain Structure

## 📌 أنواع الـ Domain

|1️⃣ Root Domain|2️⃣ Top-Level Domain (TLD)|3️⃣ Second-Level Domain|
|---|---|---|
|كل دومين بيبدأ بـ **Root** وده دايمًا بيكون: `.` (بس مش بنشوفه في العادي)|أمثلة: `.com` (تجاري)`.org` (مؤسسات)`.edu` (تعليمي)`.uk` (دولة)|ده الاسم اللي بيكون قبل الـ TLD مثلاً في `facebook.com` كلمة `facebook` هي الـ Second-Level Domain|

---

## 🧱 Subdomain

الـ **Subdomain** هو جزء قبل الـ domain الأساسي، وبيستخدم لتنظيم أجزاء من الموقع.

مثال:

|عنوان|الشرح|
|---|---|
|`www.google.com`|هنا `www` هو Subdomain|
|`mail.google.com`|هنا `mail` هو Subdomain للبريد|
|`shop.example.com`|هنا `shop` هو Subdomain للمتجر|

---

# 📂 DNS Record Types (أنواع سجلات الـ DNS)

كل دومين ليه بيانات متخزنة على DNS Server، والبيانات دي اسمها **DNS Records**  
ودي أشهر الأنواع:

| Type  | الاسم              | وظيفته                                                                    |
| ----- | ------------------ | ------------------------------------------------------------------------- |
| A     | Address            | بيربط اسم الدومين بـ **IPv4 address**                                     |
| AAAA  | IPv6 Address       | بيربط الدومين بـ **IPv6 address**                                         |
| CNAME | Canonical Name     | بيحوّل اسم دومين لاسم تاني مثال: `www.example.com` يوجّه لـ `example.com` |
| MX    | Mail Exchange      | بيحدّد سيرفرات الإيميلات                                                  |
| TXT   | Text Record        | بيخزن بيانات نصية (زي تأكيد الملكية – verification)                       |

---

## 🔁 PTR Record (Pointer Record)

الـ **PTR record** بيستخدم في DNS لما تحب تعرف **اسم الدومين من الـ IP address**  
يعني عكس الـ A record.

> ✅ PTR = Reverse DNS Lookup  
> ❌ مش من الدومين للـ IP  
> 🔄 من الـ IP للدومين

---

# 📡 DNS Request Journey (الرحلة الكاملة للطلب)

1. تكتب في المتصفح:
    
    ```
    fascbook.com
    ```
    
2. الجهاز يشوف هل الـ IP ده متخزن عنده في الكاش؟
    
    ✅ لو موجود 👉 يروح للموقع  
    ❌ لو مش موجود 👉 يبدأ رحلة السؤال الطويلة:
    
---

## 👣 خطوات الـ DNS Lookup:

### 🧠 1. Local Cache

الجهاز يدور في الكاش بتاعه (لو فتحته قبل كده).

### 📶 2. Router Cache

الراوتر ممكن يكون حافظ الـ IP قبل كده.

### 🧭 3. ISP DNS Server

لو مفيش كاش، الجهاز يسأل الـ **DNS Server بتاع شركة الإنترنت**.

### 🌍 4. Root DNS Server

لو ISP مش عنده، يبعته لـ **Root DNS Server** (اللي هو أول وأعلى مستوى).  
الـ Root يقول:

> "أنا مش عندي الـ IP، بس الدومين ده تبع .com، روح اسأل TLD Server بتاع .com"
> 
### 🗂️ 5. TLD Server (Top-Level Domain)

مثلاً `google.com` ⇒ TLD هو `.com`  
الـ TLD Server يقول:

> "أنا مش عندي الـ IP، بس أنا أعرف السيرفر المسؤول عنه"

ويديه اسم الـ **Authoritative Name Server**.

---

### 🏁 6. Authoritative DNS Server

ده السيرفر المسؤول عن اسم الدومين الأصلي، هو اللي معاه المعلومة الحقيقية 💯

فيرد ويقول:

> `google.com = 142.250.185.206`

---

### 🎯 7. Response

الجهاز يستلم الـ IP ويستخدمه علشان يوصلك للموقع.  
وفي نفس الوقت بيخزن الـ IP ده في الكاش علشان يستخدمه بسرعة المرة الجاية ⚡

---

# 🧠 ملخص سريع:

|المرحلة|اللي بيحصل|
|---|---|
|تكتب `google.com`|المتصفح بيبدأ يسأل|
|Local cache|يدور في الجهاز|
|Router cache|يدور في الراوتر|
|ISP DNS|يسأل شركة الإنترنت|
|Root Server|يرشّح TLD server|
|TLD Server|يرشّح الـ Authoritative|
|Authoritative Server|يرد بالـ IP الحقيقي|
|المتصفح|يوصل للموقع 🎉|

---

