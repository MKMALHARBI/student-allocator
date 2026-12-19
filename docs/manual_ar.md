<div dir="rtl" lang="ar">

<h1>برنامج توزيع الطلاب على أماكن التدريب</h1>
<p><strong>دليل المستخدم</strong> · الإصدار 2.2.0 · نسخة ويندوز · <a href="manual_ar.pdf">PDF</a></p>
<p align="center"><img src="images/placements.svg" width="500" alt="برنامج توزيع الطلاب على أماكن التدريب"></p>

<a name="contents"></a>
<h2>المحتويات</h2>
<a href="#windows"><bdi dir="ltr">1</bdi> · تثبيت البرنامج وفتحه</a><br>
<a href="#workflow"><bdi dir="ltr">2</bdi> · البدء السريع</a><br>
<p><b>3 · مهام التشغيل</b></p>
<a href="#places_file"><bdi dir="ltr">3.1</bdi> · إعداد ملف الأماكن</a><br>
<a href="#students_file"><bdi dir="ltr">3.2</bdi> · إعداد ملف الطلاب</a><br>
<a href="#load"><bdi dir="ltr">3.3</bdi> · تحميل الملفات</a><br>
<a href="#columns"><bdi dir="ltr">3.4</bdi> · مطابقة الأعمدة غير المعروفة</a><br>
<a href="#student"><bdi dir="ltr">3.5</bdi> · تصحيح بيانات طالب</a><br>
<a href="#priority"><bdi dir="ltr">3.6</bdi> · تحديد مستوى أولوية الطالب</a><br>
<a href="#withdrawal"><bdi dir="ltr">3.7</bdi> · تسجيل انسحاب أو إلغاؤه</a><br>
<a href="#seats"><bdi dir="ltr">3.8</bdi> · مراجعة المقاعد وتعديل عددها</a><br>
<a href="#method"><bdi dir="ltr">3.9</bdi> · اختيار طريقة التوزيع وقاعدة الأولوية</a><br>
<a href="#ranking"><bdi dir="ltr">3.10</bdi> · ضبط الترتيب والقرعة</a><br>
<a href="#run"><bdi dir="ltr">3.11</bdi> · تنفيذ الجولة الأولى</a><br>
<a href="#results"><bdi dir="ltr">3.12</bdi> · مراجعة نتيجة طالب</a><br>
<a href="#confirm"><bdi dir="ltr">3.13</bdi> · اعتماد الجولة</a><br>
<a href="#late"><bdi dir="ltr">3.14</bdi> · توزيع الطلاب المتأخرين</a><br>
<a href="#move"><bdi dir="ltr">3.15</bdi> · نقل طالب إلى مقعد متاح</a><br>
<a href="#swap"><bdi dir="ltr">3.16</bdi> · تبادل المكان بين طالبين</a><br>
<a href="#hours"><bdi dir="ltr">3.17</bdi> · تحديد أيام التدريب وساعاته</a><br>
<a href="#shifts"><bdi dir="ltr">3.18</bdi> · تعديل الفترات وحفظ الجدول</a><br>
<a href="#timetable"><bdi dir="ltr">3.19</bdi> · قراءة جدول التدريب المطبوع</a><br>
<a href="#letters"><bdi dir="ltr">3.20</bdi> · تصدير النتائج وطباعة الخطابات</a><br>
<a href="#record"><bdi dir="ltr">3.21</bdi> · البحث عن تغيير</a><br>
<a href="#project"><bdi dir="ltr">3.22</bdi> · حفظ المشروع وإعادة فتحه</a><br>
<a href="#language"><bdi dir="ltr">3.23</bdi> · تغيير لغة الواجهة</a><br>
<a href="#methods"><bdi dir="ltr">4</bdi> · طرق التوزيع الثماني</a><br>
<a href="#file_errors"><bdi dir="ltr">5.1</bdi> · حل مشكلات الملفات</a><br>
<a href="#errors"><bdi dir="ltr">5.2</bdi> · حل مشكلات التوزيع</a><br>
<a href="#terms"><bdi dir="ltr">6</bdi> · المصطلحات</a><br>

<a name="windows"></a>
<h2><bdi dir="ltr">1</bdi> · تثبيت البرنامج وفتحه</h2>

<p><b>ويندوز 10 أو 11 · 64 بت</b><br>نزّل ملف <code dir="ltr">StudentAllocator.exe</code> من <a href="https://github.com/MKMALHARBI/student-allocator/releases/latest">أحدث إصدار</a>. لا يحتاج البرنامج إلى تثبيت.</p>

