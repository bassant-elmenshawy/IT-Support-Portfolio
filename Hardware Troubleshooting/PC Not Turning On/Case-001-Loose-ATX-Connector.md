# Case 001: Desktop PC Not Turning On 
<!--case information , # معناها ان دا ااساسي-->
Category: Hardware Troubleshooting <!--هنا دي تصنيف المشكلة اي -->
Issue Type: No Power <!--نوع العطل اي بالضبط-->
Case Status: Resolved (Simulated Case Study)  <!--resolved--it solve in this report و بوضح انها حاله دراسيه مش حقيقيه -->
Difficulty: Beginner <!--مستوي صعوبه الحاله -->

## 1. Incident Description <!--## عنوان فرعي-->
<!--
Incident Description:
This section describes the problem reported by the user.
It explains what happened, what the user experienced, and why troubleshooting is required.
-->
A user reported that their desktop computer suddenly stopped turning on.
When pressing the power button, the computer showed no signs of power.
The user needed the computer to resume normal operation.
<!--المستخدم ابلغ علي ان الجهاز بتاعو توقف فجاه و لما يجي يضغط زر التشغيل مش بيدي اي اشاره ان في طاقه واصله له - في الجزء دا وصف للي المستخدم بيقولو-->
## 2. Reported Symptoms <!--هنا الاعراض الي ظهرت-->
- No power indicator on the desktop.
- No fan movement.
- No startup sound.
- Monitor displayed "No Signal".
<!--لمبه مؤشر الطاقه مش منوره و مفيش مراوح اشتغلت مفيش صوت لعميه تشغيل و مفيش صوره علي الشاشه-->
## 3. Initial Assessment
<!--هنا بعمل الفحوصات الاوليه عشان استبعد الاسباب البسيطه-->
### External Power Checks <!--فحص توصيلات الكابلات-->
- Confirmed that the power cable was properly connected to the desktop.
 <!--كابلات الكهرباء الي واصله الجهاز بمصدر الكهرباء-->
- Verified that the wall outlet was working. <!--الفيشه الي في الحيطه-->
- Checked that the PSU rear switch was set to ON.
- Inspected the power cable for visible physical damage. <!--تلف ظاهر في اي كابل-->
 
**Initial Findings:** <!--هنا بكتب نتائج الاختبارات الي عملتها-->
All external power connections appeared to be properly connected, and no visible damage was found on the power cable. <!--هنا التوصيلات كلها سليمه-->
**Next Action:** <!--هنا معناها الخطوه التاليه-->
Proceed with inspecting the internal power connections between the PSU and the motherboard.
<!--هنبدا نفحص التوصيلات الداخليه بين الباور و المازر-->
### Internal Power Connection Inspection
<!--فحص توصيلات الطاقه الداخليه-->
**Components Inspected:** <!--المكونات او التوصيلات الي فحصناها-->
- 24-pin ATX Power Connector.<!--موصل الطاقه الرئيسي للمازر-->
- 4/8-pin CPU Power Connector.<!--موصل الطاقه للcpu-->
**Inspection Finding:** <!--هنا بنوثق النتيجه الي ظهرت-->
The 24-pin ATX connector was not fully seated in the motherboard socket, and its locking clip was not properly engaged.
<!--المشبك مش واصل بشكل صحيح-->
No visible physical damage was found on the connector.
## 4. Corrective Action
<!--الاجرارات الي بتتنفذ لاصلاح المشكلة-->
**Action Taken:** 
1. Disconnected the power cable from the electrical outlet.<!--فصلنا كابل الكهربا-->
2. Ensured the computer was completely disconnected from external power.
3. Inspected the 24-pin ATX connector for visible damage.
4. Reseated the 24-pin ATX connector into the motherboard socket.<!--فكينا الموصل و اعدنا تركيبه-->
5. Confirmed that the locking clip was properly engaged.<!--تاكدنا ان مشبك التثبيت قفل في مكانو-->
## 5. Verification & Testing <!--بتاكد من نجاح الحل-->
**Verification Results:**
- The computer powered on successfully.
- The fans started spinning.
- The system completed POST successfully.
- The operating system booted normally.
**Final Result:** The reported issue was successfully resolved.
## 6. Root Cause Analysis <!--تحليل السبب الجذري-->
**Root Cause:**
The 24-pin ATX power connector was not fully seated in the motherboard socket.<!--الموصل لم يدخل بالكامل الي مكانه-->
This resulted in an improper main power connection between the PSU and the motherboard, preventing the computer from powering on normally.
Reseating the connector restored the power connection and resolved the issue.
## 7. Other Possible Causes 
- Faulty Power Supply Unit (PSU).
- Faulty motherboard.
- Loose CPU power connector.
- Faulty power button or front-panel connection.
<!--ممكن تكون نفس المشكله من اسباب اخري-->
## 8. Lessons Learned
<!--اي الي اتعلمتو من المشكلة دي-->
- Always check external power connections before inspecting internal components.<!--فحص الكهرباء الخارجيه-->
- A loose 24-pin ATX connector can cause a desktop PC to show no signs of power.
- Troubleshooting should follow a logical sequence based on inspection findings.
- Never consider a repair successful without verifying the system's normal operation.

<!--Incident Description
المستخدم أبلغ عن إيه؟
Reported Symptoms
إيه الأعراض اللي ظهرت؟
Initial Assessment
فحصنا إيه؟ وإيه النتائج؟
Corrective Action
نفذنا إيه لإصلاح المشكلة؟
Verification & Testing
إزاي اتأكدنا إن الحل نجح؟
Root Cause Analysis
إيه السبب الأساسي وليه؟
Other Potential Causes
إيه الأسباب البديلة؟
Lessons Learned
إيه اللي اتعلمناه من الحالة؟-->
