
## **1. Content Security Policy (CSP) 🛡️**

### **1.1 What is CSP?**

- **CSP = Content Security Policy** → HTTP Response Header.
    
- هدفه إنه **يقلل فرص تشغيل الـ JavaScript الضار** أو أي resources غير مصرح بيها.
    
- بيشتغل عن طريق **قائمة Allow / Deny** لمصادر الـ Scripts, Styles, Images, Frames.
    

### **1.2 Example**

Header من السيرفر:

```
Content-Security-Policy: script-src 'self' https://apis.google.com
```

**معناه:**

- يسمح فقط للـ Scripts من نفس الموقع (`'self'`).
    
- أو من `https://apis.google.com`.
    

### **1.3 Why Important?**

- يمنع معظم **XSS Attacks** حتى لو فيه injection.
    
- يحد من تأثير أي JavaScript ضار.
    

### **1.4 Common CSP Directives:**

- `default-src` → المصادر الافتراضية.
    
- `script-src` → السماح أو منع الـ Scripts.
    
- `img-src` → السماح أو منع الصور.
    
- `style-src` → CSS Sources.
    

### **1.5 Weakness (Misconfiguration):**

- `unsafe-inline` → يسمح بتشغيل أي inline JS (خطر جدًا).
    
- `*` → يسمح بأي source (مالوش لازمة).
    
- **Allow external CDN** → ممكن attacker يرفع JS ضار على الـ CDN.
    

### **1.6 Bypass CSP:**

- استخدام نفس المصدر المسموح به (مثلاً موقع فيه trusted CDN).
    
- استغلال misconfigurations (allow inline أو data URI).
    
- Injection في أماكن مش محمية (e.g., JSONP endpoint).
    

---

## **2. WAF (Web Application Firewall) 🔥**

### **2.1 What is WAF?**

- **Web Application Firewall**.
    
- بيشتغل زي **Filter**: يشوف الـ HTTP Requests ويقرر يسمح أو يمنع.
    
- معمول أساسًا للحماية من:
    
    - **SQL Injection**
        
    - **Cross-Site Scripting (XSS)**
        
    - **Remote Code Execution (RCE)**
        
    - **File Inclusion**
        

### **2.2 Types of WAF:**

1. **Cloud-Based:** زي Cloudflare, AWS WAF.
    
2. **Hardware Appliance:** أجهزة فعلية في الـ Data Center.
    
3. **Software-Based:** تنزلها على سيرفر.
    

### **2.3 Detection (إزاي تعرف إن فيه WAF؟)**

- لما تبعت **Payload** (مثلاً `<script>alert(1)</script>`) ويجي:
    
    - **403 Forbidden**
        
    - **Custom Block Page** (Cloudflare Error, Akamai, إلخ).
        
- Tools:
    
    - **Wafw00f**:
        
        ```
        wafw00f https://target.com
        ```
        

### **2.4 WAF Rules:**

- كل WAF ليه **Rules** جاهزة (Signature-based).
    
- مثال:
    
    - Rule تمنع أي request فيه كلمة `UNION SELECT`.
        
    - Rule تمنع `<script>` في الـ query.
        

---

## **3. WAF Bypass Techniques 🕵️**

### **3.1 Why Bypass?**

- علشان تختبر فعلاً إذا الموقع محمي ولا لأ.
    
- مهم في Bug Bounty و PenTest.
    

### **3.2 Methods:**

#### **a) Encoding & Obfuscation**

- تغيير شكل الـ Payload بحيث ما يتعرفش بسهولة.
    
- مثال XSS:
    
    ```
    <scr<script>ipt>alert(1)</scr<script>ipt>
    ```
    
    أو URL Encode:
    
    ```
    %3Cscript%3Ealert(1)%3C/script%3E
    ```
    

#### **b) Case Switching**

- بعض WAFs sensitive لحروف كبيرة وصغيرة.
    
- مثال:
    
    ```
    <ScRiPt>alert(1)</ScRiPt>
    ```
    

#### **c) Noise Parameters**

- إضافة parameters زيادة:
    
    ```
    ?id=1/**/UNION/**/SELECT
    ```
    

#### **d) Payload Splitting**

- استغلال fact إن بعض WAFs ما بتقرأش الـ payload كامل:
    
    ```
    <scri
    pt>alert(1)</scri
    pt>
    ```
    

#### **e) Using JSON / Alternative Syntax**

- أحيانًا WAF مش بيشوف JS داخل JSON أو Event Handler زي:
    
    ```
    <img src=x onerror=alert(1)>
    ```
    

---

## **4. Example: XSS Bypass**

**Original Payload:**

```html
<script>alert(1)</script>
```

**WAF Blocks → Use Obfuscation:**

```html
<scr<script>ipt>alert(1)</scr<script>ipt>
```

**Or URL Encoded:**

```html
%3Cscript%3Ealert(1)%3C/script%3E
```

---

## **5. Tools 🛠️**

- **Wafw00f** → تحديد نوع الـ WAF.
    
- **Burp Suite** → تعديل الـ Payloads بسرعة وتجريب bypass.
    
- **Nmap NSE Scripts** → فحص WAF.
    

---

## **6. Notes for Pentesters**

- وجود WAF مش معناه الموقع آمن 100%.
    
- Misconfiguration في WAF = ممكن يفتحلك الباب.
    
- **Always report** bypass techniques ethically (Responsible Disclosure).
    

---

### **النهاية:**

- **CSP** → حماية ضد XSS + Content Control.
    
- **WAF** → حماية ضد معظم الهجمات المعروفة.
    
- لكن: أي **Misconfiguration أو Weak Rule** = فرصة للـ Bypass.
    

---