1. انقر مرتين على <code dir="ltr">StudentAllocator.exe</code> لفتح صفحة <strong>الملفات</strong>.
2. اختر <strong>تجربة ببيانات نموذجية</strong> لتحميل بيانات 80 طالباً وخمسة أماكن.
3. اختر <strong>جديد</strong> ثم <strong>عدم الحفظ</strong> إن طُلب منك حفظ البيانات النموذجية.

<p align="center"><img src="images/ar_windows.png" width="760" alt="تثبيت البرنامج وفتحه"></p>

<a href="#contents">المحتويات</a>

<a name="workflow"></a>
<h2><bdi dir="ltr">2</bdi> · البدء السريع</h2>

1. حمّل مصنف إكسل أو ملفي CSV في صفحة <strong>الملفات</strong>.
2. راجع الرغبات ومستويات الأولوية في صفحة <strong>الطلاب</strong>.
3. تحقّق من عدد المقاعد في صفحة <strong>الأماكن</strong>.
4. اختر طريقة التوزيع في صفحة <strong>الإعدادات</strong>.
5. في صفحة <strong>التوزيع</strong>، اختر <strong>تنفيذ التوزيع</strong> وراجع النتائج ثم اختر <strong>اعتماد الجولة 1</strong>.
6. حدّد التواريخ والأيام والفترات في <strong>جدول التدريب</strong> ثم احفظ الجدول.
7. صدّر الملفات من <strong>القوائم والخطابات</strong> ثم اختر <strong>حفظ</strong> لحفظ المشروع.

<p align="center"><img src="images/ar_workflow.png" width="760" alt="البدء السريع"></p>

<a href="#contents">المحتويات</a>

<h2>3 · مهام التشغيل</h2>

<a name="places_file"></a>
<h3><bdi dir="ltr">3.1</bdi> · إعداد ملف الأماكن</h3>

1. اختر <strong>حفظ النماذج</strong> في صفحة <strong>الملفات</strong> وحدّد مجلداً.
2. استبدل صفوف المثال في ورقة <code dir="ltr">places</code> واكتب اسماً فريداً في عمود <code dir="ltr">place</code> لكل صف.
3. أدخل عدد المقاعد لكل مكان رقماً صحيحاً في <code dir="ltr">seats</code> ثم احفظ الملف.

<p align="center"><img src="images/ar_places_file.png" width="760" alt="إعداد ملف الأماكن"></p>
<p><b>مصنف واحد · <code dir="ltr">allocation_template.xlsx</code></b><br>استخدم ورقتي <code dir="ltr">places</code> و<code dir="ltr">students</code> أو املأ ملفي <code dir="ltr">places_template.csv</code> و<code dir="ltr">students_template.csv</code> كلّاً على حدة.</p>

<a href="#contents">المحتويات</a>

<a name="students_file"></a>
<h3><bdi dir="ltr">3.2</bdi> · إعداد ملف الطلاب</h3>

1. استبدل صفوف المثال في ورقة <code dir="ltr">students</code> وأدخل رقماً فريداً لكل طالب في <code dir="ltr">student_id</code>.
2. اكتب المعدل التراكمي لكل طالب في <code dir="ltr">gpa</code>.
3. انسخ أسماء الأماكن حسب ترتيب الرغبات بدءاً من <code dir="ltr">choice_1</code>.
4. للأولوية، أدخل إحدى رغبات الطالب في <code dir="ltr">priority_place</code> والسبب في <code dir="ltr">priority_reason</code>.
5. أضف أي أعمدة رقمية إضافية للترتيب ثم احفظ الملف.

<p align="center"><img src="images/ar_students_file.png" width="760" alt="إعداد ملف الطلاب"></p>
<p><b><strong>تنسيق الملفات</strong></b><br>أبقِ عناوين الأعمدة واترك خانات الرغبات غير المستخدمة فارغة.</p>

<a href="#contents">المحتويات</a>

<a name="load"></a>
<h3><bdi dir="ltr">3.3</bdi> · تحميل الملفات</h3>

1. اختر <strong>ملف الطلاب</strong> وافتح المصنف أو ملف الطلاب.
2. اختر <strong>ملف الأماكن</strong> إذا كانت الأماكن في ملف مستقل.
3. راجع الرسائل في قسم <strong>فحص الملفات</strong>.
4. طابق أعداد الطلاب والأماكن والمقاعد مع ملفاتك.

