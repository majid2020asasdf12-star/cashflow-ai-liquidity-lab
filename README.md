# Cashflow: AI Liquidity Lab

## About (English)

**The problem:** A business wants to know when its cash balance may fall below a safe level, before it happens.

**What I built:** A Colab notebook that forecasts the daily cash balance with the Amazon Chronos-Bolt AI model, compares it with three simple methods, shows a P10 to P90 range and raises a reserve warning.

**Tools:** Python, pandas, Hugging Face, Chronos-Bolt

**Result:** Honest result: on this demo year, a simple method beat the AI model (7-day error: 1,248 vs 1,392 SAR), so the dashboard shows a warning instead of claiming the AI is better.

**How to run:** Open the notebook in Google Colab and upload `Cashflow_Demo.csv`.

> Built with the help of AI tools. I reviewed the code, ran the tests and checked the numbers myself.

---

## Details

### Cashflow: مختبر السيولة بالذكاء الاصطناعي

توقع الرصيد النقدي اليومي لمنشأة بنموذج Amazon Chronos-Bolt، مع تقييم متدحرج مقابل ثلاث طرق بسيطة، ونطاق P10–P90، ولوحة إنذار للاحتياطي.

- **الملفات:** `Cashflow_AI_Liquidity_Lab.ipynb`، `Cashflow_Demo.csv` (بيانات تجريبية لسنة)
- **التشغيل:** افتح الدفتر في Google Colab وارفع ملف CSV.
- **النتيجة بصدق:** على هذه البيانات تفوقت الطريقة البسيطة على النموذج في الآفاق الثلاثة (7 أيام: 1,248 مقابل 1,392 ريالاً خطأً متوسطاً)، فتعرض اللوحة تحذيراً بدل ادعاء تفوق الذكاء الاصطناعي.

> بُني بمساعدة أدوات الذكاء الاصطناعي، وراجعته بنفسي.
