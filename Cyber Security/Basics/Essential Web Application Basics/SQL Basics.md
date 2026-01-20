

## 🗃️ Introduction to Databases

### ✅ What is a Database?

A **database** is an organized collection of data.

🔹 Examples:

- تخزين معلومات تسجيل الدخول (usernames & passwords)
    
- تتبع عدد مرات مشاهدة مسلسل معين (زي The Office 😄)
    
- حفظ تعليقاتك على فيديوهات اليوتيوب 🐱
    

📌 Databases موجودة في كل التطبيقات تقريبًا: مواقع، تطبيقات موبايل، أنظمة شركات… إلخ.

---

## ⚔️ Relational vs. Non-Relational Databases

![image](https://miro.medium.com/v2/resize:fit:720/format:webp/0*DoDGrALxet1yQL6X.png)

### 📊 Relational Databases (SQL)

- البيانات بتكون في شكل **جداول (Tables)**.
    
- كل جدول فيه **صفوف (Rows)** و **أعمدة (Columns)**.
    
- لازم البيانات تكون **Structured** (منظمة وثابتة الشكل).
    
- بنستخدمها في حاجات زي: **المتاجر الإلكترونية، البنوك، إدارة الموظفين… إلخ**.
    

🧠 Example:

- Table: `Users`
    
- Columns: `id`, `name`, `email`
    
- كل صف = مستخدم جديد.
    



### 🌐 Non-Relational Databases (NoSQL)

- البيانات بتكون في شكل **مرن وغير منظم** (زي JSON).
    
- تنفع لما البيانات مش ثابتة في الشكل أو النوع.
    
- بنستخدمها في حاجات زي: **وسائل التواصل، المحتوى اللي بيضيفه المستخدمين… إلخ**.
    

🧠 Example:

- بوست فيه صورة + كابتشن + لايكات = NoSQL مناسب ليه.
    



## 🧱 Tables, Rows, and Columns

### 📑 Table

- زي جدول Excel.
    
- بيحتوي على **Rows** و **Columns**.
    

### 🧍 Row = Record

- كل صف بيمثل **معلومة واحدة كاملة**.
    
- مثال: في جدول `Books`, كل صف = كتاب.
    

### 📌 Column = Field

- كل عمود بيمثل نوع بيانات.
    
- مثال:
    
    - `Title` → اسم الكتاب (نص)
        
    - `Price` → السعر (رقم)
        
    - `Published Date` → التاريخ (تاريخ)
        



## 🔑 Primary Key & Foreign Key

![image2](https://miro.medium.com/v2/resize:fit:720/format:webp/0*64EBtbzyAOFnQPep.png)

### 🆔 Primary Key

- بيكون **Unique** لكل صف.
    
- زي رقم الطالب في الجامعة أو رقم الطلب في الموقع.
    

💡 وظيفة: يميز كل صف عن الباقي.



### 🔗 Foreign Key

- بيعمل **رابط بين جدولين**.
    
- مثال: جدول `Books` فيه عمود اسمه `Author_ID` ← ده بيشير لصف في جدول `Authors`.
    

💡 وظيفة: يربط البيانات ببعض.



## 📚 Quick Recap Questions

> ❓ What type of database should you consider using if the data you’re going to be storing will **vary greatly** in its format?  
> ✅ **Answer:** Non-relational database

> ❓ What type of database should you consider using if the data will **reliably be in the same structured format**?  
> ✅ **Answer:** Relational database

> ❓ In our example, once a record of a book is inserted into our “Books” table, it would be represented as a ___ in that table?  
> ✅ **Answer:** Row

> ❓ Which type of key provides a link from one table to another?  
> ✅ **Answer:** Foreign key

> ❓ Which type of key ensures a record is unique within a table?  
> ✅ **Answer:** Primary key

---

## ✅ What is SQL?

> **SQL** = Structured Query Language  
> لغة بنستخدمها عشان نكلم قاعدة البيانات.

📌 SQL بتخلينا:

- نعمل **جداول** (Create tables)
    
- نضيف بيانات (Insert)
    
- نعدل بيانات (Update)
    
- نسحب بيانات (Select)
    
- نحذف بيانات (Delete)
    

🧠 تقدر تعتبرها "تعويذات سحرية" بتخلي قاعدة البيانات تشتغل لحسابك ⚡



## 🖥️ What is a DBMS?

> **DBMS = Database Management System**  
> هو البرنامج اللي بيكون **وسيط** بينك وبين قاعدة البيانات.

🎯 من غير DBMS، مش هتعرف تكلم قاعدة البيانات.

📌 أمثلة على DBMS:

- MySQL (SQL)
    
- PostgreSQL (SQL)
    
- Oracle Database (SQL)
    
- **MongoDB** (ده NoSQL)
    



## 🔥 Why SQL is Awesome?

1. ⚡ **Speedy**  
    SQL بيقدر يسحب بيانات ضخمة بسرعة جداً.
    
2. 🧠 **Simple**  
    شكله قريب من اللغة الإنجليزية. سهل تتعلمه حتى وانت مبتدئ.
    
3. 🎯 **Accurate**  
    بيشتغل مع قواعد بيانات منظمة، فبيحافظ على الدقة.
    
4. 🔧 **Flexible**  
    تقدر تعمل منه queries بسيطة أو معقدة، تحليل بيانات، إلخ.
    



## 🧪 تجربة SQL عمليًا

علشان تبدأ تشتغل على قاعدة البيانات:

```bash
mysql -u root -p
```

🔐 لما يطلب الباسورد، اكتب:

```bash
tryhackme
```

✨ كده فتحت MySQL monitor، تقدر بقى تستخدم أوامر SQL.



## 🧠 أسئلة مهمة:

> ❓ What serves as an interface between a database and the user?  
> ✅ **DBMS**

> ❓ What language is used to interact with a relational database?  
> ✅ **SQL**

---


# 🧱 SQL – Database & Table Statements 

## 🧠 أول حاجة: DBMS

ده اختصار لـ **Database Management System**.  
هو الوسيط ما بيننا وبين قاعدة البيانات.  
🧩 أمثلة مشهورة: MySQL – Oracle – MongoDB



## 📦 Database Statements

### 🔨 CREATE DATABASE

ينشئ قاعدة بيانات جديدة.

```sql
CREATE DATABASE thm_bookmarket_db;
```



### 👁️ SHOW DATABASES

يعرض كل قواعد البيانات الموجودة حاليًا.

```sql
SHOW DATABASES;
```

هتشوف قواعد زي:

- `mysql`
    
- `information_schema`
    
- `sys`
    
- ✅ وممكن تلاقي قاعدة فيها فلاچ في اسمها!
    



### 🎯 USE DATABASE

عشان تشتغل على قاعدة معينة:

```sql
USE database_name;
```

مثال:

```sql
USE task_4_db;
```



### ❌ DROP DATABASE

يمسح قاعدة بيانات بالكامل ⚠️ استخدمها بحذر:

```sql
DROP DATABASE database_name;
```



## 📁 Table Statements

### 🏗️ CREATE TABLE

ينشئ جدول داخل قاعدة البيانات.

```sql
CREATE TABLE book_inventory (
  book_id INT AUTO_INCREMENT PRIMARY KEY,
  book_name VARCHAR(255) NOT NULL,
  publication_date DATE
);
```

📌 شرح الأعمدة:

- `book_id`: رقم مميز لكل كتاب – يزيد تلقائيًا
    
- `book_name`: اسم الكتاب – نص بطول 255 حرف
    
- `publication_date`: تاريخ النشر
    



### 📋 SHOW TABLES

يعرض كل الجداول داخل قاعدة البيانات الحالية.

```sql
SHOW TABLES;
```



### 🔍 DESCRIBE table_name

يعرض هيكل الجدول (أسماء الأعمدة وأنواع البيانات):

```sql
DESCRIBE book_inventory;
```



## 🔧 Modifying Tables

### ➕ ADD Column

تضيف عمود جديد لجدول موجود:

```sql
ALTER TABLE book_inventory ADD page_count INT;
```



### ❌ DROP TABLE

تمسح جدول بالكامل:

```sql
DROP TABLE table_name;
```



---


في عالم قواعد البيانات، اختصار **CRUD** هو الملك 👑  
وهو بيعبّر عن 4 عمليات أساسية لإدارة البيانات:

- **Create** ➜ إنشاء بيانات
    
- **Read** ➜ قراءة بيانات
    
- **Update** ➜ تحديث بيانات
    
- **Delete** ➜ حذف بيانات
    



### 🟢 Create (INSERT)

إضافة صف جديد في الجدول باستخدام الأمر `INSERT INTO`.

```sql
INSERT INTO books (id, name, published_date, description)
VALUES (1, "Android Security Internals", "2014-10-14", "An In-Depth Guide to Android's Security Architecture");
```

💡 ده معناه إننا أضفنا كتاب جديد اسمه **Android Security Internals** في جدول `books`.



### 🔵 Read (SELECT)

عرض البيانات الموجودة في الجدول باستخدام الأمر `SELECT`.

📌 لعرض كل الأعمدة:

```sql
SELECT * FROM books;
```

📌 لعرض أعمدة معينة فقط:

```sql
SELECT name, description FROM books;
```

🕵️‍♂️ ده بيخلينا نعرض البيانات بطريقة منظمة ونركز على اللي محتاجينه بس.



### 🟠 Update (UPDATE)

تعديل البيانات الموجودة باستخدام الأمر `UPDATE`.

```sql
UPDATE books
SET description = "An In-Depth Guide to Android's Security Architecture."
WHERE id = 1;
```

⚠️ مهم جدًا: لازم تستخدم `WHERE` علشان ما يتمش تعديل كل الصفوف بالغلط!



### 🔴 Delete (DELETE)

حذف البيانات من الجدول باستخدام الأمر `DELETE`.

```sql
DELETE FROM books WHERE id = 1;
```

🧹 ده بيشيل الصف اللي رقم الـ ID بتاعه = 1.

⚠️ لو نسيت تكتب `WHERE`، ممكن تمسح كل الجدول بالغلط! 🧨



## 🧾 Quick Summary

|العملية|SQL|المعنى|
|---|---|---|
|Create|`INSERT`|أضف بيانات جديدة|
|Read|`SELECT`|اعرض البيانات|
|Update|`UPDATE`|حدّث بيانات موجودة|
|Delete|`DELETE`|امسح بيانات|



## 🧠 أسئلة تدريبية من TryHackMe:

### ❓ Question 1:

> **Using the tools_db database, what is the name of the tool in the hacking_tools table that can be used to perform man-in-the-middle attacks on wireless networks?**

✅ **Answer: Wi-Fi Pineapple**



### ❓ Question 2:

> **Using the tools_db database, what is the shared category for both USB Rubber Ducky and Bash Bunny?**

✅ **Answer: USB attacks**

---

