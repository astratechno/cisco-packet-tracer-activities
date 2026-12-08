<div dir="rtl">

# النشاط 2 – شبكة مكتب صغير

**المستوى:** متقدم 🟠 &nbsp;|&nbsp; **الوقت المتوقع:** 40–60 دقيقة &nbsp;|&nbsp; 

![شكل الشبكة](topology2.png)

## السيناريو
مكتب محاسبة يحتاج شبكة لموظفيه باستخدام النطاق **192.168.10.0**.
يجب أن يصل الموظفون إلى السيرفر الداخلي بكتابة الاسم **office.srv** بدلاً من رقم الـ IP، وأن يتصل لابتوب المدير بشبكة واي فاي **محمية**.

## الأجهزة
| الجهاز | الاسم في النشاط |
|---|---|
| HomeRouter-PT-AC | Office-Router |
| Switch 2960 (×2) | SW1، SW2 |
| PC (×3) | PC1، PC2، PC3 |
| Server | Office-Server |
| Laptop (مع كرت WPC300N) | Manager-Laptop |

## ماذا ستتعلم؟
- ربط جهازَي **Switch** بالكابل المناسب.
- تغيير IP الراوتر وإعدادات **DHCP** (نطاق العناوين وعنوان DNS).
- تأمين الواي فاي بـ **WPA2**.
- تشغيل خدمة **DNS** وإضافة سجل **A Record**.
- تسمية الـ Switch من **سطر الأوامر (CLI)**: أول أوامر Cisco.

## 🔍 قسم استكشاف (اختياري)
في نهاية النشاط تجربة عملية: ماذا يحدث عند إنشاء **حلقة (Loop)** بين الأجهزة؟ ولماذا يتحول أحد المنافذ إلى **اللون البرتقالي**؟ جرّب وابحث بنفسك عن **STP**.

## ابدأ الآن
1. حمّل الملف: [`Activity2-M1-Office.pka`](./Activity2-M1-Office.pka)
2. افتحه في **Packet Tracer 9.0.1** أو أحدث.
3. اتبع التعليمات في نافذة النشاط.

## نصائح
- اكتب أسماء الأجهزة **كما هي بالضبط**، لأن التقييم يعتمد عليها.
- أعدّ **الراوتر أولاً** قبل الأجهزة، حتى تأخذ العناوين الصحيحة من DHCP.
- أضواء الـ Switch قد تبقى **برتقالية** حتى 30 ثانية قبل أن تصبح خضراء. هذا طبيعي.
- إذا ظهر لجهاز عنوان قديم `192.168.0.x`، اختر **Static** ثم **DHCP** مرة أخرى.

[⬅️ الرجوع للموديول](../README.md)

</div>

---

# Activity 2 – Small Office Network

**Level:** Advanced 🟠 &nbsp;|&nbsp; **Estimated time:** 40–60 minutes &nbsp;|&nbsp; 

![Topology](topology2.png)

## Scenario
An accounting office needs a network for its staff using the address range **192.168.10.0**.
Employees should reach the internal server by typing **office.srv** instead of an IP address, and the manager's laptop must connect to a **secured** Wi-Fi network.

## Devices
| Device | Name in the Activity |
|---|---|
| HomeRouter-PT-AC | Office-Router |
| Switch 2960 (×2) | SW1, SW2 |
| PC (×3) | PC1, PC2, PC3 |
| Server | Office-Server |
| Laptop (with WPC300N module) | Manager-Laptop |

## What You'll Learn
- Connect two **switches** with the correct cable
- Change the router IP and **DHCP** settings (address range and DNS)
- Secure Wi-Fi with **WPA2**
- Run a **DNS** service and add an **A Record**
- Name a switch using the **CLI**: your first Cisco commands

## 🔍 Explore Section (Optional)
At the end, try it yourself: what happens when you create a **loop** between devices? Why does one port turn **orange**? Experiment, then search for **STP**.

## Get Started
1. Download the file: [`Activity2-M1-Office.pka`](./Activity2-M1-Office.pka)
2. Open it in **Packet Tracer 9.0.1** or newer.
3. Follow the instructions in the activity window.

## Tips
- Type device names **exactly** as shown. Grading depends on them.
- Configure the **router first**, so devices get the correct addresses from DHCP.
- Switch links may stay **orange** for up to 30 seconds before turning green. This is normal.
- If a device shows an old `192.168.0.x` address, select **Static** then **DHCP** again.

[⬅️ Back to module](../README.md)