<p align="center"><img src="images/ar_load.png" width="760" alt="تحميل الملفات"></p>
<p><b><code dir="ltr">.xlsx</code> · <code dir="ltr">.xlsm</code> · <code dir="ltr">.csv</code></b><br>يحمّل المشروع الجديد الملفات السليمة تلقائياً ويقرأ ورقة <code dir="ltr">places</code> من المصنف نفسه.</p>

<a href="#contents">المحتويات</a>

<a name="columns"></a>
<h3><bdi dir="ltr">3.4</bdi> · مطابقة الأعمدة غير المعروفة</h3>

1. اختر ورقة الطلاب من قائمة <strong>الورقة</strong>.
2. طابق حقلي <strong>رقم الطالب</strong> و<strong>المعدل التراكمي</strong> مع عناوين الأعمدة.
3. حدّد أعمدة الرغبات فقط ضمن <strong>أعمدة الرغبات بالترتيب</strong>.
4. رتّب الرغبات باستخدام <strong>إلى أعلى</strong> أو <strong>إلى أسفل</strong> لتظهر الرغبة الأولى في الأعلى.
5. اختر <strong>استخدام هذه الأعمدة</strong>.

<p align="center"><img src="images/ar_columns.png" width="760" alt="مطابقة الأعمدة غير المعروفة"></p>
<p><b><strong>مطابقة أعمدة الطلاب</strong> · <strong>مطابقة أعمدة الأماكن</strong></b><br>إذا لم تفتح نافذة المطابقة تلقائياً، اختر زر المطابقة المناسب تحت <strong>فحص الملفات</strong>.</p>

<a href="#contents">المحتويات</a>

<a name="student"></a>
<h3><bdi dir="ltr">3.5</bdi> · تصحيح بيانات طالب</h3>

1. ابحث بالرقم أو الاسم في صفحة <strong>الطلاب</strong>.
2. انقر مرتين على صف الطالب.
3. صحّح حقل <strong>الاسم</strong> أو <strong>المعدل</strong>.
4. حدّد رغبة وغيّر ترتيبها باستخدام <strong>إلى أعلى</strong> أو <strong>إلى أسفل</strong>.
5. اختر <strong>حفظ</strong>.

<p align="center"><img src="images/ar_student.png" width="760" alt="تصحيح بيانات طالب"></p>
<p><b><strong>إضافة طالب</strong></b><br>لإضافة طالب، أدخل رقماً فريداً ومعدلاً ثم حدّد كل مكان واضغط على <strong>إضافة</strong>.</p>

<a href="#contents">المحتويات</a>

<a name="priority"></a>
<h3><bdi dir="ltr">3.6</bdi> · تحديد مستوى أولوية الطالب</h3>

1. في نافذة <strong>تعديل بيانات الطالب</strong>، فعّل خيار <strong>لهذا الطالب أولوية</strong>.
2. اختر إحدى رغبات الطالب في حقل <strong>مكان الأولوية</strong>.
3. اكتب الحاجة في حقل <strong>السبب</strong>.
4. حدّد <strong>المستوى</strong> من 2 إلى 9، وأعلاها 9.
5. أدخل مرجع المستند إن وجد في حقل <strong>ملاحظة</strong>.
6. اختر <strong>حفظ</strong>.

<p align="center"><img src="images/ar_priority.png" width="760" alt="تحديد مستوى أولوية الطالب"></p>
<p><b><strong>الأولوية</strong></b><br>امنح الأولوية لحاجة، مثل وجود إعاقة أو عدم توفّر وسيلة نقل.</p>

<a href="#contents">المحتويات</a>

<a name="withdrawal"></a>
<h3><bdi dir="ltr">3.7</bdi> · تسجيل انسحاب أو إلغاؤه</h3>

1. حدّد الطالب في صفحة <strong>الطلاب</strong>.
2. اضغط على <strong>تسجيل انسحاب</strong>.
3. أدخل السبب إن وُجد.
4. اختر <strong>موافق</strong> لتسجيل الانسحاب.
5. لإلغاء الانسحاب، اختر <strong>المنسحبون</strong> ثم حدّد الطالب.
6. اضغط على <strong>إلغاء الانسحاب</strong>.

<p align="center"><img src="images/ar_withdrawal.png" width="760" alt="تسجيل انسحاب أو إلغاؤه"></p>

<a href="#contents">المحتويات</a>

<a name="seats"></a>
<h3><bdi dir="ltr">3.8</bdi> · مراجعة المقاعد وتعديل عددها</h3>

