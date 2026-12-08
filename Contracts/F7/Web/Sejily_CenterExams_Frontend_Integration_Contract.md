**Sejily – Center Exams API**  
**Frontend Integration Contract**

Based on the supplied final CenterExamsController code

# 1\. Overview

هذا المستند مرجع لفريق Frontend للتكامل مع Endpoints الخاصة بإرسال الفحوصات، تأكيد الإرسال، إلغاء المسودة، عرض سجل الطبيب، عرض تفاصيل الإرسال، وفتح ملفات PDF.

Base route: /api/center-exams

جميع الـ Endpoints تتطلب Authentication بسبب \[Authorize\] على مستوى Controller. يتم تحديد الطبيب من ClaimTypes.NameIdentifier داخل JWT.

# 2\. Authentication and headers

Authorization: Bearer \<JWT\_ACCESS\_TOKEN\>  
Accept: application/json

في طلب إنشاء الفحص استخدم multipart/form-data واترك HTTP client يضيف multipart boundary تلقائيًا. لا تضبط Content-Type يدويًا مع boundary ناقص.

التواريخ يفضل إرسالها بصيغة ISO 8601، مثال: 2026-12-06 أو 2026-12-06T00:00:00.

# 3\. Endpoints summary

| Method | Actual route | Purpose |
| :---- | :---- | :---- |
| POST | /api/center-exams | إنشاء Draft ورفع من 1 إلى 5 ملفات PDF. |
| POST | /api/center-exams/{submissionId}/confirm | تأكيد المسودة وتحويل الملفات إلى Pending وإغلاق Access. |
| POST | /api/center-exams/{submissionId}/cancel | إلغاء Draft وحذف الملفات المخزنة. |
| GET | /api/center-exams/MyExamSubmissions | عرض كل عمليات الإرسال Submitted الخاصة بالطبيب الحالي. |
| GET | /api/center-exams/Details{submissionId} | عرض تفاصيل عملية إرسال واحدة والملفات للـ Popup. |
| GET | /api/center-exams/{submissionId}/files/{fileId} | فتح/تحميل ملف PDF بشكل محمي. |

## تنبيه مهم بخصوص Route التفاصيل

الـ Attribute الحالي هو \[HttpGet("Details{submissionId:int}")\]. لذلك الرابط الفعلي مثال: /api/center-exams/Details15 وليس /api/center-exams/Details/15. الأفضل تغييره إلى \[HttpGet("Details/{submissionId:int}")\] ثم يستدعي Frontend /api/center-exams/Details/15. حتى يتم التعديل، استخدم المسار الفعلي الحالي.

تنبيه: الـ GET الخاص بالسجل ليس /api/center-exams؛ الـ Attribute الفعلي هو \[HttpGet("MyExamSubmissions")\].

# 4\. Create exam submission

POST /api/center-exams

Content-Type: multipart/form-data

ينشئ Submission بحالة Draft. لا يظهر في سجل الطبيب إلا بعد نجاح Confirm.

## Form fields

| Field | Type | Required | Description |
| :---- | :---- | :---- | :---- |
| NationalId | string | Yes | الرقم القومي للمريض (متوقع 14 رقمًا حسب DTO validation). |
| WorkplaceId | integer | Yes | معرّف جهة العمل المختارة. |
| Files\[i\].File | PDF file | Yes | ملف PDF لكل عنصر. |
| Files\[i\].ExamName | string | Yes | اسم الفحص الخاص بهذا الملف. |
| Files\[i\].ProcedureDate | date/time | Yes | تاريخ إجراء الفحص. |
| Files\[i\].BodyPart | string | Optional | الجزء من الجسم، ويستخدم أساسًا للأشعة. يجب تركه فارغًا للتحاليل. |

كل ملف وبياناته داخل نفس العنصر في القائمة Files. مثال multipart field names:

NationalId \= 29000000000000  
WorkplaceId \= 12  
Files\[0\].File \= \<chest.pdf\>  
Files\[0\].ExamName \= Chest X-Ray  
Files\[0\].ProcedureDate \= 2026-12-06  
Files\[0\].BodyPart \= Chest  
Files\[1\].File \= \<cbc.pdf\>  
Files\[1\].ExamName \= CBC  
Files\[1\].ProcedureDate \= 2026-12-05  
Files\[1\].BodyPart \= 

## Validation enforced by backend

| Rule | Constraint |
| :---- | :---- |
| File count | من 1 إلى 5 ملفات. |
| File type | PDF فقط، ويجب أن يكون الملف قابلًا للقراءة. |
| File size | حد أقصى 10 MB لكل ملف. |
| PDF pages | من صفحة واحدة إلى 20 صفحة. |
| ProcedureDate | لا يمكن أن يكون في المستقبل. |
| BodyPart | يرفض إذا كان ReportType Laboratory وكانت القيمة غير فارغة. |
| Doctor | يجب أن يكون الطبيب Verified. |
| Workplace | يجب أن تكون جهة العمل مرتبطة بالطبيب ونوعها RadiologyAndLaboratoryCenter. |
| Patient access | يجب أن يكون للطبيب Access نشط للمريض من جهة العمل المحددة. |
| ReportType | يحدده Backend من تخصص الطبيب، ولا يرسله Frontend. |

