# مختبر عرض النطاق للشاشات والكابلات | Display Bandwidth & Cable Lab

**المبرمج مرتضى / Programmer Mortada**

## العربية

هل يشيل كابل HDMI أو DisplayPort دقتك ومعدل تحديثك فعلاً؟ هذا المشروع يحسب عرض نطاق الشاشة الحقيقي في متصفحك: الدقة × التحديث × فترات الإطفاء × بت لكل بكسل (عمق الألوان × Chroma ÷ DSC)، ويقارنه بالسعة القابلة للاستخدام فعلياً لكل واجهة بعد خصم ترميز الخط (HDMI 1.4/2.0/2.1، DisplayPort 1.2/1.4/2.1 UHBR10/13.5/20) — لا برقم التسويق على العلبة. أدوات كهذه منتشرة في أمريكا وأوروبا (مثل حاسبات Blur Busters) ونادرة بالعربي.

- لوحة تحكم حية بـ8 مؤشرات محسوبة: المطلوب Gbps، تردد البكسل، بكسلات/ثانية، بت/بكسل، استغلال الواجهة، أقصى Hz، حجم الإطار، زمن الإطار — مع حكم صريح: يشيله / على الحافة / لا يشيله وأرخص واجهة بديلة.
- إعدادات جاهزة (1080p240 حتى 8K60) أو أرقامك الحقيقية، عمق ألوان 8/10/12-bit، Chroma ‏4:4:4 و4:2:2 و4:2:0، ضغط DSC حتى 3:1، وفترات إطفاء بعوامل تقدير معلنة بصدق (النشط فقط = الحد النظري الأدنى).
- أشرطة مقارنة متحركة لكل الواجهات التسع + جدول (معدل خط/ترميز/قابل للاستخدام/أقصى Hz/هامش) + رسم حساسية التحديث مقابل عرض النطاق مع نقطة أقصى تحديث.
- حفظ سيناريوهات على جهازك للمقارنة، تصدير تقرير JSON/CSV، نسخ تقرير نصي، سجل أحداث.
- مساعد صابونة AI داخل المشروع يجيب عن المشروع ونتيجتك الحالية محلياً، والأسئلة العامة عبر موقع صابونة — دون أي مفتاح API منك.
- ثنائي اللغة عربي RTL / إنجليزي LTR بالكامل، حساب محلي بالكامل لا تُرسل بياناتك لأي خادم.

### طريقة الاستخدام
1. افتح رابط المعاينة: https://murtaza-omr.github.io/display-bandwidth-cable-lab/
2. اختر إعداداً جاهزاً أو أدخل دقة شاشتك ومعدل تحديثها من مواصفاتها.
3. اختر عمق الألوان وChroma وكابلك/واجهتك، وفعّل DSC إن كانت شاشتك تدعمه.
4. اقرأ الحكم في لوحة التحكم، وقارن كل الواجهات ورسم الحساسية بالأسفل.
5. احفظ سيناريوهات للمقارنة أو صدّر التقرير JSON/CSV.

## English

Can your HDMI or DisplayPort cable really carry your resolution and refresh rate? This project calculates real display bandwidth in your browser: resolution × refresh × blanking × bits per pixel (color depth × chroma ÷ DSC), and compares it against each interface's truly usable capacity after line-encoding overhead (HDMI 1.4/2.0/2.1, DisplayPort 1.2/1.4/2.1 UHBR10/13.5/20) — not the marketing number on the box. Tools like this are common in the US and Europe (e.g. Blur Busters calculators) and rare in Arabic.

- Live dashboard with 8 computed indicators: required Gbps, pixel clock, pixels/sec, bits/pixel, interface load, max Hz, frame size, frame time — with an explicit verdict: fits / on the edge / doesn't fit, plus the cheapest alternative interface.
- Presets (1080p240 to 8K60) or your real numbers, 8/10/12-bit color depth, 4:4:4 / 4:2:2 / 4:2:0 chroma, DSC up to 3:1, and blanking with honestly declared estimate factors (active-only = theoretical floor).
- Animated comparison bars for all nine interfaces + table (line rate/encoding/usable/max Hz/headroom) + refresh-vs-bandwidth sensitivity chart with the max-refresh crossing point.
- Save scenarios on your device for comparison, export JSON/CSV reports, copy a text report, event log.
- Built-in Sabouna AI assistant answering project and current-result questions locally, general questions via the Sabouna site — no API key from you.
- Fully bilingual Arabic RTL / English LTR; fully local calculation, your data is never sent to a server.

### How to use
1. Open the preview: https://murtaza-omr.github.io/display-bandwidth-cable-lab/
2. Pick a preset or enter your monitor's resolution and refresh rate from its specs.
3. Choose color depth, chroma and your cable/interface; enable DSC if your display supports it.
4. Read the verdict on the dashboard and compare all interfaces and the sensitivity chart below.
5. Save scenarios for comparison or export the JSON/CSV report.

## التواصل | Contact
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المبرمج مرتضى / Programmer Mortada**