1. قارن مجموع المقاعد بعدد الطلاب في صفحة <strong>الأماكن</strong>.
2. انقر مرتين على صف المكان.
3. أدخل العدد الجديد في حقل <strong>المقاعد</strong>.
4. اختر <strong>حفظ</strong>.

<p align="center"><img src="images/ar_seats.png" width="760" alt="مراجعة المقاعد وتعديل عددها"></p>
<p><b><strong>إضافة مكان</strong></b><br>لإضافة مكان، أدخل اسمه وعدد مقاعده ثم اختر <strong>حفظ</strong>.</p>

<a href="#contents">المحتويات</a>

<a name="method"></a>
<h3><bdi dir="ltr">3.9</bdi> · اختيار طريقة التوزيع وقاعدة الأولوية</h3>

1. في صفحة <strong>الإعدادات</strong>، اختر من قائمة <strong>طريقة التوزيع</strong>.
2. اختر <strong>الأولوية تتقدم دائماً</strong> لترتيب الطلاب حسب مستوى الأولوية قبل المعدل.
3. لنظام النقاط، اختر <strong>الأولوية تضيف نقاطاً إلى المعدل</strong> بدلاً من ذلك.
4. حدّد <strong>نقاط المعدل لكل مستوى</strong> إذا اخترت نظام النقاط.

<p align="center"><img src="images/ar_method.png" width="760" alt="اختيار طريقة التوزيع وقاعدة الأولوية"></p>
<p><b><strong>الأولوية</strong></b><br>تُطبّق الأولوية في طرق <strong>القبول المؤجل</strong> و<strong>المطابقة فائقة الاستقرار</strong> و<strong>آلية بوسطن</strong> فقط.</p>

<a href="#contents">المحتويات</a>

<a name="ranking"></a>
<h3><bdi dir="ltr">3.10</bdi> · ضبط الترتيب والقرعة</h3>

1. اختر عموداً رقمياً إضافياً واضغط على <strong>إضافة معيار</strong> للفصل بين المتساوين في المعدل.
2. فعّل <strong>استخدام أول</strong> وحدّد عدد الرغبات للجولة الأولى عند الحاجة.
3. احتفظ بالقيمة نفسها في <strong>رقم القرعة</strong> لتكرار القرعة على البيانات نفسها.
4. اختر <strong>مقارنة الطرق</strong> لمعاينة نتائج الطرق الأخرى.

<p align="center"><img src="images/ar_ranking.png" width="760" alt="ضبط الترتيب والقرعة"></p>
<p><b><strong>الإعدادات</strong></b><br>تشمل الجولات اللاحقة كل الرغبات التي تتوفر فيها مقاعد. الخيارات الرمادية لا تنطبق على الطريقة المختارة.</p>

<a href="#contents">المحتويات</a>

<a name="run"></a>
<h3><bdi dir="ltr">3.11</bdi> · تنفيذ الجولة الأولى</h3>

1. تحقّق من الطريقة بجانب عنوان <strong>التوزيع</strong>.
2. راجع أعداد الطلاب والأماكن والمقاعد.
3. اختر <strong>تنفيذ التوزيع</strong>.
4. قارن العدد في <strong>حصلوا على مكان</strong> بإجمالي عدد الطلاب.

<p align="center"><img src="images/ar_run.png" width="760" alt="تنفيذ الجولة الأولى"></p>
<p><b><strong>الرغبة الأولى</strong></b><br>في المثال، حصل الطلاب الثمانون على أماكن وحقّق 66 منهم رغبتهم الأولى.</p>

<a href="#contents">المحتويات</a>

<a name="results"></a>
<h3><bdi dir="ltr">3.12</bdi> · مراجعة نتيجة طالب</h3>

1. ابحث برقم الطالب تحت عنوان <strong>سبب هذه النتيجة</strong>.
2. حدّد الصف وراجع <strong>المكان</strong> و<strong>الرغبة</strong>.
3. اقرأ سبب حصول الطالب على هذه النتيجة.
4. اختر <strong>خطاب (PDF)</strong> لحفظ خطاب هذا الطالب عند الحاجة.

<p align="center"><img src="images/ar_results.png" width="760" alt="مراجعة نتيجة طالب"></p>
<p><b><strong>بلا مكان</strong></b><br>امسح نص البحث واختر هذا المرشّح لعرض الطلاب المنتظرين.</p>

<a href="#contents">المحتويات</a>

<a name="confirm"></a>
<h3><bdi dir="ltr">3.13</bdi> · اعتماد الجولة</h3>

