# صفحات BOOM على GitHub Pages

**اللينك النهائي:** `https://go.getboomai.com/webinar-dentist/`
اللينك المؤقت (قبل ربط الدومين): `https://اسم-الحساب.github.io/boom-pages/webinar-dentist/`، وده للاختبار بس، ماتوزّعهوش.

> ⚠️ الريبو public: أي ملف هنا يقدر أي حد يشوفه، ويشوف كمان تاريخ التعديلات كله.
> مسموح: HTML/CSS، و GTM ID و GA4 ID و Pixel ID (دول بيظهروا في كود الصفحة أصلاً).
> ممنوع: API keys، توكن Meta Conversions API، روابط webhook، ملفات ليدز أو CSV، ملف `.env`، أي رابط Zoom خاص.

## الهيكل
```
/                       → يحوّل تلقائياً على /webinar-dentist/ (ومعاه الـ UTM)
/webinar-dentist/       → صفحة تسجيل الورشة
.nojekyll               → يخلّي GitHub ينشر الملفات زي ما هي
CNAME                   → GitHub بيعمله لوحده لما نكتب الدومين في Settings → Pages (ماتعملوش بإيدك، وماتمسحوش)
```
كل صفحة جديدة = فولدر جديد فيه `index.html`. **اسم الفولدر ما يتغيرش بعد ما الروابط تتوزّع.**

## ربط الدومين go.getboomai.com (مرة واحدة)
1. ارفع الملفات واتأكد إن اللينك المؤقت شغال.
2. عند شركة الدومين: سجل `CNAME` → Name: `go` → Value: `اسم-الحساب.github.io`
3. GitHub → Settings → Pages → Custom domain: `go.getboomai.com` → Save → استنى العلامة الخضرا → Enforce HTTPS.
4. افتح `https://go.getboomai.com/webinar-dentist/` بنفسك قبل توزيع أي لينك.

## تعديل الصفحة
افتح `webinar-dentist/index.html` وعدّل `PAGE_CONFIG` بس:
| المفتاح | المثال | لو فاضي |
|---|---|---|
| GTM_ID | `GTM-ABC1234` | الصفحة تشتغل من غير تتبع |
| YOUTUBE_ID | الجزء اللي بعد `v=` في رابط يوتيوب | تظهر «التسجيل ينزل هنا قريب» |
| CTA_URL | رابط الحجز على BOOM AI | الزر مايظهرش |
| WHATSAPP_URL | `https://wa.me/...` | سطر المساعدة مايظهرش |
| FORM_URL | رابط فورم BOOM AI | الفورم مايظهرش |

الصفحة بتحفظ الـ UTM من الرابط (أول زيارة وآخر زيارة) وبتضيفه تلقائياً لرابط الحجز ولرابط الفورم، علشان المصدر ما يضيعش لما الزائر ينتقل لـ BOOM AI.

## روابط UTM الجاهزة
| القناة | اللينك |
|---|---|
| جروب الواتساب | `https://go.getboomai.com/webinar-dentist/?utm_source=whatsapp&utm_medium=group&utm_campaign=camera_workshop_replay&utm_content=replay_link` |
| إيميل للمسجلين | `https://go.getboomai.com/webinar-dentist/?utm_source=boomai&utm_medium=email&utm_campaign=camera_workshop_replay&utm_content=replay_email` |
| ستوري إنستجرام | `https://go.getboomai.com/webinar-dentist/?utm_source=instagram&utm_medium=story&utm_campaign=camera_workshop_replay&utm_content=day1` |
| بايو إنستجرام | `https://go.getboomai.com/webinar-dentist/?utm_source=instagram&utm_medium=bio&utm_campaign=camera_workshop_replay` |
| إعلان ميتا | `https://go.getboomai.com/webinar-dentist/` + في خانة URL parameters: `utm_source=facebook&utm_medium=paid_social&utm_campaign=camera_workshop_replay&utm_content={{ad.name}}` |
| إعلان جوجل | من غير UTM (الـ gclid بيتضاف لوحده بعد ربط GA4 بجوجل ادز) |

## الأحداث اللي بتتبعت لـ GTM (dataLayer)
| الحدث | امتى | الحقول |
|---|---|---|
| `boom_page_ready` | فتح الصفحة | `page_type`، `first_utm_source`، `first_utm_campaign` |
| `boom_cta_click` | ضغط زر الحجز أو الواتساب | `cta_name` (`main_cta` / `whatsapp_help`)، `link_url` |
| تشغيل الفيديو | GA4 Enhanced measurement بيسجّله لوحده | (الفيديو متضمّن بـ `enablejsapi=1`) |