## Successful response – HTTP 200

{  
  "submissionId": 101,  
  "status": "Draft",  
  "patient": {  
    "maskedName": "M\*\*\* A\*\*\*\*",  
    "maskedNationalId": "\*\*\*\*\*\*\*\*\*\*1234"  
  },  
  "files": \[  
    {  
      "fileId": 501,  
      "examName": "Chest X-Ray",  
      "procedureDate": "2026-12-06T00:00:00",  
      "originalFileName": "chest.pdf",  
      "bodyPart": "Chest"  
    }  
  \]  
}

Frontend: احتفظ بـ submissionId. بعد عرض ملخص البيانات، استدعِ Confirm فقط عندما يضغط الطبيب تأكيد الإرسال.

# 5\. Confirm / submit Draft

POST /api/center-exams/{submissionId}/confirm

لا يحتاج Request Body.

يتحقق Backend من أن العملية موجودة وتخص الطبيب الحالي وحالتها Draft وبها من 1 إلى 5 ملفات، ثم يعيد التحقق من Access النشط. عند النجاح: يحول Submission إلى Submitted، ويحول VerificationStatus لكل ملف إلى Pending، ويضبط SentAt، ثم يغلق Access النشط بتعيين ClosedAt وClosedByUserId.

## Successful response – HTTP 200

{  
  "message": "Exam submission was submitted successfully.",  
  "submissionId": 101,  
  "status": "Submitted",  
  "submittedAt": "2026-12-07T00:30:00Z",  
  "closedAccesses": 1  
}

بعد النجاح حدّث سجل الطبيب. تظهر العملية في السجل وتكون الملفات في البداية Pending.

# 6\. Cancel Draft

POST /api/center-exams/{submissionId}/cancel

لا يحتاج Request Body. يسمح فقط بإلغاء Draft تخص الطبيب الحالي. يحذف Backend الملفات الفعلية ويحول Submission إلى Cancelled. لا يغلق Access. لا يمكن إلغاء Submission بعد أن تصبح Submitted.

{  
  "message": "Exam submission was cancelled successfully.",  
  "submissionId": 101,  
  "status": "Cancelled"  
}

# 7\. Get doctor exam history

GET /api/center-exams/MyExamSubmissions

لا يوجد Request Body أو Query Parameters. يرجع كل عمليات Submitted الخاصة بالطبيب الحالي فقط، مرتبة من الأحدث للأقدم حسب SubmittedAt ثم Id. لا توجد Pagination أو Filters. يتم استبعاد Draft وCancelled. حالة تحقق الملفات لا تؤثر على ظهور عملية الإرسال.

\[  
  {  
    "submissionId": 101,  
    "patientName": "M\*\*\* A\*\*\*\*",  
    "maskedNationalId": "\*\*\*\*\*\*\*\*\*\*1234",  
    "workplaceId": 12,  
    "workplaceName": "Al Hayah Medical Center",  
    "reportType": "Radiology",  
    "submittedAt": "2026-12-07T00:30:00Z"  
  }  
\]

كل عنصر يمثل صفًا في الجدول. الضغط على الصف لا يحتاج إلى تنقل. زر «عرض الملفات» فقط هو الذي يستدعي Details باستخدام submissionId ويفتح Popup.

# 8\. Get submission details for popup

Current actual route: GET /api/center-exams/Details{submissionId}

Example: GET /api/center-exams/Details101

يرجع التفاصيل فقط إذا كانت العملية Submitted وتخص الطبيب الحالي.

{  
  "submissionId": 101,  
  "patient": {  
    "name": "M\*\*\* A\*\*\*\*",  
    "maskedNationalId": "\*\*\*\*\*\*\*\*\*\*1234"  
  },  
  "workplace": {  
    "workplaceId": 12,  
    "name": "Al Hayah Medical Center"  
  },  
  "reportType": "Radiology",  
  "submittedAt": "2026-12-07T00:30:00Z",  
  "files": \[  
    {  
      "fileId": 501,  
      "examName": "Chest X-Ray",  
      "originalFileName": "chest.pdf",  
      "procedureDate": "2026-12-06T00:00:00",  
      "bodyPart": "Chest",  
      "verificationStatus": "Pending",  
      "verificationStatusArabic": "معلقة",  
      "sentAt": "2026-12-07T00:30:00Z",  
      "fileUrl": "https\://your-api-host/api/center-exams/101/files/501"  
    }  
  \]  
}

الـ files array هي محتوى الـ Popup. fileUrl رابط مطلق يولده Backend حسب الـ scheme والـ host الحاليين؛ الرابط في المثال توضيحي.