1. تأكّد من جاهزية الجولة بعد أي تصحيحات.
2. اختر <strong>اعتماد الجولة 1</strong> بعد مراجعة النتائج النهائية.
3. اختر <strong>نعم</strong> لتثبيت هذه الأماكن في الجولات اللاحقة.

<p align="center"><img src="images/ar_confirm.png" width="760" alt="اعتماد الجولة"></p>
<p><b><strong>إعادة التنفيذ</strong> · <strong>إلغاء هذه الجولة</strong></b><br>قبل الاعتماد، أعد التنفيذ بعد أي تعديل أو ألغِ الجولة لإعادة طلابها إلى قائمة الانتظار.</p>

<a href="#contents">المحتويات</a>

<a name="late"></a>
<h3><bdi dir="ltr">3.14</bdi> · توزيع الطلاب المتأخرين</h3>

1. بعد الاعتماد، حمّل بيانات المتأخرين من خلال <strong>ملف الطلاب</strong>.
2. تحقّق من عدد الطلاب في الملف الجديد.
3. اختر <strong>إضافة إلى الطلاب الحاليين</strong>.
4. افتح صفحة <strong>التوزيع</strong> وراجع عدد المنتظرين والمقاعد المتاحة.
5. اضغط على زر الجولة التالية، وهو <strong>توزيع الطلاب المنتظرين (1) في الجولة 2</strong> في المثال.

<p align="center"><img src="images/ar_late.png" width="760" alt="توزيع الطلاب المتأخرين"></p>
<p><b><strong>التوزيع</strong></b><br>راجع الجولة الجديدة واعتمدها. تظل الأماكن المعتمدة سابقاً ثابتة.</p>

<a href="#contents">المحتويات</a>

<a name="move"></a>
<h3><bdi dir="ltr">3.15</bdi> · نقل طالب إلى مقعد متاح</h3>

1. حدّد الطالب في صفحة <strong>التوزيع</strong> واختر <strong>تغيير المكان…</strong> بعد الاعتماد.
2. اختر <strong>النقل إلى مقعد متاح</strong>.
3. حدّد المكان الجديد في قائمة <strong>النقل إلى</strong>.
4. أدخل <strong>السبب</strong>.
5. راجع <strong>أثر هذا التغيير</strong>.
6. اختر <strong>تطبيق التغيير</strong>.

<p align="center"><img src="images/ar_move.png" width="760" alt="نقل طالب إلى مقعد متاح"></p>

<a href="#contents">المحتويات</a>

<a name="swap"></a>
<h3><bdi dir="ltr">3.16</bdi> · تبادل المكان بين طالبين</h3>

1. حدّد الطالب الأول واختر <strong>تغيير المكان…</strong> بعد الاعتماد.
2. اختر <strong>التبديل مع طالب آخر</strong>.
3. اختر طالباً في مكان آخر من قائمة <strong>التبديل مع</strong>.
4. أدخل <strong>السبب</strong>.
5. راجع المكانين الجديدين والتنبيهات في قسم <strong>أثر هذا التغيير</strong>.
6. اختر <strong>تطبيق التغيير</strong>.

<p align="center"><img src="images/ar_swap.png" width="760" alt="تبادل المكان بين طالبين"></p>

<a href="#contents">المحتويات</a>

<a name="hours"></a>
<h3><bdi dir="ltr">3.17</bdi> · تحديد أيام التدريب وساعاته</h3>

1. في <strong>جدول التدريب</strong>، أدخل تاريخي <strong>البداية</strong> و<strong>النهاية</strong>.
2. راجع القيمة المحسوبة في <strong>عدد الأسابيع</strong>.
3. أدخل عدد الطلاب الذين يستقبلهم كل مكان معاً في حقل <strong>في وقت واحد</strong>.
4. حدّد وقت البداية والنهاية في <strong>ساعات الدوام</strong>.
5. اختر <strong>يوم التدريب</strong> لكل مكان.
6. راجع أوقات الفترات أسفل كل صف.

<p align="center"><img src="images/ar_hours.png" width="760" alt="تحديد أيام التدريب وساعاته"></p>
<p><b><code dir="ltr">08:00–16:00</code></b><br>إذا قُسّم يوم تدريب مدته 8 ساعات في مكان واحد إلى فترتين، فمدة كل فترة 4 ساعات.</p>

<a href="#contents">المحتويات</a>

<a name="shifts"></a>
<h3><bdi dir="ltr">3.18</bdi> · تعديل الفترات وحفظ الجدول</h3>

