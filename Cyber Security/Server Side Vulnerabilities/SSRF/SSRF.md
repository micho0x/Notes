
# 🌐 SSRF (Server-Side Request Forgery)

## 📌 Definition (التعريف)

- ثغرة تسمح لك تخلي السيرفر يعمل **HTTP Request** لمكان إنت تحدده.
    
- بدل ما إنت تعمل الطلب، السيرفر هو اللي يطلب بالنيابة عنك.
    

---

## 💡 Concept (الفكرة)

- المهاجم يستغل إن السيرفر يثق في نفسه أو في شبكته الداخلية.
    
- الهدف: يوصل لحاجات المفروض تكون محمية أو مش متاحة للإنترنت.
    

---

## 🎯 Impact (التأثير)

- الوصول لمعلومات داخلية.
    
- استغلال خدمات داخلية (Databases, Cloud Metadata).
    
- ممكن يؤدي لـ RCE (Remote Code Execution).
    
- أحيانًا يكشف عن بنية الشبكة الداخلية.
    

---

## ⚔️ Attack Types (أنواع الهجمات)

### 1. Against the server (ضد السيرفر نفسه)

- استغلال ثقة السيرفر بنفسه.
    
- مثال: لو التطبيق يطلب URL، ممكن تخليه يطلب `http://localhost/admin`.
    

### 2. Against backend systems (ضد الأنظمة الداخلية)

- ممكن تهاجم أنظمة متصلة بالشبكة الداخلية (زي قاعدة بيانات أو internal API).
    
- مثال: توصل لخدمات داخلية على `http://192.168.0.1/`.
    

---

## 🤝 Why servers trust themselves? (ليه السيرفر يثق في نفسه؟)

1. **Convenience (سهولة)**
    
    - ممكن يبقى في **internal admin panel** شغال محليًا (localhost only).
        
    - المطورين عارفين إن مفيش حد خارجي هيشوفه.
        
2. **Performance (أداء)**
    
    - السيرفر بيقدر يتواصل مع نفسه أسرع من عميل خارجي.
        
    - بيستخدم localhost لتقليل الـ latency.
        
3. **Disaster Recovery (استرجاع الأعطال)**
    
    - في حالة مشكلة في الشبكة، السيرفر يقدر يوصل للـ services الداخلية على نفسه.
        
    - بيعتبر self-trust جزء من backup/recovery plan.
        
4. **Firewall rules (قوانين الجدار الناري)**
    
    - السيرفر ممكن يسمح لنفسه بالوصول لحاجات محجوبة عن باقي الشبكة.
        
    - يعني attacker يقدر يستغل الثقة دي.
        

---

## 🛡️ Bypasses (طرق التحايل)

- **Blacklist filters** (قائمة منع) → غير اسم الدومين أو استخدم IP encoding.
     https://www.smartconversion.com/ip-address-long-number-converter
     127.1
     ::1
     changing http to https
- **Whitelist filters** (قائمة سماح) → خدع بالـ DNS Rebinding أو open redirect.
     anything.lvh.me
- **Open Redirect** → استخدم موقع يسمح بتحويلك لرابط تاني.
    


---

## 👻 Blind SSRF

- مفيش response مباشر للمهاجم.
    
- الحل: استخدام **Out-of-band techniques** (DNS, Burp Collaborator).
    

---

## 🔎 Hidden Attack Surface (أماكن محتملة لـ SSRF)

1. **Partial URLs**
    
    - زي `stockApi=http://example.com/product?id=123` → ممكن تغيرها لـ سيرفر داخلي.
        
2. **XML / XXE**
    
    - لو التطبيق بيقبل XML، ممكن تدمج SSRF مع XXE.
        
3. **Referer header**
    
    - بعض السيرفرات تستخدم الـ Referer في backend requests.
        

---

## 🛠️ How it Works (إزاي بيشتغل SSRF؟)

1. المستخدم يدخل **URL** في parameter.
    
2. السيرفر يعمل request للـ URL ده.
    
3. المهاجم يغير الـ URL لمكان داخلي/محمي.
    
4. السيرفر يرجع البيانات أو يتفاعل مع النظام الداخلي.
    

---

## 🎬 Example Flow (مثال مبسط)

- باراميتر:
    
    ```
    POST /product/stock
    stockApi=http://api.example.com/item/123
    ```
    
- المهاجم يغير:
    
    ```
    stockApi=http://localhost/admin
    ```
    
- السيرفر يطلب `/admin` من نفسه → المهاجم يشوف الـ admin panel.
    

---
