# **Contract مطوّر 3: معالجة الفحوصات والنتائج والشرح والإشعارات**

مسودة v0.1 للمراجعة، بتاريخ Dec 6, 2026\. مبنية على الـ SRS الحالي وعلى AI Backend Contract v0.2 (النسخة المعدّلة). الجمهور: مطوّر الـ Flutter (تطبيق المريض وولي الأمر). الأجزاء الخاصة بالويب مكتوب جنبها \[Web\].

## **0\. قواعد عامة**

* المسار الأساسي `/api`. الـ JSON بصيغة camelCase. الـ enums بتتبعت كنص. التواريخ بصيغة ISO 8601 بتوقيت UTC.  
* المصادقة: `Authorization: Bearer <JWT>`. endpoints المريض بتستخدم الـ policy اسمها `PatientOnly`. ولي الأمر لما يبدّل لحساب الوصي عليه (Account Switching) بيستخدم نفس الـ endpoints بالتوكن الجديد، ومفيش parameter إضافي.  
* شكل الخطأ: `{ "code": "SOME_CODE", "errors": ["رسالة"] }` (حقل `code` اختياري في أخطاء الـ validation).  
* قاعدة الـ 404: الملف مش موجود، أو بتاع مريض تاني، أو لسه ما اتحققش منه: كلهم بيرجعوا نفس الـ `404`.  
* Rate limiting (مقترح): `GET` بحد 60 طلب في الدقيقة لكل مستخدم، و`POST explain` بحد 5 في الدقيقة. لو اتعدّى الحد بيرجع `429`.  
* النص الخام من الـ OCR والـ JSON الخام من الـ AI عمرهم ما بيترجعوا من أي endpoint.  
* ملف الـ PDF الأصلي (العرض والتحميل) مسؤولية مطوّر 2، ومش في الـ contract ده.

## **1\. الـ Enums**

| الاسم | القيم |
| :---: | :---: |
| `processingStatus` | `Processing`، `Success`، `LowConfidence`، `Failed` (حالة «لم تبدأ» الداخلية بترجع كـ `Processing`) |
| `flag` | `Low`، `Normal`، `High`، `Undetermined` |
| `examType` | `Laboratory`، `Radiology` |
| `explanation.status` | `Generated`، `InsufficientData` |
| `explainButton.state` | `Disabled`، `Enabled`، `Generated` |
| `explainButton.reasonCode` | `PROCESSING`، `EXTRACTION_FAILED`، `LOW_CONFIDENCE`، `NO_RELIABLE_DATA`، `INSUFFICIENT_DATA` |

## 

## **2\. GET /api/exams/{examFileId}**

صفحة تفاصيل الفحص. متاحة بس لو الملف اتحقق منه («تخصني») وبتاع المريض النشط.

الرد `200` لتقرير تحاليل:

```json
{
  "examFileId": 41,
  "examType": "Laboratory",
  "examName": "CBC",
  "centerName": "ABC Laboratory",
  "procedureDate": "2026-09-20",
  "addedToRecordAt": "2026-12-06T10:15:00Z",
  "processing": {
    "status": "Success",
    "message": null
  },
  "labResults": [
    {
      "observationId": 501,
      "name": "Hemoglobin",
      "value": "10.2",
      "unit": "g/dL",
      "referenceRange": "12 - 16",
      "flag": "Low"
    }
  ],
  "radiology": null,
  "explanation": null,
  "explainButton": {
    "state": "Enabled",
    "reasonCode": null,
    "message": null
  }
}
```

لتقرير أشعة: `labResults` بتبقى `null`، و`radiology` بيبقى `{ "bodyPart": "Chest", "impression": "..." }`. نص الـ findings الأصلي مش بيترجع، بيُستخدم بس في توليد الشرح.

### **2.1 اللي بيظهر حسب حالة المعالجة**

| `processing.status` | `processing.message` | النتايج الظاهرة |
| :---: | :---: | :---: |
| `Processing` | «جاري تجهيز النتيجة» | مفيش |
| `Failed` | «تعذر استخراج النتيجة» | مفيش |
| `LowConfidence` | «دقة استخراج البيانات من الملف منخفضة، لا يمكن توليد شرح له.» | مفيش |
| `Success` | `null` | `labResults` أو `radiology` (الصفوف الموثوقة بس) |

