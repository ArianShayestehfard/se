## UC-01 نمای کلی

```mermaid
flowchart LR
 S(["👤 دانشجو"])
 A(["👤 مدیر سیستم"])
 subgraph SYS["سامانه"]
  u1(["ثبت‌نام"])
  u2(["ورود"])
  u3(["مدیریت سوابق تحصیلی"])
  u4(["دریافت برنامهٔ پیشنهادی"])
  u5(["ویرایش و ذخیرهٔ برنامه"])
  u6(["مدیریت دروس و گروه‌ها"])
 end
 S --- u1
 S --- u2
 S --- u3
 S --- u4
 S --- u5
 A --- u2
 A --- u6
```

## UC-02 دانشجو

```mermaid
flowchart LR
 S(["👤 دانشجو"])
 subgraph SYS["سامانه"]
  u1(["ثبت‌نام و ورود"])
  u2(["ثبت و ویرایش اطلاعات تحصیلی"])
  u3(["ثبت دروس گذرانده‌شده"])
  u4(["مشاهدهٔ چارت درسی"])
  u5(["مشاهدهٔ دروس ارائه‌شده"])
  u6(["دریافت برنامهٔ پیشنهادی"])
  u7(["مقایسهٔ برنامه‌ها"])
  u8(["تغییر دستی برنامه"])
  u9(["ذخیرهٔ برنامه"])
  u10(["بررسی شرایط اخذ دروس"])
  u11(["نمایش علت خطا"])
 end
 S --- u1
 S --- u2
 S --- u3
 S --- u4
 S --- u5
 S --- u6
 S --- u7
 S --- u8
 S --- u9
 u6 -. include .-> u10
 u8 -. include .-> u10
 u11 -. extend .-> u10
```

## UC-03 مدیر سیستم

```mermaid
flowchart LR
 A(["👤 مدیر سیستم"])
 subgraph SYS["سامانه"]
  u1(["ورود"])
  u2(["مدیریت اطلاعات دروس"])
  u3(["تعریف پیش‌نیاز و هم‌نیاز"])
  u4(["مدیریت چارت درسی"])
  u5(["ثبت دروس نیمسال"])
  u6(["ثبت گروه، استاد و زمان"])
  u7(["تنظیم سقف واحد"])
 end
 A --- u1
 A --- u2
 A --- u3
 A --- u4
 A --- u5
 A --- u6
 A --- u7
```

## CD-01 مدل دامنه

```mermaid
classDiagram
class Curriculum{
 +String major
 +String degree
}
class Course{
 +String code
 +String title
 +int units
}
class CourseRelation{
 +RelationType type
}
class Term{
 +String code
 +boolean isCurrent
}
class Offering{
 +int groupNo
 +String instructor
}
class ClassSession{
 +DayOfWeek weekDay
 +Time start
 +Time end
 +overlaps(other) boolean
}
class Student{
 +int entryYear
 +int currentTerm
}
class CompletedCourse{
 +decimal grade
 +boolean passed
}
class Plan{
 +String name
 +PlanStatus status
 +totalUnits() int
}
class UnitLimit{
 +int maxUnits
}
Curriculum "0..*" o-- "1..*" Course
Course "1" -- "0..*" CourseRelation : دارد
CourseRelation "0..*" --> "1" Course : نیازمند
Term "1" *-- "0..*" Offering
Course "1" -- "0..*" Offering
Offering "1" *-- "1..*" ClassSession
Student "0..*" --> "1" Curriculum
Student "1" *-- "0..*" CompletedCourse
CompletedCourse "0..*" --> "1" Course
Student "1" *-- "0..*" Plan
Plan "0..*" o-- "1..*" Offering
Plan "0..*" --> "1" Term
Term "1" -- "1..*" UnitLimit
```

## CD-02 حساب‌های کاربری

```mermaid
classDiagram
class Account{
 <<abstract>>
 -String username
 -String passwordHash
 +verifyPassword(raw) boolean
}
class Student{
 -String major
 -String degree
 -int currentTerm
}
class Admin
Account <|-- Student
Account <|-- Admin
```