1. اختر المكان في قسم <strong>الطلاب حسب الفترة</strong>.
2. غيّر وقت تدريب الطالب في عمود <strong>الفترة</strong> عند الحاجة.
3. استخدم <strong>إعادة التقسيم بالتساوي</strong> فقط لإعادة توزيع طلاب هذا المكان على الفترات.
4. اختر <strong>حفظ الجدول (Excel)</strong> للحصول على ورقة لكل مكان.
5. اختر <strong>حفظ الجدول (PDF)</strong> للحصول على صفحة قابلة للطباعة لكل مكان.

<p align="center"><img src="images/ar_shifts.png" width="760" alt="تعديل الفترات وحفظ الجدول"></p>

<a href="#contents">المحتويات</a>

<a name="timetable"></a>
<h3><bdi dir="ltr">3.19</bdi> · قراءة جدول التدريب المطبوع</h3>

1. ابحث عن الصفحة التي تحمل اسم المكان.
2. تحقّق من يوم التدريب وساعات الدوام فوق الجدول.
3. اقرأ رقم الفترة ووقت بدايتها ونهايتها.
4. ابحث عن رقم الطالب واسمه تحت فترته.
5. راجع عدد الأسابيع وتاريخي بدء التدريب وانتهائه أسفل الجدول.

<p align="center"><img src="images/ar_timetable.png" width="760" alt="قراءة جدول التدريب المطبوع"></p>

<a href="#contents">المحتويات</a>

<a name="letters"></a>
<h3><bdi dir="ltr">3.20</bdi> · تصدير النتائج وطباعة الخطابات</h3>

1. اختر <strong>حفظ ملف Excel</strong> للحصول على النتائج الكاملة.
2. اختر <strong>حفظ القوائم</strong> لحفظ ملف PDF مرتّب حسب المكان.
3. اختر <strong>حفظ الخطابات</strong> واحفظ ملف PDF الذي يضم خطاباً لكل طالب.
4. اختر <strong>فتح الملف</strong> واضغط على <code dir="ltr">Ctrl+P</code> في قارئ ملفات PDF للطباعة.

<p align="center"><img src="images/ar_letters.png" width="760" alt="تصدير النتائج وطباعة الخطابات"></p>
<p><b><strong>خطاب (PDF)</strong></b><br>لطباعة خطاب واحد، حدّد الطالب في قسم <strong>سبب هذه النتيجة</strong> في صفحة <strong>التوزيع</strong>.</p>

<a href="#contents">المحتويات</a>

<a name="record"></a>
<h3><bdi dir="ltr">3.21</bdi> · البحث عن تغيير</h3>

1. افتح <strong>سجل التغييرات</strong>.
2. أدخل اسم المكان أو رقم الطالب في مربع البحث.
3. راجع <strong>الوقت</strong> و<strong>التغيير</strong> لتحديد السجل المطلوب.
4. اقرأ <strong>التفاصيل</strong> و<strong>السبب</strong> إن وُجد.

<p align="center"><img src="images/ar_record.png" width="760" alt="البحث عن تغيير"></p>
<p><b><code dir="ltr">Hospital A</code></b><br>يعرض المثال تغيير يوم التدريب إلى الاثنين وتحديد عدد الطلاب بعشرة في الوقت نفسه.</p>

<a href="#contents">المحتويات</a>

<a name="project"></a>
<h3><bdi dir="ltr">3.22</bdi> · حفظ المشروع وإعادة فتحه</h3>

1. اختر <strong>حفظ</strong> وحدّد اسم الملف ومجلده في المرة الأولى.
2. تحقّق من اسم ملف <code dir="ltr">.allocation</code> فوق الأزرار.
3. اختر <strong>فتح</strong> وحدّد الملف المحفوظ لمتابعة العمل.

<p align="center"><img src="images/ar_project.png" width="420" alt="حفظ المشروع وإعادة فتحه"></p>
<p><b><code dir="ltr">Ctrl+Shift+S</code></b><br>احفظ نسخة مستقلة قبل تعديل المشروع.</p>

<a href="#contents">المحتويات</a>

<a name="language"></a>
<h3><bdi dir="ltr">3.23</bdi> · تغيير لغة الواجهة</h3>

1. اختر <strong>إعدادات البرنامج</strong> أسفل الشريط الجانبي.
2. اختر اللغة المطلوبة من قائمة <strong>اللغة</strong>.
3. اختر <strong>حفظ</strong> لتغيير لغة الواجهة.

<p align="center"><img src="images/ar_language.png" width="760" alt="تغيير لغة الواجهة"></p>
<p><b><strong>حجم ورق PDF</strong></b><br>اختر <code dir="ltr">A4</code> أو <strong>Letter</strong> هنا قبل تصدير ملفات PDF.</p>

