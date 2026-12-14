# Den audio · أصوات Den

ملفات نطق أمريكي طبيعي لكلمات وجمل دروس منصة **Den** لتعلّم الإنجليزية في العائلة.

- كل صوت في فرع مستقل `v-<voice>`، والملفات باسم بصمة النص (`<hash>.mp3`).
- `manifest.json` في الفرع الرئيسي يحدد لكل صوت رقم الإيداع وقائمة الملفات، وتُحمَّل الملفات عبر jsDelivr.
- الأصوات مولّدة بنموذج [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) (رخصة Apache 2.0): Heart · Bella · Nicole · Michael · Fenrir · Puck.

Natural American English audio for the lessons of **Den**, a family English-learning platform.
Generated with Kokoro-82M (Apache-2.0). One orphan branch per voice; `manifest.json` on `main` maps each voice to its commit and file list.
