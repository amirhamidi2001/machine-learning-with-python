# 📘 جزوه جامع یادگیری ماشین با پایتون

**آموزش کامل Machine Learning به زبان فارسی — از صفر تا سطح متوسط، همراه با پیاده‌سازی عملی در Python**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Language](https://img.shields.io/badge/language-فارسی-orange.svg)]()
[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)]()

---

## 👋 معرفی

سلام! من **امیر حمیدی** هستم.

این ریپازیتوری، جزوه‌ای کامل و کاملاً فارسی از یادگیری ماشین با پایتون است که آن را برای دانشجویانی نوشته‌ام که می‌خواهند بدون نیاز به هیچ پیش‌زمینه‌ای، از مفاهیم پایه تا پیاده‌سازی عملی الگوریتم‌های اصلی یادگیری ماشین را یاد بگیرند. تلاش کرده‌ام هر مبحث را با تئوری ساده‌شده، مثال‌های ملموس، کد Python توضیح‌داده‌شده خط‌به‌خط، و پروژه‌های واقعی همراه کنم.

اگر این جزوه برایتان مفید بود، خوشحال می‌شوم با یک ⭐ از این ریپازیتوری حمایت کنید.

🌐 وب‌سایت شخصی: [amirhamidi.pythonanywhere.com](https://amirhamidi.pythonanywhere.com/)
💼 لینکدین: [amir-hamidi](https://www.linkedin.com/in/amir-hamidi-18a815233/)

---

## 💛 تقدیم

تقدیم به قندعسلم؛
همراه همیشگی من در تمام لحظه‌هایی که پای این جزوه نشستم.

---

## 📖 درباره این جزوه

این جزوه شامل **۵ فصل کامل** است و هر مبحث آموزشی با ساختار ثابت زیر نوشته شده تا یادگیری آن ساده، تدریجی و قابل‌اعتماد باشد:

مقدمه و کاربردها → تئوری و ریاضیات ساده‌شده → تصویر ذهنی (دیاگرام ASCII) → مثال ساده → آموزش کدنویسی خط‌به‌خط → مثال با دیتاست واقعی → تحلیل نتایج → اشتباهات رایج → نکات مهم → خلاصه → تمرین و پاسخ تشریحی → پروژه عملی

**پیش‌نیاز:** هیچ! فقط آشنایی مقدماتی با برنامه‌نویسی کافی است.

**کتابخانه‌های استفاده‌شده:** `numpy` · `pandas` · `matplotlib` · `seaborn` · `scikit-learn`

---

## 📚 فهرست کامل

### [فصل اول: مقدمه یادگیری ماشین با پایتون](chapter-01-introduction/README.md)
- به دوره یادگیری ماشین خوش آمدید
- مقدمه یادگیری ماشین
- تفاوت هوش مصنوعی، یادگیری ماشین و یادگیری عمیق
- کاربردهای یادگیری ماشین
- انواع یادگیری ماشین (نظارت‌شده / بدون نظارت / تقویتی)
- مراحل انجام یک پروژه یادگیری ماشین
- معرفی کتابخانه‌های مورد نیاز
- نصب Python، VS Code، Jupyter Notebook، Anaconda و کتابخانه‌ها
- جدول مقایسه · خلاصه فصل · کوییز · پاسخ تمرین‌ها · پروژه کوچک

### [فصل دوم: رگرسیون (Regression)](chapter-02-regression/README.md)
- مقدمه رگرسیون
- رگرسیون خطی و رگرسیون خطی ساده
- تابع هزینه (Cost Function)
- گرادیان کاهشی (Gradient Descent)
- ارزیابی مدل: MAE، MSE، RMSE، R2 Score
- کاربرد Numpy، Pandas و Matplotlib در رگرسیون
- رگرسیون چندگانه و مهندسی ویژگی (Feature Engineering)
- رگرسیون چند جمله‌ای و رگرسیون غیرخطی
- جدول مقایسه الگوریتم‌ها
- پروژه: پیش‌بینی قیمت خانه (California Housing)
- خلاصه · کوییز · پاسخ تمرین‌ها · آزمایشگاه عملی

### [فصل سوم: طبقه‌بندی (Classification)](chapter-03-classification/README.md)
- مقدمه طبقه‌بندی
- K نزدیک‌ترین همسایه (KNN) — انتخاب K و معیارهای فاصله
- ارزیابی مدل: Accuracy، Precision، Recall، F1 Score، Confusion Matrix
- درخت تصمیم (Decision Tree) — Entropy و Information Gain
- رگرسیون لجستیک (Logistic Regression) — تابع سیگموید
- ماشین بردار پشتیبان (SVM) — Kernel Trick
- جدول مقایسه الگوریتم‌ها
- پروژه: تشخیص بیماری
- پروژه: تشخیص ایمیل اسپم
- خلاصه · کوییز · پاسخ تمرین‌ها · آزمایشگاه عملی

### [فصل چهارم: خوشه‌بندی (Clustering)](chapter-04-clustering/README.md)
- مقدمه خوشه‌بندی
- K-Means — روش آرنج (Elbow Method) و ضریب سیلوئت (Silhouette Score)
- خوشه‌بندی سلسله‌مراتبی (Hierarchical Clustering) و Dendrogram
- DBSCAN — پارامترها، مزایا و معایب
- جدول مقایسه الگوریتم‌ها
- پروژه: تقسیم‌بندی مشتریان (Customer Segmentation)
- آزمایشگاه عملی · خلاصه · کوییز · پاسخ تمرین‌ها

### [فصل پنجم: سیستم‌های پیشنهاددهنده (Recommender Systems)](chapter-05-recommender-systems/README.md)
- مقدمه سیستم‌های پیشنهاددهنده
- فیلترینگ مبتنی بر محتوا (Content-Based) — TF-IDF و شباهت کسینوسی
- فیلترینگ مشارکتی (Collaborative Filtering) — User-Based و Item-Based
- تجزیه ماتریسی (Matrix Factorization)
- آشنایی با دیتاست MovieLens
- پروژه: ساخت سیستم پیشنهاد فیلم
- پروژه: ساخت سیستم پیشنهاد محصول
- جدول مقایسه روش‌ها · آزمایشگاه عملی · خلاصه · کوییز · پاسخ تمرین‌ها

---

## 🗂 ساختار ریپازیتوری

```
machine-learning-with-python/
├── README.md
├── LICENSE
├── .gitignore
│
├── chapter-01-introduction/
│   └── README.md
├── chapter-02-regression/
│   └── README.md
├── chapter-03-classification/
│   └── README.md
├── chapter-04-clustering/
│   └── README.md
└── chapter-05-recommender-systems/
    └── README.md
```

---

## 🤝 مشارکت

اگر خطایی در متن یا کدها پیدا کردید یا پیشنهادی برای بهبود دارید، خوشحال می‌شوم از طریق Issue یا Pull Request با من در میان بگذارید.

## 📄 لایسنس

این پروژه تحت لایسنس [MIT](LICENSE) منتشر شده است.

---

<p align="center">Built with ❤️ by <a href="https://github.com/amirhamidi2001">Amir Hamidi</a></p>
