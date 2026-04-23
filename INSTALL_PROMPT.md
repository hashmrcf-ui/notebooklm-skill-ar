# موجه التثبيت (Install Prompt)

انسخ والصق النص أدناه في وكيل Claude الخاص بك لتثبيت مهارة NotebookLM.

---

```
قم بتثبيت مهارة NotebookLM الخاصة بـ هاشم جميل من GitHub.

الخطوات:
1. قم بسحب (Clone) المستودع https://github.com/robonuggets/notebooklm-skill إلى مسار المهارات الخاص بي في ~/.claude/skills/notebooklm/ (قم بإنشاء المجلد إذا لم يكن موجودًا)
2. تأكد من وجود الملفات التالية:
   - SKILL.md
   - scripts/nlm.py
   - scripts/refresh_auth.py
3. تحقق مما إذا كانت حزمة notebooklm-py مثبتة عن طريق تشغيل: python -c "import notebooklm; print('ok')"
   - إذا لم تكن مثبتة، قم بتشغيل: pip install "notebooklm-py[browser]"
   - ثم قم بتشغيل: playwright install chromium
4. تحقق مما إذا كانت المصادقة موجودة بالفعل في ~/.notebooklm/storage_state.json
   - إذا لم تكن كذلك، قم بتشغيل: python ~/.claude/skills/notebooklm/scripts/nlm.py login
     (سيفتح هذا متصفحًا — قم بتسجيل الدخول إلى Google، وانتظر حتى يتم تحميل NotebookLM، واضغط على ENTER)
5. تحقق من أن كل شيء يعمل عن طريق تشغيل: python ~/.claude/skills/notebooklm/scripts/nlm.py list
   - إذا نجحت العملية، قم بسرد دفاتر الملاحظات الخاصة بي وأكد أن المهارة جاهزة للاستخدام
   - إذا فشلت، أخبرني بالخطأ حتى نتمكن من إصلاحه

بمجرد الانتهاء، أكد قائلاً: "تم تثبيت مهارة NotebookLM. يمكنك الآن أن تطلب مني الاستعلام عن دفاتر الملاحظات، وإضافة مصادر، وإنشاء العروض التقديمية."
```

---

## ملاحظات للمستخدم

- يجب أن يكون Python مثبتًا ويمكن الوصول إليه من واجهة الأوامر (Terminal) الخاصة بك
- تحتاج إلى حساب Google يمتلك صلاحية الوصول إلى [notebooklm.google.com](https://notebooklm.google.com)
- تفتح خطوة تسجيل الدخول نافذة متصفح حقيقية — هذا طبيعي ويحدث مرة واحدة فقط
- بعد التثبيت، يقرأ وكيلك ملف `SKILL.md` تلقائيًا إذا كنت قد أضفت مجلد المهارات باستخدام الإضافة `--add-dir`
