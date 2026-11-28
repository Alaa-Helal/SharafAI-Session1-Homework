# المهمة الأسبوعية - الجلسة الأولى: هندسة الأوامر وأساسيات LLMs

**إعداد الطالبـة :**    Alaa_Omar_Helal

## 

##  الأمر الأول: تحسين وهيكلة كود OOP

### 1. النسخة الضعيفة (Weak Prompt)

> "حسن هالكود وخلي كلاسات"

```
emp_names = ["Ahmad", "Sarah"]
emp_types = ["FullTime", "PartTime"]
emp_hours = [160, 80]

def calc_salaries():
    for i in range(len(emp_names)):
        if emp_types[i] == "FullTime":
            print(emp_hours[i] * 25 + 500)
        else:
            print(emp_hours[i] * 20)

```

#### الرد الناتج عن النسخة الضعيفة:

```
class Employee:
    def __init__(self, name, emp_type, hours):
        self.name = name
        self.type = emp_type
        self.hours = hours

    def calc_salary(self):
        if self.type == "FullTime":
            return self.hours * 25 + 500
        else:
            return self.hours * 20

emp1 = Employee("Ahmad", "FullTime", 160)
print(emp1.calc_salary())

```

### 2. النسخة المهندسة بإطار T-C-R-E-I (Engineered Prompt)

> **\[Role & Task\]:** أنت مهندس جودة أكواد خبير في لغة Python ومبادئ Clean Code. قم بإعادة هيكلة الكود التالي ليصبح كائني التوجه (OOP) بالكامل.
>
> **\[Context\]:** الكود جزء من نظام إدارة موارد بشرية يستقبل آلاف الموظفين ويحتاج سهولة للتوسع في إضافة أنواع موظفين جديدة مستقبلاً.
>
> **\[Constraints\]:** طبق مبدأ المسؤولية الواحدة (SRP) ومبدأ المفتوح/المغلق (OCP). استخدم الكلاسات المجردة (`Abstract Base Class`) والوراثة. يمنع استخدام شروط `if/else` لفحص نوع الموظف داخل دالة الحساب.
>
> **\[Format\]:** قدم الكود المطور كاملاً أولاً مع تعليقات توضيحية، ثم جدولاً يقارن بين الكود القديم والجديد من حيث الصيانة والتعقيد.
>
> **الكود المراد تعديله:**
>
> `emp_names = ["Ahmad", "Sarah"] ...`

#### الرد الناتج عن النسخة المهندسة:

```
from abc import ABC, abstractmethod

class Employee(ABC):
    def __init__(self, name: str, hours_worked: float):
        self.name = name
        self.hours_worked = hours_worked

    @abstractmethod
    def calculate_salary(self) -> float:
        pass

class FullTimeEmployee(Employee):
    HOURLY_RATE = 25.0
    BONUS = 500.0

    def calculate_salary(self) -> float:
        return (self.hours_worked * self.HOURLY_RATE) + self.BONUS

class PartTimeEmployee(Employee):
    HOURLY_RATE = 20.0

    def calculate_salary(self) -> float:
        return self.hours_worked * self.HOURLY_RATE

# الاستخدام
employees = [
    FullTimeEmployee("Ahmad", 160),
    PartTimeEmployee("Sarah", 80)
]

for emp in employees:
    print(f"الموظف: {emp.name} | الراتب: ${emp.calculate_salary():,.2f}")

```

#### جدول المقارنة المرفق في الرد:

| المعيار | الكود الأصل / الضعيف | الكود المهندس (OOP) | 
| ----- | ----- | ----- | 
| **التوسع (Extensibility)** | تعديل الدالة الأصلية وإضافة `if/else` عند كل نوع جديد. | إضافة Class جديد يرث من `Employee` دون مساس بالكود القائم. | 
| **مبدأ SRP** | الدالة تحسب وتحدد الأنواع وتطبع في مكان واحد. | كل كلاس مسؤول فقط عن حساب راتب نوعه الخاص. | 
| **سهولة الاختبار** | صعبة بسبب الاعتماد على قوائم متوازية مفككة. | سهلة عبر اختباري وحدات (Unit Tests) مستقلا لكل كلاس. | 

### 3. سبب التحسين والتحليل