* في كل الحالات الـ PDF بيفضل متاح (endpoint مطوّر 2).  
* صفوف التحاليل بترجع بس لو الـ AI علّمها `grounded = true`.  
* `value` نص جاهز للعرض: الرقم، أو النتيجة النصية زي `"Negative"`.  
* `referenceRange` هو المدى المرجعي زي ما هو مكتوب في التقرير، وممكن يكون `null`.  
* `flag` بتتحسب في خدمة الـ AI من المدى المكتوب في التقرير. `Undetermined` معناها مفيش مدى صالح للحساب.

### **2.2 الـ Polling (الـ Flutter)**

الـ OCR بيشتغل في الخلفية بعد ما المريض يضغط «تخصني»، ومفيش إشعار «نتيجة جاهزة». فطول ما `processing.status = Processing` التطبيق بينادي على نفس الـ endpoint كل 3 ثواني، وبعد أول دقيقة كل 15 ثانية، ويقف لما الحالة تتغير أو لما المستخدم يخرج من الشاشة.

## 

## **3\. زرار «اشرح لي النتيجة» والـ explanation**

الباك إند هو اللي بيحسب حالة الزرار، والـ Flutter بيعرضها بس.

| الموقف | `explainButton.state` | `reasonCode` | `message` | المعروض |
| :---: | :---: | :---: | :---: | :---: |
| قيد المعالجة | `Disabled` | `PROCESSING` | «جاري تجهيز النتيجة» | PDF |
| فشل الاستخراج | `Disabled` | `EXTRACTION_FAILED` | «تعذر استخراج النتيجة» | PDF |
| دقة منخفضة | `Disabled` | `LOW_CONFIDENCE` | «دقة استخراج البيانات من الملف منخفضة، لا يمكن توليد شرح له.» | PDF |
| ناجح ومفيش بيانات موثوقة | `Disabled` | `NO_RELIABLE_DATA` | «تعذر توليد الشرح لعدم كفاية البيانات، راجع ملف الـ PDF الأصلي.» | PDF |
| ناجح ولسه ما اتطلبش شرح | `Enabled` | `null` | `null` | النتايج \+ PDF |
| الـ AI رد «بيانات غير كافية» (نهائي) | `Disabled` | `INSUFFICIENT_DATA` | «تعذر توليد الشرح لعدم كفاية البيانات، راجع ملف الـ PDF الأصلي.» | النتايج \+ PDF |
| الشرح اتولّد | `Generated` | `null` | `null` | الشرح \+ النتايج \+ PDF |

العطل التقني أثناء التوليد مش بيتخزن. الزرار بيفضل `Enabled`، والرسالة بترجع من الـ POST اللي فشل (القسم 4).

شكل الـ `explanation` لما `status = Generated`:

```json
{
  "status": "Generated",
  "items": [ { "observationId": 501, "text": "..." } ],
  "overallSummary": "...",
  "disclaimer": "هذا الشرح للتوعية ولا يغني عن استشارة طبيبك",
  "generatedAt": "2026-12-06T10:20:00Z"
}
```

* في الأشعة `items` بتبقى فاضية، والشرح كله في `overallSummary`.  
* الـ Flutter لازم يعرض نص الـ `disclaimer` تحت الشرح دايمًا.  
* لما `status = InsufficientData` بيرجع حقل `status` بس، وتظهر رسالة الزرار من الجدول فوق.

## 

## **4\. POST /api/exams/{examFileId}/explain**

بيتنادى لما المريض يضغط «اشرح لي النتيجة». من غير body.

الرد `200` (الأجزاء اللي اتغيرت بنفس شكل الـ GET):

```json
{
  "examFileId": 41,
  "explanation": { "status": "Generated", "items": [], "overallSummary": "...", "disclaimer": "...", "generatedAt": "..." },
  "explainButton": { "state": "Generated", "reasonCode": null, "message": null }
}
```

