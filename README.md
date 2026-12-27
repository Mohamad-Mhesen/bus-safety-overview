<p align="center"><img src="logo.png" width="128" alt="Bus Safety app logo"></p>

<h1 align="center">Bus Safety</h1>

<p align="center">A phone app that helps a transport safety officer keep a bus fleet legal and safe.</p>

> This page is a general overview of the project. The source code is private.

[العربية](#بالعربية)

## The problem

Every bus has many dates that must not be missed: the annual test, insurance, brakes, periodic inspections and more. Keeping them in one large spreadsheet makes it easy to overlook one.

## What the app does

- **Shows what needs attention first:** which buses have a date that has passed or is coming up.
- **Reminds in advance:** notifications arrive on the phone before a date is due.
- **Keeps each bus in one place:** its dates, driver, inspections, and photos or PDFs of its licence and insurance.
- **Works with the officer's own files:** loads Excel and PDF, shows every change before saving it, and exports back to Excel.
- **Follows the rules of the job:** for example, the winter check appears only in its season, and renewing the test also moves the brake date.

## Screens

<table>
<tr>
<td align="center" width="50%"><img src="screens/home.png" width="260" alt="Home screen with the buses that need attention"><br>What needs attention</td>
<td align="center" width="50%"><img src="screens/buses.png" width="260" alt="List of all buses, each allowed or not allowed to travel"><br>All buses</td>
</tr>
<tr>
<td align="center" width="50%"><img src="screens/bus.png" width="260" alt="One bus with its dates"><br>One bus and its dates</td>
<td align="center" width="50%"><img src="screens/inspection.png" width="260" alt="Inspection checklist"><br>Inspection checklist</td>
</tr>
</table>

All buses, drivers and dates in these pictures are invented.

## Privacy

- There is no server and no account: the data is stored on the phone.
- The app opens with the phone's own fingerprint, face or PIN.
- Data is shared only when the officer chooses to send a file, or through the phone's own backup.

## Built with

Flutter, for Android and iPhone. The interface is in Hebrew, laid out from right to left.

---

<div dir="rtl">

## بالعربية

تطبيق تلفون بساعد ضابط الأمان في شركة باصات يتابع كل المواعيد المهمة لكل باص، بدل ما يدوّر عليها في جدول كبير.

- **الأهم أولاً:** بعرض الباصات اللي خلص موعد إلها أو قرّب يخلص.
- **تذكير مسبق:** إشعارات على التلفون قبل الموعد.
- **كل باص في مكان واحد:** المواعيد، السائق، الفحوصات، وصور أو ملفات الرخصة والتأمين.
- **بشتغل مع ملفات الضابط:** بقرأ Excel وPDF، بعرض التغييرات قبل الحفظ، وبطلّع ملف Excel.
- **خصوصية:** ما في سيرفر ولا حساب. البيانات محفوظة على التلفون، والتطبيق بفتح بالبصمة أو الوجه أو الرمز.

مبني بـ Flutter لأندرويد وآيفون، وواجهته بالعبري.

كل الباصات والسائقين والتواريخ في الصور وهمية.

هاي الصفحة شرح عام عن المشروع، والكود الأساسي خاص وغير منشور.

</div>
