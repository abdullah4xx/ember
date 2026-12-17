[English](README.md) · **العربية**

<div dir="rtl">

# Ember

رفيق سطح مكتب صغير متحرّك لـ Linux: شخصية بكسل (pixel art) تتحرك بسلاسة، وتقبل الأسئلة بالصوت أو النص، ونافذة محادثة تعمل بـ Gemini. مبني بـ PySide6.

## إعداد التطوير

على Ubuntu:

```bash
sudo apt install python3-venv
sudo apt install libsecret-1-0 gnome-keyring      # لدعم سلسلة المفاتيح
sudo apt install libxcb-cursor0 libxkbcommon-x11-0 # إذا لم تفتح النافذة

python3 -m venv --system-site-packages .venv
. .venv/bin/activate
python -m pip install -e '.[dev]'
```

## التشغيل

```bash
ember
```

لإضافته لقائمة التطبيقات مع أيقونته:

```bash
install -Dm644 packaging/ember.desktop "$HOME/.local/share/applications/ember.desktop"
install -Dm644 packaging/ember.svg "$HOME/.local/share/icons/hicolor/scalable/apps/ember.svg"
```

## الاستخدام

- **كليك يمين** على Ember يفتح فقاعة السؤال. **اضغط مطوّلاً** بالكليك اليمين للتسجيل الصوتي، ثم اتركه للإرسال.
- **Ctrl + كليك يمين** يفتح الإعدادات.
- إعدادات Gemini (النموذج ومفتاح API) من الإعدادات، والمفتاح يُحفظ في سلسلة مفاتيح النظام.
- إذا تُرك 5 دقائق ينام ويتدلّى من أعلى الشاشة، ويصحو إذا قرّبت المؤشر.
- الواجهة تدعم العربية بخط AlMotLaQ.

تفاصيل السلوك في [README الإنجليزي](README.md).

## الترخيص

هذا المشروع تحت [رخصة MIT](LICENSE).

</div>
