
# 🛠 IDOR / Access Control Testing — Full Checklist

## 📌 قبل ما تبدأ

- اعمل **Account** على التارجت (ولو أمكن اعمل 2 Accounts).
    
- خزن **Notes** عن التارجت (Endpoints، Parameters، IDs...).
    
- جرّب إضافة **Parameters** حسب الـ Response.
    
- لو مفيش نتيجة → جرّب تبعت **Content-Type** مختلف زي:
    

```http
Content-Type: application/json
```

علشان السيرفر يقبل الداتا.

---

## 🔄 Base Steps

```bash
1. Create two accounts if possible (A & B), else enumerate users.
2. Check if endpoint is private or public + هل فيه id param.
3. Change param value ليوزر تاني وشوف النتيجة.
4. سجل الملاحظات.
```

---

## ✅ Checklist موسع

### 🖼 Account Functions

-  **Image Profile** → جرّب تغيّر صورة يوزر تاني.
    
-  **Delete Account** → حاول تحذف أكونت تاني.
    
-  **Account Information** → شوف لو تقدر تعرض أو تعدل بياناتهم.
    
-  **View / Delete / Create API Key** ليوزر تاني.
    
-  **Read Any Comment** حتى لو خاص.
    
-  **Change Price** لمنتج.
    
-  **Change Currency** من Dollar لـ Euro.
    

---

### 🔍 ID & Parameter Manipulation

-  جرّب **Decoding IDs** (Base64, MD5, Hex, JWT…):
    

```http
GET /GetUser/dmljdGltQG1haWwuY29t
```

-  **Change HTTP Method**:
    

```http
GET  /users/delete/victim_id  -> 403 Forbidden
POST /users/delete/victim_id  -> 200 OK
```

-  **Replace Parameter Names**:
    

```http
GET /api/albums?album_id=<id>
→ Try: /api/albums?account_id=<id>
```

💡 _Use Burp "Paramalyzer" to track parameters tested._

-  **Path Traversal in Parameters**:
    

```http
POST /users/delete/victim_id          -> 403
POST /users/delete/my_id/..victim_id  -> 200
```

-  **Change Content-Type**:
    

```http
Content-Type: application/xml
→ Content-Type: application/json
```

-  **Swap Non-Numeric ID with Numeric**:
    

```http
GET /file?id=90djbkdbkdbd29dd
GET /file?id=302
```

---

### 🔑 Missing Function Level Access Control (MFLAC)

-  جرّب Case Variations:
    

```http
GET /admin/profile -> 401
GET /Admin/profile -> 200
GET /ADMIN/profile -> 200
GET /aDmin/profile -> 200
GET /adMin/profile -> 200
GET /admIn/profile -> 200
GET /admiN/profile -> 200
```

---

### 🃏 Wildcard / Special Input

-  Send **Wildcard** بدل ID:
    

```http
GET /api/users/*
```

-  جرّب Null أو Empty Value:
    

```http
GET /api/users?id=
GET /api/users?id=null
```

-  استخدم **Negative IDs**:
    

```http
GET /api/users?id=-1
```

-  جرّب **Large Numbers**:
    

```http
GET /api/users?id=999999999
```

---

## 📓 ملاحظات تنفيذية

- دايمًا راقب **HTTP Status Code** (200, 403, 401, 404).
    
- بص على **Response Body** حتى لو الكود رفض (ممكن يظهر تسريب بيانات).
    
- جرّب على كل الـ Endpoints، مش بس واحد.
    
- احفظ كل الـ Requests الناجحة عشان التقرير.
    

---