## CD-03 سرویس‌ها و ذخیره‌سازی

```mermaid
classDiagram
class AuthService{
 +register()
 +login()
 +authorize(role)
}
class CatalogService{
 +saveCourse()
 +saveOffering()
 +setUnitLimit()
}
class AcademicRecordService{
 +addCompletedCourse()
 +remainingCourses()
}
class EligibilityService{
 +eligibleCourses()
 +validate(plan)
}
class PlanGenerator{
 +generate(student, term)
}
class PlanService{
 +compare()
 +save()
}
class Violation{
 +String ruleId
 +String message
}
class Repository{
 <<interface>>
}
class DatabaseRepository
Repository <|.. DatabaseRepository
PlanGenerator ..> EligibilityService
PlanGenerator ..> AcademicRecordService
PlanService ..> EligibilityService
EligibilityService ..> Violation
AuthService ..> Repository
CatalogService ..> Repository
AcademicRecordService ..> Repository
EligibilityService ..> Repository
PlanService ..> Repository
```

## SD-01 ثبت‌نام و ورود

```mermaid
sequenceDiagram
actor S as دانشجو
participant UI as رابط کاربری
participant A as AuthService
participant DB as پایگاه داده
opt حساب ندارد
 S->>UI: ثبت‌نام
 UI->>A: register()
 A->>DB: بررسی یکتایی و ذخیرهٔ رمز هش‌شده
 A-->>UI: نتیجه
end
S->>UI: نام کاربری و رمز
UI->>A: login()
A->>DB: خواندن حساب
DB-->>A: حساب
alt معتبر
 A-->>UI: نشست کاربر
else نامعتبر
 A-->>UI: پیام خطا
end
```

## SD-02 ثبت درس گذرانده‌شده

```mermaid
sequenceDiagram
actor S as دانشجو
participant UI as رابط کاربری
participant R as AcademicRecordService
participant DB as پایگاه داده
S->>UI: انتخاب درس و نمره
UI->>R: addCompletedCourse()
R->>DB: ذخیرهٔ سابقه
R->>DB: خواندن چارت و سوابق
DB-->>R: داده‌ها
R-->>UI: دروس باقی‌مانده
UI-->>S: نمایش
```

## SD-03 تولید برنامهٔ پیشنهادی

```mermaid
sequenceDiagram
actor S as دانشجو
participant UI as رابط کاربری
participant G as PlanGenerator
participant E as EligibilityService
participant DB as پایگاه داده
S->>UI: درخواست پیشنهاد
UI->>G: generate()
G->>E: eligibleCourses()
E->>DB: سوابق، چارت و گروه‌های نیمسال
DB-->>E: داده‌ها
E-->>G: دروس مجاز و دلیل رد بقیه
loop برای هر ترکیب کاندیدا
 G->>E: validate(plan)
 E-->>G: فهرست تخلف‌ها
end
alt برنامهٔ معتبر وجود دارد
 G-->>UI: برنامه‌های پیشنهادی
else برنامهٔ معتبری نیست
 G-->>UI: علت
end
UI-->>S: نمایش و مقایسه
```

## SD-04 تغییر و ذخیرهٔ برنامه

```mermaid
sequenceDiagram
actor S as دانشجو
participant UI as رابط کاربری
participant P as PlanService
participant E as EligibilityService
participant DB as پایگاه داده
S->>UI: تغییر گروه‌ها
UI->>P: save(plan)
P->>E: validate(plan)
E-->>P: نتیجه
alt بدون تخلف
 P->>DB: ذخیره
 P-->>UI: تأیید
else دارای تخلف
 P-->>UI: خطاها و دلیل آن‌ها
end
```

## SD-05 ثبت گروه درسی