* **ما تم إضافته:** فرض مبادئ SOLID (تحديد OCP و SRP) واستخدام `Abstract Base Class` ومنع الشروط الشرطية لتحديد الأنواع.

* **السبب:** الأمر الضعيف أعاد فقط مغلفة بسيطة (Wrapper) حول نفس المنطق الشرطي الضعيف، بينما الأمر المهندس أجبر النموذج على تطبيق المعايير البرمجية الاحترافية القابلة للتوسع والصيانة على مستوى الشركات.

##  الأمر الثاني: كفاءة الخوارزميات وتحسين البحث 

### 1. النسخة الضعيفة (Weak Prompt)

> "عندي قائمة ارقام أوجد العناصر المكررة واطبعها بكود سريع"

#### الرد الناتج عن النسخة الضعيفة:

```
def get_duplicates(arr):
    duplicates = []
    for x in arr:
        if arr.count(x) > 1 and x not in duplicates:
            duplicates.append(x)
    return duplicates

```

### 2. النسخة المهندسة بإطار T-C-R-E-I (Engineered Prompt)

> **\[Role & Task\]:** بصفتك مهندس خوارزميات وهياكل بيانات، أعد كتابة الدالة التالية المخصصة لاستخراج العناصر المكررة من قائمة (`list`).
>
> **\[Context\]:** الدالة ستعمل في بيئة إنتاج حية تقتضي معالجة مصفوفات تحتوي على أكثر من 5,000,000 عنصر في الذاكرة.
>
> **\[Constraints\]:** يجب أن يكون التعقيد الزمني خطياً $O(N)$ تماماً، والتعقيد المكاني لا يتجاوز $O(N)$. يمنع استخدام `arr.count()` أو الحلقات المتداخلة $O(N^2)$. لا تستخدم مكتبات خارجية.
>
> **\[Format\]:** اكتب الكود بلغة Python مع الشرح الفني للتعقيد الزمني والمكاني في 3 نقاط محددة.

#### الرد الناتج عن النسخة المهندسة:

```
def find_duplicates_fast(arr):
    seen = set()
    duplicates = set()
    
    for item in arr:
        if item in seen:
            duplicates.add(item)
        else:
            seen.add(item)
            
    return list(duplicates)

```

#### الشرح الفني المرفق في الرد:

1. **التعقيد الزمني** $O(N)$**:** يمر البرنامج على القائمة مرة واحدة فقط. البحث والإضافة في `set` يستغرق وقتاً ثابتاً $O(1)$ في المتوسط.

2. **التعقيد المكاني** $O(N)$**:** يتم استخدام مجموعتين (`seen` و `duplicates`) لتخزين العناصر الفريدة، وهو ما يتناسب طردياً مع عدد العناصر في أسوأ حالة.

3. **تفوق الحل:** تجنب استخدام `.count()` التي تجري بحثاً خطياً داخلياً $O(N)$ مع كل عنصر، مما كان يرفع التعقيد الإجمالي إلى $O(N^2)$.

### 3. سبب التحسين والتحليل

* **ما تم إضافته:** تحديد حجم البيانات (5 ملايين عنصر) وفرض التعقيد الزمني المطلوب $O(N)$ صراحةً وتحديد هيكل البيانات المناسب (`set`).

* **السبب:** الأمر الضعيف أنتج كوداً يعتمد على `arr.count(x)` وهو ذو تعقيد زمن $O(N^2)$ يؤدي للانفجار الحسابي (Computational Explosion) عند الملايين، بينما أدى الأمر المهندس إلى تخفيض عدد العمليات الحسابية من مئات المليارات إلى بضعة ملايين فقط.

##  الأمر الثالث: تحسين استعلام SQL بطيء

### 1. النسخة الضعيفة (Weak Prompt)

> "عندي كويري بطيئة بالسيرفر أصلحها"

```
SELECT * FROM orders WHERE YEAR(order_date) = 2024 AND customer_id IN (SELECT id FROM customers WHERE country = 'Syria');

```

#### الرد الناتج عن النسخة الضعيفة:

```
-- يمكنك إضافة Index على تاريخ الطلب والدولة لتحسين الأداء
SELECT * FROM orders WHERE YEAR(order_date) = 2024 AND customer_id IN (SELECT id FROM customers WHERE country = 'Syria');

```