<a href="#contents">المحتويات</a>

<a name="methods"></a>
<h2><bdi dir="ltr">4</bdi> · طرق التوزيع الثماني</h2>

<table dir="rtl">
<tr><th align="right">الطريقة</th><th align="right">نتيجة الطالب</th></tr>
<tr><td align="right"><strong>القبول المؤجل</strong></td><td align="right">يحتفظ كل مكان بالأعلى ترتيباً مع تقدّم الطلاب حسب رغباتهم.</td></tr>
<tr><td align="right"><strong>المطابقة فائقة الاستقرار</strong></td><td align="right">لا قرعة عند التعادل وقد يتعذّر التوزيع.</td></tr>
<tr><td align="right"><strong>آلية بوسطن</strong></td><td align="right">تُحسم المقاعد للرغبات الأولى قبل الرغبات الثانية.</td></tr>
<tr><td align="right"><strong>ترتيب المعدل</strong></td><td align="right">يختار أصحاب المعدلات الأعلى أولاً من المقاعد المتاحة.</td></tr>
<tr><td align="right"><strong>الاختيار التسلسلي بالقرعة</strong></td><td align="right">ينال الطالب أعلى رغبة متاحة عند حلول دوره في القرعة.</td></tr>
<tr><td align="right"><strong>التوزيع التسلسلي الاحتمالي</strong></td><td align="right">يتقاسم الطلاب فرص القبول ثم تحسم القرعة المقاعد.</td></tr>
<tr><td align="right"><strong>الطريقة الهنغارية بتكاليف ماكلين</strong></td><td align="right">تفضّل الرغبات الأعلى وقد تضع طالباً خارج رغباته.</td></tr>
<tr><td align="right"><strong>المطابقة القصوى حسب الرتبة</strong></td><td align="right">تحقّق أكبر عدد من الرغبات الأولى ثم الثانية وهكذا.</td></tr>
</table>

<a href="#contents">المحتويات</a>

<a name="file_errors"></a>
<h2><bdi dir="ltr">5.1</bdi> · حل مشكلات الملفات</h2>

<table dir="rtl">
<tr><th align="right">الرسالة</th><th align="right">السبب</th><th align="right">الحل</th></tr>
<tr><td align="right">لم يُعثر على أعمدة رقم الطالب أو المعدل أو الرغبات. طابق الأعمدة.</td><td align="right">عناوين غير معروفة.</td><td align="right">اختر <strong>مطابقة أعمدة الطلاب</strong> وحدّد الأعمدة المطلوبة.</td></tr>
<tr><td align="right">لم يُعثر على عمود اسم المكان أو عدد المقاعد. طابق الأعمدة.</td><td align="right">عنوان مطلوب مفقود.</td><td align="right">اختر <strong>مطابقة أعمدة الأماكن</strong> وحدّد العمودين.</td></tr>
<tr><td align="right">الطلاب، الصف 3: الرقم «S001» مكرر، وقد ورد في الصف 2.</td><td align="right">صفّان يحملان الرقم نفسه.</td><td align="right">صحّح رقم الصف الثالث أو احذف الصف المكرّر.</td></tr>
<tr><td align="right">الطلاب، الصف 3 (الرقم S001)، العمود choice_1: «Hospital X» غير موجود في جدول الأماكن.</td><td align="right">اسم الرغبة لا يطابق أي مكان.</td><td align="right">انسخ الاسم من <code dir="ltr">place</code> أو أضف المكان المفقود.</td></tr>
<tr><td align="right">الطلاب، الصف 3 (الرقم S001): لا توجد رغبات.</td><td align="right">خانات الرغبات فارغة.</td><td align="right">أدخل الرغبات بالترتيب أو أضفها لاحقاً.</td></tr>
<tr><td align="right">الأماكن، الصف 3: يجب أن يكون عدد مقاعد «Hospital A» عدداً صحيحاً من 0 إلى 100000، والقيمة الموجودة «2.5».</td><td align="right">عدد المقاعد كسري.</td><td align="right">أدخل عدداً صحيحاً وأعد تحميل الملف.</td></tr>
<tr><td align="right">تعذّر حفظ الملف: الملف مفتوح في برنامج آخر أو الكتابة في المجلد غير مسموح بها.</td><td align="right">الملف قيد الاستخدام أو المجلد محمي.</td><td align="right">أغلق الملف في البرنامج الآخر أو احفظ نسخة في مجلد آخر.</td></tr>
</table>

