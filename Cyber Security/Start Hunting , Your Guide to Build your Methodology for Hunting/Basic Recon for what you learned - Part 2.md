x
# 🕵️ Subfinder & Httpx & Cut Command

## 📌 Subfinder

**Command**:

```bash
subfinder -d test.com -o file.txt
```

**شرح**:

- `subfinder` 🔍: أداة بتجيب لك **subdomains** (النطاقات الفرعية) لموقع معين.
    
- `-d test.com` 🌐: تحدد الـ domain اللي عايز تبحث فيه عن subdomains (هنا `test.com`).
    
- `-o file.txt` 📄: يحفظ النتيجة في ملف اسمه `file.txt` بدل ما يطبعها في الشاشة.
    

**Example**:

```bash
subfinder -d example.com -o subs.txt
```

ده هيطلع قائمة بالـ subdomains زي:

```
shop.example.com
mail.example.com
api.example.com
```

ويتخزنوا في `subs.txt`.

---

## 📌 Httpx with multiple ports

**Command**:

```bash
cat sub.txt | httpx -sc -title -ports 8080,443,80,8443 -o name.txt
```

**شرح**:

- `cat sub.txt` 📄: يقرأ كل سطر من ملف `sub.txt` (كل سطر فيه subdomain).
    
- `|` ➡️: يرسل النتائج إلى الأمر اللي بعده.
    
- `httpx` 🌍: أداة بتعمل check على hosts وتشوف الـ HTTP response.
    
- `-sc` 🆗: يطبع **Status Code** (زي 200, 301, 404).
    
- `-title` 📝: يطبع عنوان الصفحة (HTML Title).
    
- `-ports 8080,443,80,8443` 🔢: يجرب الاتصال على البورتات دي.
    
- `-o name.txt` 📄: يحفظ النتيجة في ملف `name.txt`.
    

**Example Output**:

```
https://shop.example.com:443 200 "Shop Online"
http://dev.example.com:8080 302 "Login Page"
```

💡 فائدة: تعرف أي subdomain شغال وأي بورت مفتوح، وكمان عنوان الصفحة — ده مفيد جدًا في جمع المعلومات قبل الاختبار.

---

## 📌 Cut Command

**Command**:

```bash
cat file.txt | cut -f -d " "
```

**شرح**:

- `cat file.txt` 📄: يقرأ محتوى `file.txt`.
    
- `|` ➡️: يرسل البيانات للأمر اللي بعده.
    
- `cut` ✂️: أداة بتقطع البيانات لاستخراج أجزاء معينة من كل سطر.
    
- `-d " "` 🔠: تحدد **الفاصل** (delimiter) — هنا هو الـ space `" "`.
    
- `-f` ️⃣: تحدد أي عمود (field) عايز تاخده.
    

**Example**:  
لو عندك ملف:

```
https://example.com 200 "Home Page"
https://test.com 404 "Not Found"
```

وأنت عايز العمود الأول بس:

```bash
cat file.txt | cut -d " " -f 1
```

النتيجة:

```
https://example.com
https://test.com
```

---

## 🔗 Workflow Example (سلسلة الأوامر مع بعض)

1. تجيب الـ subdomains:
    

```bash
subfinder -d example.com -o subs.txt
```

2. تفحص أي واحد شغال وعلى أي بورت:
    

```bash
cat subs.txt | httpx -sc -title -ports 80,443,8080,8443 -o alive.txt
```

3. تطلع روابط الـ alive sites فقط:
    

```bash
cat alive.txt | cut -d " " -f 1 > urls.txt
```

---

## katana

```Shell
katana -u https://target.com -ps -f qurl -o output.txt
```