# 9\. View / download PDF

GET /api/center-exams/{submissionId}/files/{fileId}

Example: GET /api/center-exams/101/files/501

لا يحتاج Request Body. يتحقق Backend أن الملف تابع للعملية المحددة، وأن العملية تخص الطبيب الحالي وحالتها Submitted. الاستجابة الناجحة ليست JSON؛ هي application/pdf مع اسم الملف الأصلي في Content-Disposition، ويدعم endpoint HTTP range processing.

مهم للـ Frontend: يجب إرسال Bearer token عند تحميل/عرض الملف. فتح fileUrl مباشرة في تبويب جديد قد لا يعمل إذا لم يستطع المتصفح إضافة Authorization header تلقائيًا. استخدم PDF viewer أو Blob request يدعم Authorization.

# 10\. File verification statuses

| Enum | Arabic label | Meaning |
| :---- | :---- | :---- |
| Pending | معلقة | في انتظار تحقق المريض. |
| Verified | تم التحقق | المريض أكد أن الملف يخصه. |
| Rejected | لم تقبل | المريض أكد أن الملف لا يخصه. |
| Expired | منتهية الصلاحية | انتهت مهلة التحقق 48 ساعة دون قرار. |
| Draft | Draft | حالة داخلية قبل تأكيد الإرسال. |

Details endpoint يرجع verificationStatus وverificationStatusArabic. History endpoint لا يرجع حالات الملفات؛ يتم استدعاء Details عند فتح Popup. الـ Controller يعرض الحالة المخزنة في قاعدة البيانات ولا يحسب انتهاء 48 ساعة بنفسه؛ خدمة انتهاء الصلاحية في Backend هي المسؤولة عن تحويل الحالة إلى Expired.

# 11\. Common HTTP errors

| Status | Possible reason | Frontend handling |
| :---- | :---- | :---- |
| 400 | بيانات أو ملفات غير صالحة، عدد ملفات غير صحيح، PDF غير صالح، أو حالة Submission لا تسمح بالعملية. | اعرض message، ولو errors موجودة اعرض تفاصيلها. |
| 401 | JWT غير موجود/غير صالح أو تعذر قراءة هوية المستخدم. | اطلب تسجيل الدخول أو تجديد التوكن. |
| 403 | الطبيب غير موثق، أو لا يملك العملية، أو لا يملك Access/صلاحية جهة العمل. | اعرض رسالة صلاحيات مناسبة. |
| 404 | المريض أو جهة العمل أو العملية أو الملف غير موجود. | اعرض Not Found وحدّث البيانات عند الحاجة. |
| 500 | خطأ غير متوقع في الخادم أو قاعدة البيانات أو التخزين. | اعرض رسالة عامة ولا تعرض تفاصيل الاستثناء. |

غالبية رسائل الخطأ تكون بالشكل { "message": "..." }. إنشاء الفحص قد يرجع أيضًا errors array. بعض ردود 403 قد تكون بدون Body.

# 12\. Recommended frontend flow

1. الطبيب يحدد المريض وجهة العمل ويضيف ملفًا أو أكثر، مع بيانات كل ملف.  
2. Frontend يرسل POST /api/center-exams بصيغة multipart/form-data.  
3. Backend يرجع submissionId وحالة Draft.  
4. Frontend يعرض مراجعة/تأكيد للطبيب.  
5. عند التأكيد يرسل POST /api/center-exams/{submissionId}/confirm.  
6. بعد نجاح التأكيد يستدعي GET /api/center-exams/MyExamSubmissions لتحديث السجل.  
7. يعرض السجل اسم المريض المخفي والرقم القومي المخفي وجهة العمل ونوع التقرير وتاريخ الإرسال.  
8. زر «عرض الملفات» فقط يستدعي Details ويفتح Popup.  
9. الـ Popup يعرض بيانات العملية والملفات وحالة كل ملف. عند اختيار ملف، يتم تحميل PDF مع Bearer token.

# 13\. Items to align before integration

* يفضل تعديل Route التفاصيل من \[HttpGet("Details{submissionId:int}")\] إلى \[HttpGet("Details/{submissionId:int}")\]. عندها يصبح الرابط /api/center-exams/Details/101. لا تستخدم الشكل الجديد قبل تعديل Backend.  
* استخدم /MyExamSubmissions لسجل الطبيب؛ لا تستخدم /api/center-exams كمسار للسجل.  
* Create ينشئ Draft فقط. لا يظهر في السجل قبل نجاح Confirm.  
* لا توجد Filters أو Search أو Pagination أو Endpoint لجلب جهات العمل داخل هذا Controller.  
* History لا يرجع حالة كل ملف؛ Details يرجع حالات الملفات للـ Popup.  
* يجب أن يدعم PDF viewer إرسال Authorization header.  
* اعرض القيم المقنّعة التي يرجعها Backend كما هي، ولا تحاول استرجاع البيانات الأصلية من الواجهة.

**End of contract**