# servsh
This repo for project servsh# 🌆 منصة خدمات مدينة الشحر | Al-Shihr Services Platform

منصة إلكترونية متكاملة تربط بين مزوّدي الخدمات المحليين في **مدينة الشحر** (مثل النجارين، السباكين، الحدادين، البنّائين، وغيرهم) وبين العملاء الباحثين عن هذه الخدمات بسهولة وأمان.  
تم تطوير المشروع باستخدام **ASP.NET Core MVC** بهدف تقديم تجربة احترافية وسلسة لجميع المستخدمين.

---

## 🖼️ عرض عام للمشروع

<p align="center">
  <img src="assets/images/cover.png" alt="Al Shihr Services Platform" width="800"/>
</p>

---

## 📖 نظرة عامة

تهدف المنصة إلى **رقمنة سوق الخدمات في مدينة الشحر** بحيث يتمكن أي شخص من:
- عرض خدماته كمزوّد محلي.
- البحث عن مزوّدين موثوقين بسهولة.
- تقديم طلبات خدمة مباشرة.
- تقييم الخدمات وتعزيز الثقة.

---

## 🚀 المزايا الرئيسية

### 👷‍♂️ للمزوّدين:
- إنشاء حساب وإدارة الخدمات المقدّمة.
- استلام الطلبات وقبولها أو رفضها.
- عرض التقييمات وتحسين مستوى الخدمة.

### 👥 للعملاء:
- التسجيل وتصفح الخدمات بسهولة.
- طلب الخدمات وتتبع حالتها.
- تقييم المزوّد بعد إتمام العمل.

### 🛠️ للإدارة:
- لوحة تحكم لإدارة المستخدمين والطلبات.
- تقارير وإحصاءات عامة عن النشاط.
- مراقبة جودة الخدمات والمحتوى.

---

## 🧱 هيكل المشروع

### 🔹 الواجهة الأمامية (Frontend)
- Razor Views مبنية على **Bootstrap 5** و **jQuery**.
- واجهات سهلة الاستخدام ومتجاوبة مع جميع الأجهزة.

<p align="center">
  <img src="assets/images/frontend-home.png" alt="واجهة المستخدم الرئيسية" width="700"/>
</p>

---

### 🔹 الواجهة الخلفية (Backend)
- مبنية باستخدام **ASP.NET Core MVC 8.0**.  
- استخدام **Entity Framework Core** لإدارة قاعدة البيانات.  
- مصادقة المستخدمين عبر **ASP.NET Identity**.  

<p align="center">
  <img src="assets/images/backend-dashboard.png" alt="لوحة الإدارة" width="700"/>
</p>

---

## 🗂️ قاعدة البيانات (Database Schema)

<p align="center">
  <img src="assets/images/database-erd.png" alt="ER Diagram - قاعدة البيانات" width="700"/>
</p>

### الجداول الأساسية:
| الجدول | الوصف |
|--------|--------|
| **Users** | بيانات جميع المستخدمين (عملاء ومزوّدين). |
| **Providers** | تفاصيل المزوّدين (التخصص، الهاتف، الموقع، التقييم). |
| **Services** | الخدمات المقدّمة مع الوصف والسعر والصور. |
| **Orders** | الطلبات المقدّمة من العملاء. |
| **Reviews** | تقييمات العملاء بعد إتمام الخدمة. |

---

## 🧰 التقنيات المستخدمة

| المكون | التقنية |
|--------|-----------|
| **اللغة الأساسية** | C# |
| **إطار العمل** | ASP.NET Core MVC 8.0 |
| **ORM** | Entity Framework Core |
| **قاعدة البيانات** | Microsoft SQL Server |
| **التصميم** | Bootstrap 5 + jQuery |
| **المصادقة** | ASP.NET Identity |
| **الاستضافة المقترحة** | IIS / Azure Web App |
| **الخرائط (اختياري)** | Google Maps API |
| **الإشعارات (اختياري)** | SMTP / Twilio / SendGrid |

---

## 🔄 تدفق النظام (System Flow)

<p align="center">
  <img src="assets/images/system-flow.png" alt="System Flow Diagram" width="750"/>
</p>

**الخطوات الأساسية:**
1. المستخدم يسجل (عميل أو مزوّد).  
2. المزوّد يضيف خدماته وصوره.  
3. العميل يطلب الخدمة المطلوبة.  
4. المزوّد يقبل أو يرفض الطلب.  
5. يتم تنفيذ الخدمة وتقييمها.  
6. الإدارة تتابع الطلبات والإحصاءات.

---

## ⚙️ كيفية التشغيل محليًا (Local Setup)

### المتطلبات:
- .NET SDK 8.0 أو أحدث  
- SQL Server Express أو LocalDB  
- Visual Studio 2022 أو Visual Studio Code

### الخطوات:
```bash
# 1. استنساخ المشروع
git clone https://github.com/username/alshihr-services.git
cd alshihr-services

# 2. إعداد الاتصال بقاعدة البيانات
قم بتعديل ملف appsettings.json:
"ConnectionStrings": {
  "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=AlShihrServicesDB;Trusted_Connection=True;"
}

# 3. تنفيذ الهجرات وإنشاء قاعدة البيانات
dotnet ef database update

# 4. تشغيل المشروع
dotnet run