### 2. النسخة المهندسة بإطار T-C-R-E-I (Engineered Prompt)

> **\[Role & Task\]:** أنت خبير إدارة قواعد بيانات PostgreSQL (Database Administrator). قم بإعادة صياغة استعلام SQL التالي لتحسين سرعة الاستجابة.
>
> **\[Context\]:** جدول `orders` يحتوي على 20 مليون سجل، وجدول `customers` يحتوي على مليون سجل. الاستعلام حالياً يسبب بطئاً شديداً واستغلالاً كبيراً للمعالج.
>
> **\[Constraints\]:** تجنب استخدام الدوال مثل `YEAR()` على الأعمدة المفهرسة لمنع كسر الفهرس (SARGable Query). استبدل الاستعلام الفرعي `IN (SELECT ...)` بـ `JOIN` صريح.
>
> **\[Format\]:** الاستعلام المطور أولاً، ثم اقتراح الفهارس (Indexes) المناسبة، ثم شرح سبب التحسين.

#### الرد الناتج عن النسخة المهندسة:

```
-- الاستعلام المطور المحسن (SARGable)
SELECT o.order_id, o.customer_id, o.order_date, o.total_amount
FROM orders o
INNER JOIN customers c ON o.customer_id = c.id
WHERE c.country = 'Syria'
  AND o.order_date >= '2024-01-01' 
  AND o.order_date < '2025-01-01';

-- الفهارس المقترحة لرفع الكفاءة:
CREATE INDEX idx_customers_country ON customers(country);
CREATE INDEX idx_orders_customer_date ON orders(customer_id, order_date);

```

### 3. سبب التحسين والتحليل

* **ما تم إضافته:** قيد عدم كسر الفهرس (`SARGable`) واستبدال `IN` بـ `JOIN` وتحديد أعمدة بديلة لـ `SELECT *`.

* **السبب:** الاستعلام القديم يطبق دالة `YEAR()` على كل صف مما يجبر المحرك على عمل `Full Table Scan` لـ 20 مليون صف. الأمر المهندس ألزم النموذج باستخدام نطاق تواريخ صريح يتيح للمحرك استخدام الـ `Index Range Scan`.

##  الأمر الرابع: استخراج وتنسيق سجلات الأخطاء Logs (Few-shot Prompting)

### 1. النسخة الضعيفة 

> "اقرأ اللوغز وعطيني الأخطاء"

```
2026-11-20 10:15:30 [INFO] User 402 logged in
2026-11-20 10:16:02 [ERROR] Database Connection Failed - Host unreachable (Timeout 5000ms)
2026-11-20 10:17:11 [WARN] Memory high usage: 88%
2026-11-20 10:18:45 [ERROR] Payment Processing Failed - Card Declined for User 901

```

#### الرد الناتج عن النسخة الضعيفة:

> حدث خطأ في الاتصال بقاعدة البيانات بسبب التايم أوت، وحدث خطأ آخر في الدفع لأن الكرت اترفض للمستخدم 901.

### 2. النسخة المهندسة بإطار T-C-R-E-I مع تقنية (Few-shot)

> **\[Role & Task\]:** أنت محلل نظم وأمن معلومات. استخرج أخطاء النظام من السجلات المرفقة وصنفها بدقة.
>
> **\[Context\]:** سيتم إرسال هذه البيانات مصفوفة بنظام مراقبة تلقائي لتوليد التنبيهات.
>
> **\[References (Few-shot Examples)\]:**
>
> *مثال لتنسيق المخرج المطلوبة:*
>
> ```
> [
>   {
>     "timestamp": "2026-11-20 10:16:02",
>     "error_level": "CRITICAL",
>     "service": "Database",
>     "message": "Host unreachable"
>   }
> ]
> 
> ```
>
> **\[Constraints\]:** استخرج فقط الأسطر من نوع `[ERROR]`. تجاهل `INFO` و `WARN`. يجب أن يكون المخرج بصيغة **JSON Array** حصرية بدون أي نص مقدمة أو خاتمة.
>
> **السجلات للتحليل:**
>
> `2026-11-20 10:15:30 [INFO] ...`

#### الرد الناتج عن النسخة المهندسة:

