
# 📡 Network Basics (أساسيات الشبكات)

---

## 🤔 What is a Network?

A **network** is when **two or more devices** are connected together **to share something** like:

- 📁 Data (files, images…)
    
- 💬 Communication (chat, calls…)
    
- 🖨️ Resources (printers, internet…)
    

---

## 🧠 Real Life Examples:

|Example|نوع الشبكة|
|---|---|
|WhatsApp group|شبكة عبر الإنترنت|
|Wi-Fi at home|شبكة محلية (LAN)|
|Bluetooth headset|شبكة لاسلكية|
|Printer + Computer|شبكة داخلية|

---

## 🧩 Basic Components of Any Network

### 1. **Node** 🖥️

Any device inside the network:

- PC
    
- Laptop
    
- Router
    
- Mobile
    
- Printer
    
- Server
    

### 2. **Connection** 🔗

How the devices connect:

- **Wired** (باستخدام كابل Ethernet)
    
- **Wireless** (واي فاي أو بلوتوث)
    

---

## 🧭 Why Networks Are Important?

1. Easy communication ✅
    
2. File/resource sharing 📂
    
3. Internet access 🌍
    

---

## 🏗️ Types of Networks (حسب الحجم)

|Type|Example|
|---|---|
|🏠 **Small Network**|البيت - راوتر + موبايلات + كمبيوتر|
|🏢 **Medium Network**|مدرسة أو شركة|
|🌐 **Large Network**|الإنترنت|

---

## 🌐 What is the Internet?

The **Internet** = Very big network 🔥  
It connects **millions of small networks** around the world.

> مثال: تتكلم من مصر مع حد في أمريكا في نفس اللحظة.

---

## 🕸️ What is the Web?

The **Web (WWW)** = جزء من الإنترنت  
هو المواقع اللي بنفتحها من المتصفح:

- Facebook
    
- YouTube
    
- Google
    

لكن الإنترنت أكبر من كده!

|العنصر|المعنى|
|---|---|
|🌐 **Internet**|البنية التحتية اللي بتوصل كل الشبكات ببعض|
|🌍 **Web (WWW)**|الصفحات والمواقع اللي بنفتحها من المتصفح|

---

## 🕰️ Quick History

- 1960s: أمريكا عملت أول شبكة اسمها **ARPANET** 🔒
    
- 1990s: Tim Berners-Lee اخترع **World Wide Web** في مركز CERN 🧠
    

---

## 🧭 What is IP Address?

📦 **IP Address** = رقم تعريفي لكل جهاز عالشبكة  
مثال: `192.168.1.1`

### 👇 Structure:

- 4 parts = called **Octets**
    
- كل Octet = من 0 إلى 255
    

> `192.168.1.1` = 4 Octets = 32 bits

---

## 📥 Who gives the IP?

👨‍🔧 **DHCP** = بروتوكول بيدي IP أوتوماتيك من الراوتر  
(مفيش داعي تكتب IP يدوي)

---

## 🌍 Types of IP

|نوع IP|المعنى|مثال|
|---|---|---|
|🏠 **Private IP**|داخل الشبكة فقط|`192.168.1.5`|
|🌐 **Public IP**|الإنترنت كله يشوفه|بيجي من مزود الخدمة ISP|

---

## 🧷 Dynamic vs Static IP

|النوع|المعنى|مثال|
|---|---|---|
|🔁 **Dynamic IP**|بيتغير كل مرة|IP موبايلك|
|📌 **Static IP**|ثابت ومحدد|سيرفر – كاميرا مراقبة|

---

## 🧾 MAC Address

📍 **MAC** = رقم خاص بالجهاز (زي بطاقة الرقم القومي)  
مثال: `00:1A:2B:3C:4D:5E`

- بيتكوّن من 6 مجموعات
    
- ثابت من وقت التصنيع
    

### استخدامه:

- تمييز كل جهاز عن التاني
    
- بعض الشبكات بتسمح لأجهزة معينة بس تدخل (بناءً على MAC)
    

---

## 🎭 MAC Spoofing

تغيير MAC Address بتاعك وتخليه شبه جهاز تاني.

> ممكن يستخدم في بعض الهجمات أو التحايل على الشبكة 🔓

---

## 🌐 IP Versions

|النوع|الشكل|عدد العناوين|
|---|---|---|
|IPv4|`192.168.1.1`|حوالي 4.3 مليار|
|IPv6|`2001:0db8:85a3::8a2e:0370:7334`|فوق 340 تريليون تريليون تريليون|

---

## ❓ How to know your IP?

### 🔍 From Browser:

ادخل على:  
[https://whatismyipaddress.com](https://whatismyipaddress.com)

### 💻 From Settings:

- Open Wi-Fi settings
    
- هتلاقي Private IP + باقي بيانات الشبكة
    

---

## 🔁 NAT – Network Address Translation

📌 لما الراوتر يستخدم Public IP واحد علشان يخرج كل الأجهزة الداخلية على الإنترنت.

### الفايدة:

1. نوفر Public IPs
    
2. نخلي الأجهزة الداخلية **مش باينة** مباشرة عالنت → أمان
    

---

## 🧪 ping – اختبار الاتصال

### أمر ping بيعمل إيه؟

- بيبعت **Echo Request**
    
- الجهاز التاني يرد بـ **Echo Reply**
    

### الأداة بتساعدك تعرف:

- هل فيه اتصال؟ ✅
    
- الوقت اللي استغرقه الباكت (Latency)
    
- هل فيه فقد في البيانات (Packet loss)
    

---

### 🔍 Example 1: باستخدام موقع

```bash
ping google.com
```

### 🔍 Example 2: باستخدام IP

```bash
ping 192.168.1.1
```

---

## 🎯 Wrap-up Table

|المصطلح|المعنى|
|---|---|
|Network|اتصال بين أجهزة|
|Node|أي جهاز في الشبكة|
|IP Address|العنوان الرقمي للجهاز|
|DHCP|بروتوكول بيدي IP تلقائي|
|NAT|الراوتر يترجم بين Private و Public IP|
|MAC Address|رقم خاص بكل جهاز|
|ping|اختبار اتصال بين جهازين|
|Internet|شبكة ضخمة بتربط ملايين الشبكات|
|Web|الصفحات والمواقع داخل الإنترنت|
|IPv4 / IPv6|نسخ من IP Address|

---

لو عايز أي جزء منهم يتشرح بتفصيل أكتر أو عملي، قوللي فورًا وهزبطه ليك 🔧  
تحب نبدأ بعد كده بـ إيه؟ هل نكمل في **DNS** ولا **HTTP**؟ 💡