<a href="#contents">المحتويات</a>

<a name="errors"></a>
<h2><bdi dir="ltr">5.2</bdi> · حل مشكلات التوزيع</h2>

<table dir="rtl">
<tr><th align="right">الرسالة</th><th align="right">السبب</th><th align="right">الحل</th></tr>
<tr><td align="right">اختر مكان الأولوية.</td><td align="right">الأولوية مفعّلة دون مكان.</td><td align="right">اختر مكاناً من الرغبات أو ألغِ تحديد <strong>لهذا الطالب أولوية</strong>.</td></tr>
<tr><td align="right">اكتب سبب الأولوية.</td><td align="right">سبب الأولوية فارغ.</td><td align="right">أدخل <strong>السبب</strong> قبل الحفظ.</td></tr>
<tr><td align="right">لا يوجد توزيع فائق الاستقرار لهؤلاء الطلاب بهذه المقاعد. اختر طريقة أخرى.</td><td align="right">تعذّر حسم التعادل.</td><td align="right">جرّب <strong>القبول المؤجل</strong> في صفحة <strong>الإعدادات</strong>.</td></tr>
<tr><td align="right">تغيّرت البيانات أو الإعدادات. أعد التنفيذ قبل الاعتماد.</td><td align="right">عُدّلت البيانات بعد التنفيذ.</td><td align="right">اختر <strong>إعادة التنفيذ</strong> وراجع الأماكن.</td></tr>
<tr><td align="right">اكتب سبب هذا التغيير.</td><td align="right">لم يُسجّل سبب النقل أو التبديل.</td><td align="right">أدخل <strong>السبب</strong> قبل تطبيق التغيير.</td></tr>
<tr><td align="right">اختر يوم التدريب لمكان واحد على الأقل.</td><td align="right">لم يُحدّد يوم لأي مكان.</td><td align="right">اختر يوماً لكل مكان يضم طلاباً.</td></tr>
<tr><td align="right">نهاية ساعات الدوام في Hospital A تسبق بدايتها.</td><td align="right">وقت الانتهاء مبكّر.</td><td align="right">حدّد وقت انتهاء بعد البداية في اليوم نفسه.</td></tr>
<tr><td align="right">تاريخ نهاية مدة التدريب يسبق تاريخ بدايتها.</td><td align="right">التاريخان معكوسان.</td><td align="right">صحّح تاريخي <strong>البداية</strong> و<strong>النهاية</strong>.</td></tr>
</table>

<a href="#contents">المحتويات</a>

<a name="terms"></a>
<h2><bdi dir="ltr">6</bdi> · المصطلحات</h2>

<table dir="rtl">
<tr><th align="right">المصطلح</th><th align="right">المعنى</th></tr>
<tr><td align="right">رقم الطالب</td><td align="right">رقم أو رمز يميّز طالباً واحداً.</td></tr>
<tr><td align="right">المعدل</td><td align="right">المعدل التراكمي المستخدم في ترتيب الطلاب.</td></tr>
<tr><td align="right">المكان</td><td align="right">جهة تدريب أو مشروع يستقبل الطلاب.</td></tr>
<tr><td align="right">المقعد</td><td align="right">مكان مخصّص لطالب واحد في جهة التدريب.</td></tr>
<tr><td align="right">الرغبة</td><td align="right">مكان ضمن قائمة الطالب المرتّبة حسب تفضيله.</td></tr>
<tr><td align="right">الأولوية</td><td align="right">تقديم طالب لحاجة تخصّه في مكان محدّد.</td></tr>
<tr><td align="right">مستوى الأولوية</td><td align="right">درجة الأولوية من 2 إلى 9.</td></tr>
<tr><td align="right">رقم القرعة</td><td align="right">رقم يتيح تكرار القرعة على البيانات نفسها.</td></tr>
<tr><td align="right">الجولة</td><td align="right">عملية توزيع للطلاب المنتظرين على المقاعد المتاحة.</td></tr>
<tr><td align="right">الاعتماد</td><td align="right">تثبيت أماكن طلاب الجولة في الجولات اللاحقة.</td></tr>
<tr><td align="right">الفترة</td><td align="right">جزء من ساعات يوم التدريب الواحد في مكان محدّد.</td></tr>
<tr><td align="right">المشروع</td><td align="right">ملف <code dir="ltr">.allocation</code> يحفظ البيانات والجولات والجدول والتغييرات.</td></tr>
</table>

<a href="#contents">المحتويات</a>

</div>