```mermaid
sequenceDiagram
actor M as مدیر
participant UI as پنل مدیریت
participant A as AuthService
participant C as CatalogService
participant DB as پایگاه داده
M->>UI: درس، گروه، استاد و زمان
UI->>A: authorize(ADMIN)
alt مجاز
 A-->>UI: تأیید
 UI->>C: saveOffering()
 C->>DB: ذخیره
 C-->>UI: نتیجه
else غیرمجاز
 A-->>UI: رد دسترسی
end
```

## AD-01 بررسی شرایط اخذ درس

```mermaid
flowchart TD
S((شروع)) --> A{"در نیمسال جاری ارائه شده؟"}
A -- خیر --> R6["رد: BR-6"]
A -- بله --> B{"قبلاً پاس شده و اخذ مجدد مجاز نیست؟"}
B -- بله --> R5["رد: BR-5"]
B -- خیر --> C{"پیش‌نیازها گذرانده شده؟"}
C -- خیر --> R1["رد: BR-1"]
C -- بله --> D{"هم‌نیاز پاس شده یا در همین برنامه است؟"}
D -- خیر --> R2["رد: BR-2"]
D -- بله --> OK["درس قابل اخذ است"]
R6 & R5 & R1 & R2 & OK --> E((پایان))
```

## AD-02 تولید برنامه

```mermaid
flowchart TD
S((شروع)) --> A["خواندن سوابق و دروس ارائه‌شده"] --> B["تعیین دروس قابل اخذ"]
B --> C{"ترکیب دیگری مانده و مهلت تمام نشده؟"}
C -- بله --> D["انتخاب ترکیب درس و گروه"] --> V{"بدون تداخل، زیر سقف واحد و هم‌نیازها کامل؟"}
V -- بله --> Y["افزودن به برنامه‌های معتبر"] --> C
V -- خیر --> N["ثبت علت رد"] --> C
C -- خیر --> H{"برنامهٔ معتبر هست؟"}
H -- بله --> L["مرتب‌سازی و نمایش برنامه‌ها"]
H -- خیر --> M["نمایش علت"]
L & M --> E((پایان))
```

## SM-01 برنامهٔ انتخاب واحد

```mermaid
stateDiagram-v2
state "پیشنهادشده" as P
state "در حال ویرایش" as E
state "ذخیره‌شده" as S
[*] --> P: تولید
P --> E: تغییر دستی
P --> S: ذخیره [معتبر]
E --> S: ذخیره [معتبر]
E --> E: ذخیره [نامعتبر]، نمایش خطا
S --> E: تغییر دوباره
S --> [*]: حذف
```

## SM-02 وضعیت درس برای دانشجو

```mermaid
stateDiagram-v2
state "باقی‌مانده" as R {
 state "مسدود" as B
 state "قابل اخذ" as E
 [*] --> B
 B --> E: پیش‌نیازها پاس شد
}
state "در برنامه" as P
state "گذرانده‌شده" as D
[*] --> R
E --> P: انتخاب
P --> E: حذف از برنامه
R --> D: ثبت نمرهٔ قبولی
```

## CO-01 اجزای سامانه

```mermaid
flowchart TD
UI["رابط وب فارسی"] --> API["API وب"]
subgraph L["منطق برنامه"]
 A["احراز هویت"]
 C["مدیریت دروس"]
 R["سوابق تحصیلی"]
 E["بررسی قواعد"]
 P["تولید و ذخیرهٔ برنامه"]
end
API --> A & C & R & P
P --> E & R
A & C & R & E & P --> D["لایهٔ دسترسی به داده"]
D --> DB[("پایگاه داده")]
```

## PK-01 بسته‌ها

```mermaid
flowchart TD
web -. HTTP .-> api
api -.-> service
service -.-> domain
service -.-> storage
storage -.-> domain
```

## DP-01 استقرار

```mermaid
flowchart LR
subgraph U["دستگاه کاربر"]
 B["مرورگر"]
end
subgraph SV["سرور"]
 W["رابط وب"]
 S["برنامهٔ سمت سرور"]
 DB[("پایگاه داده")]
end
B -- HTTPS --> W
B -- "HTTPS / API" --> S
S --> DB
```
