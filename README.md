<div align="center">

# ملفات قنوات الريسيفرات · Receiver channel files

ملفات القنوات الجاهزة لموديلات الريسيفرات، اللي بيستخدمها تطبيق محرر القنوات، مع فحص لكل ملف وبصمات للتحقق.

*Ready-made receiver channel files used by the Channel Editor app, with a check result and checksums for every file.*

![files 189](https://img.shields.io/badge/files-189-8B5CF6?style=for-the-badge&labelColor=4C1D95&color=8B5CF6)
![no app](https://img.shields.io/badge/no%20app-8B5CF6?style=for-the-badge&labelColor=4C1D95&color=8B5CF6)
![data only](https://img.shields.io/badge/data%20only-8B5CF6?style=for-the-badge&labelColor=4C1D95&color=8B5CF6)
![license All Rights Reserved](https://img.shields.io/badge/license-All%20Rights%20Reserved-6D28D9?style=for-the-badge&labelColor=4C1D95&color=6D28D9)

[🎯 إيه هو المستودع](#s1) · [🗂️ الملفات](#s2) · [✅ الفحص](#s3) · [📥 التحميل](#s4) · [✨ المزايا الكاملة بالعربية](#s5) · [✨ Full features in English](#s6) · [🧩 البناء من المصدر](#s7) · [👨‍💻 المطور](#s8)

</div>


> ## ⚠️ Legal notice

> **All rights reserved.** Copyright © 2026 Abdelrahman A. Saeed. This repository and everything in it is the owner's property. Copying, republishing, modifying, redistributing or using any part of it, in whole or in part, is allowed **only** with the owner's personal permission, given by the owner's own mark. Any copy, fork, build or redistribution that does not carry the owner's mark is unauthorized use and is not permitted.
>
> **كل الحقوق محفوظة.** حقوق النشر © 2026 عبدالرحمن عبدالونيس سعيد. هذا المستودع وكل ما فيه ملك لصاحبه. النسخ أو إعادة النشر أو التعديل أو إعادة التوزيع أو استخدام أي جزء منه، كله أو بعضه، مسموح **فقط** بإذن شخصي من صاحب العمل، ويُوثَّق الإذن بعلامة الملكية الخاصة به. أي نسخة أو تفريعة أو بناء أو إعادة توزيع من غير علامة الملكية = استخدام غير مصرح به وغير مسموح.
>
> The owner's permission is the ownership marker `ABDO-OWN-receiver-channel-files-2026`, which the owner writes on any copy he authorizes. A copy is authorized only if the owner has marked it with this marker. Removing, changing or forging the marker is not permitted.
>
> **إزاي الإذن بيتوثّق.** إذن صاحب العمل هو علامة الملكية `ABDO-OWN-receiver-channel-files-2026`، وصاحب العمل بيكتبها على أي نسخة يصرّح بها. النسخة تعتبر مصرح بها فقط لو صاحب العمل حاطط عليها العلامة دي. إزالة العلامة أو تغييرها أو تزويرها غير مسموح.


<a id="s1"></a>

## 🎯 إيه هو المستودع

المستودع ده مش تطبيق، ده مخزن ملفات قنوات: كل ملف فيه قنوات ريسيفر موديل معيّن، جاهز يتفتح في تطبيق [محرر القنوات](https://github.com/Abdelrahman1144/channel-editor)، ويتعدّل ويترجع للريسيفر تاني.

الملفات نفسها مبنية عشان تفتح في المحرر وبرنامج الريسيفر، وكل ملف ليه بصمة SHA-256 وحجم مسجّلين، ونتيجة فحص مكتوبة، عشان تعرف قبل ما تحمّل الملف هو فتح كامل ولا لأ.


<a id="s2"></a>

## 🗂️ الملفات

| الملف | إيه فيه |
|---|---|
| `files/<رقم الملف>.bin` | ملف القناة كما هو، جاهز للتحميل والفتح في المحرر |
| `manifest.json` | الحجم وبصمة SHA-256 لكل ملف مرفوع |
| `receivers.json` | أسماء الريسيفرات وقائمة ملفات كل واحد، و`uploaded=true` معناها إن الملف مرفوع هنا |
| `integrity.json` | نتيجة فحص كل ملف |

العدد الحالي: **189 ملف قناة** في `files/`. / **189 channel files** in `files/`.


<a id="s3"></a>

## ✅ الفحص / The check

`integrity.json` فيه نتيجة فحص كل ملف: `ok` معناها إن التطبيق فتح الملف بالكامل. الباقي معروض في التطبيق بعلامة تنبيه، لأن التطبيق ما فحصهوش.

الفحص ده مش بيثبت إن الملف مناسب لموديل ريسيفر معيّن: ممكن ملف يفتح في المحرر عادي وما يشتغلش على ريسيفر معين. الفحص بيقولك بس إن بنية الملف اتقرأت كاملة.

`integrity.json` holds the result of the check for every file: `ok` means the app opened it fully. The rest are shown in the app with a warning tag, because the app did not check them. This check does not prove that a file fits a particular receiver model: a file can open in the editor and still not work on a given receiver. It only says the file's structure was read completely.

<a id="s4"></a>

## 📥 التحميل / Download

**[⬇️ أحدث إصدار · Latest release](https://github.com/Abdelrahman1144/receiver-channel-files/releases/latest)** — ملف `—`.

مفيش APK هنا: التطبيق اللي بيفتح الملفات دي هو [محرر القنوات](https://github.com/Abdelrahman1144/channel-editor). حمّل الملف اللي محتاجه من مجلد [`files/`](https://github.com/Abdelrahman1144/receiver-channel-files/tree/main/files). / No APK here: the app that opens these files is the Channel Editor. Download the file you need from the `files/` folder.

<a id="s5"></a>

## ✨ المزايا الكاملة بالعربية

- ملفات قنوات جاهزة لموديلات ريسيفرات، كل ملف في `files/<رقم>.bin`.
- `manifest.json` فيه الحجم وبصمة SHA-256 لكل ملف، عشان تتأكد إن الملف اللي نزّلته هو نفسه.
- `receivers.json` فيه أسماء الريسيفرات وقائمة ملفات كل واحد.
- `integrity.json` فيه نتيجة فحص كل ملف: `ok` معناها إن التطبيق فتحه بالكامل، والباقي معروض بعلامة تنبيه.
- مفيش كود ومفيش تطبيق في المستودع ده: البيانات بس.

<a id="s6"></a>

## ✨ Full features in English

- Ready-made receiver channel files, one file per model, under `files/<number>.bin`.
- `manifest.json` holds the size and SHA-256 of every uploaded file, so you can check that what you downloaded is the same file.
- `receivers.json` lists the receiver names and the files of each one.
- `integrity.json` holds the check result for every file: `ok` means the app opened it fully, and the rest are shown with a warning tag.
- No code and no app in this repository: data only.

<a id="s7"></a>

## 🧩 البناء من المصدر / Build from source

مفيش كود هنا، فمفيش بناء. الملفات دي بتتقرأ بتطبيق [محرر القنوات](https://github.com/Abdelrahman1144/channel-editor). / There is no code here, so nothing to build. These files are read by the Channel Editor app.

<a id="s8"></a>

## 👨‍💻 المطور / Developer

**عبدالرحمن عبدالونيس** — [@Abdelrahman1144](https://github.com/Abdelrahman1144)

تطبيقات أندرويد عربية، مجانية وبدون إعلانات. / Arabic-first Android apps. Free, no ads.

**صدقة جارية على والداي، الله يعطيهم الصحة والعافية.**

© جميع الحقوق محفوظة. / All rights reserved.