| الحالة | النتيجة |
| ----- | ----- |
| الشرح متخزن من قبل | `200` بالشرح المتخزن، ومن غير استدعاء جديد للـ AI. |
| الـ AI رد «بيانات غير كافية» | `200` و`explanation.status = InsufficientData` والزرار `Disabled` بـ `INSUFFICIENT_DATA`. بيتخزن ونهائي. |
| الزرار مكانش `Enabled` (مثلًا النتيجة لسه ما جهزتش) | `409` و`code = EXPLAIN_NOT_AVAILABLE` مع الـ `reasonCode` الحالي. |
| طلب شرح تاني شغال دلوقتي لنفس الملف | `409` و`code = EXPLAIN_IN_PROGRESS`. الـ Flutter يتجاهله ويعمل تحديث بـ GET. |
| عطل تقني أو timeout | `503` و`code = EXPLAIN_TEMPORARILY_UNAVAILABLE` والرسالة «تعذر توليد الشرح حاليًا، حاول مرة أخرى.» مفيش حاجة بتتخزن والزرار بيفضل `Enabled`. |
| رد غير مفهوم من الـ AI (مثلًا JSON ناقص) | بيتعامل كعطل تقني: نفس الـ `503`. |

* الطلب ممكن ياخد لحد حوالي 60 ثانية. الـ Flutter يعرض loader ويستخدم client timeout مش أقل من 70 ثانية.  
* الشرح وصفي بس: مفيش تشخيص ولا نصايح علاج.

## **5\. الإشعارات (أنواع جديدة)**

مفيش endpoints جديدة. دي قيم `type` جديدة في قايمة الإشعارات الموجودة والـ push، بنفس شكل العنصر والـ pagination وإجراءات القراءة والمسح بتاعة باقي الإشعارات. مفيش إشعار «نتيجة جاهزة».

| النوع | المستلم | إمتى | العنوان | النص | بيفتح |
| ----- | :---: | :---: | :---: | :---: | :---: |
| `ExamFilesReceived` | المريض، أو ولي الأمر لو المريض تحت وصاية | بعد ما المركز يأكد الإرسال | ملفات فحص جديدة بانتظارك | وصلتك ملفات فحص من \[المركز\]، راجعها وتأكد إنها تخصك. | صفحة التحقق (بالـ `submissionId`) |
| `ExamFileRejected` Web | طبيب المركز اللي بعت الملف | المريض يضغط «لا تخصني» (إشعار لكل ملف) | رفض ملف فحص | رفض المريض \[اسم مقنّع\] ملف \[اسم الفحص\]. | سجل الإرسال (F7.1) |
| `ExamVerificationExpired` Web | طبيب المركز اللي بعت الملف | عدّت 48 ساعة من غير قرار (إشعار لكل ملف) | انتهت مهلة التحقق | انتهت مهلة التحقق دون رد المريض \[اسم مقنّع\] على ملف \[اسم الفحص\]. | سجل الإرسال (F7.1) |

حقول الـ data في الإشعار (للتنقل): `submissionId`، و`examFileId` (لأنواع طبيب المركز)، و`subjectPatientId` (في حالة ولي الأمر).

* لو المريض تحت وصاية، ولي الأمر هو اللي بيستلم `ExamFilesReceived` والنص بيذكر اسم الوصي عليه.  
* اسم المريض عند طبيب المركز مقنّع (الاسم الأول كامل \+ أول حرف من باقي الأسماء \+ `***`).  
* الضغط على `ExamFilesReceived` بعد مرور الـ 48 ساعة بيفتح الطلب بحالة «منتهي» ومن غير أزرار التحقق.  
* مفيش إشعار لو الإرسال فشل أو ما اتأكدش. ومفيش إشعار لما المريض يقبل.  
* الـ Push تنبيه بس، وصفحة الإشعارات هي المصدر الفعلي.

## 

## **6\. المعالجة في الخلفية (للعلم، الـ Flutter مش بيناديها)**

* بتبدأ بس لما الملف يتحقق منه، مش قبل كده.  
* الباك إند بيبعت ملف واحد لكل job، وبيعمل polling على خدمة الـ AI، وبيخزّن النتيجة كاملة.  
* أي فشل في المعالجة بيتعاد تلقائيًا لحد مرتين تانيين، بـ `request_id` جديد في كل مرة، وبعدها الحالة `Failed`.  
* لو الـ job اتفقد (الخدمة عملت restart): بيتعامل كفشل وبيتعاد بـ `request_id` جديد، وبيتحسب من المرتين.  
* لو الـ AI رد `200` بس الرد غير مفهوم: بيتعامل كفشل تقني، وفي الاستخراج بيتعاد.  
* كل حدث بيتسجل في الـ Audit Log: بداية المعالجة، ونتيجتها (الحالة ورقم المحاولة)، وطلب الشرح (ناجح / بيانات غير كافية / فشل).