```
[
  {
    "timestamp": "2026-11-20 10:16:02",
    "error_level": "ERROR",
    "service": "Database Connection",
    "message": "Host unreachable (Timeout 5000ms)"
  },
  {
    "timestamp": "2026-11-20 10:18:45",
    "error_level": "ERROR",
    "service": "Payment Processing",
    "message": "Card Declined for User 901"
  }
]

```

### 3. سبب التحسين والتحليل

* **ما تم إضافته:** استخدام تقنية **Few-shot** لإعطاء مثال سياقي وتحديد صيغة JSON صريحة وتجاهل باقي أنواع اللوغز.

* **السبب:** الأمر الضعيف أعاد نصاً حراً غير معالج لا يمكن ربطه برمجياً، بينما الهندسة الدقيقة أعادت صيغة هيكلية منظمة قابلة للدمج المباشر مع برمجيات أخرى دون الحاجة لمعالجة نصية ثانوية.

##  الأمر الخامس ومقارنة النماذج: توليد مواصفات واجهة UI/UX (تمرين المختبر رقم 4)

سنستخدم هذا الأمر لإجراء **المقارنة بين نموذجين مختلفين (ChatGPT - GPT-4o vs Claude 3.5 Sonnet)**.

### 1. النسخة الضعيفة (Weak Prompt)

> "أريد تصميم واجهة تطبيق لوحة تحكم سريعة"

### 2. النسخة المهندسة بإطار T-C-R-E-I

> **\[Role & Task\]:** بصفتك مصمم واجهات وتجربة مستخدم (UI/UX Architect) متقدم. صمم هيكل واجهة المستخدم (Component Structure) للوحة تحكم إدارة الاشتكاوات والملاحظات.
>
> **\[Context\]:** التطبيق موجه لفرق الدعم الفني التي تتعامل مع مئات التذاكر يومياً وتحتاج سرعة وسلاسة الوصول للمعلومة.
>
> **\[Constraints\]:** استخدم هيكل المكونات المتوافقة مع مكتبة TailwindCSS. ركز على تيسير الوصول (Accessibility - WCAG Guidelines). تجنب التعقيد البصري.
>
> **\[Format\]:** جدول ينظم المكونات الأساسية (Components)، وظيفتها، وألوان الهوية البصرية المقترحة بالهكس (Hex codes)، متبوعاً بقائمة بأهم 3 إرشادات UX للتطبيق.

### 3. نتائج مقارنة النماذج (Model Comparison Matrix)

تم تنفيذ **الأمر المهندس نفسه** على كل من **ChatGPT (GPT-4o)** و **Claude 3.5 Sonnet**:

| وجه المقارنة | ChatGPT (GPT-4o) | Claude 3.5 Sonnet | 
| ----- | ----- | ----- | 
| **الالتزام بالصيغة (Format)** | ممتاز جداً، التزم بالجدول وقائمة الإرشادات بصرامة دون مقدمات طويلة. | ممتاز، التزم بالجدول لكن أضاف شرحاً إنشائياً إضافياً في البداية. | 
| **جودة المكونات (UI Components)** | ركز على المكونات التقليدية: Sidebar, Top Bar, Metrics Cards, Data Table. | اقتنع بمكونات أكثر تفاعلية مخصصة للدعم: Ticket Detail Modal, Quick Action Palette, Status Badges. | 
| **الدقة في القيود (Tailwind & Hex)** | قدم ألوان محددة بنجاح (`#1E293B`, `#3B82F6`) مع كلاسات Tailwind جاهزة. | قدم ألوان مع توضيح نسبة التباين (Contrast Ratio) لضمان معايير الـ WCAG بشكل أدق. | 
| **العمق الفني لشروط الـ UX** | أعطى إرشادات عامة مثل: التجاوب مع شاشات الموبايل والوضع الداكن. | أعطى إرشادات دقيقة مثل: اختصارات لوحة المفاتيح (Keyboard Navigation) وتخفيف الإجهاد البصري. | 

#### التقييم النهائي للمقارنة:

* **ChatGPT (GPT-4o):** أسرع وأكثر التزاماً دقيقاً ومباشراً بالهيكل المطلوب دون زيادة.

* **Claude 3.5 Sonnet:** أعمق فنياً وأكثر إبداعاً في تفاصيل تجربة المستخدم (UX) وتطبيق معايير إمكانية الوصول (Accessibility).