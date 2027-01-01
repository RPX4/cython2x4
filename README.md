# 🛡️ cython2x4

> **مكتبة حماية وتشفير متقدمة لـ Cython** — تحمي نصوصك الحساسة، مفاتيحك، وهيكل الكود داخل ملفات `.so` من الهندسة العكسية وأدوات الفحص السريع.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Cython](https://img.shields.io/badge/Cython-3.x-yellow?logo=cython&logoColor=black)
![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20macOS%20%7C%20Windows-lightgrey)
![License](https://img.shields.io/badge/License-Apache%202.0-green)
![Security](https://img.shields.io/badge/Security-Multi--Layer-red)
![Status](https://img.shields.io/badge/Status-Production--Ready-brightgreen)

<p align="center">
  <img src="https://raw.githubusercontent.com/cython/cython/master/Doc/logo/cython-logo-450.png" alt="Cython" width="220"/>
  <br/>
  <sub>مبني فوق <a href="https://cython.org/">Cython</a> — Apache 2.0</sub>
</p>

---

## 👤 الحقوق والمطوّر

| | |
|---|---|
| **المطوّر** | **SHBILY** |
| **المعرّف** | `@RP_X4` |
| **الإصدار** | `cython2x4` — مبني فوق Cython (Apache 2.0) |
| **الترخيص** | Apache 2.0 + NOTICE |

> 💎 **كل الحقوق محفوظة لـ SHBILY — `@RP_X4`**

---

## 🎯 الفكرة

`cython2x4` تأخذ كود Python/Pyx عادي وتُخرجه كملف `.so` **محمي متعدد الطبقات**:
نصوص مشفّرة، مفاتيح ملفوفة، نصوص وهمية مدسوسة، أسماء معمّاة، ثوابت مكسورة،
و`control flow` مُسطّح — بحيث لا يستطيع أي مهاجم أو أداة `strings`/`objdump`/`ghidra`
استخراج منطقك أو بياناتك الحساسة بسهولة.

---

## 🧱 الطبقات السبع للحماية

| # | الطبقة | الوصف |
|---|--------|--------|
| 1 | **تشفير النصوص** | كل نص حقيقي يُقسّم لأجزاء (5 بايت) ويُشفّر بـ `sbox_xor` بمفتاح 64-bit فريد لكل جزء |
| 2 | **لف المفاتيح** | مفاتيح الأجزاء نفسها ملفوفة بـ `wrap_chunk_key` (طبقة ثانية) |
| 3 | **بعثرة الأجزاء** | ترتيب الأجزاء يُبعثر فيزيائياً في الـ `.so` مع جدول توجيه `__x4_order[]` |
| 4 | **نصوص وهمية** | 1500+ نص واقعي واضح (روابط، مفاتيح `sk_fake_`، استعلامات SQL) مدسوسة لخداع المهاجم |
| 5 | **تسطيح CFG** | حلقة فك التشفير داخل `switch/state` مقنّع (`flatten_cfg`) |
| 6 | **تعمية الرموز** | أسماء دوال C الداخلية وأسماء متغيرات السلاسل معمّاة |
| 7 | **مسح الآثار** | `docstrings=False`، `emit_code_comments=False`، `c_line_in_traceback=False` |

---

## 📦 التثبيت

```bash
git clone https://github.com/rp-x4/cython2x4.git
cd cython2x4
pip install -e .
cython2x4 --version
# cython2x4 (X.Y.Z) - by SHBILY | @RP_X4
```

**المتطلبات:** Python 3.8+ · gcc/clang · `pip install cython setuptools wheel`

---

## 🚀 الاستخدام

### مثال خفيف

```bash
cython2x4 --x4 secret_app.py
python build_so_x4.py secret_app.py
python verify_x4.py secret_app.so
```

### الخيارات الرئيسية

| العلم | الوصف | الافتراضي |
|-------|--------|-----------|
| `--x4` | تفعيل كل الحماية | `False` |
| `--x4-level {1,2,3}` | مستوى الحماية | `3` |
| `--x4-algo {sbox_xor,arx_rolling,splitmix64}` | خوارزمية التشفير | `sbox_xor` |
| `--x4-seed <HEX>` | بذرة التشفير (compile-time فقط) | عشوائي |
| `--x4-decoys <N>` | عدد النصوص الوهمية | `1500` (حد أدنى `1000`) |
| `--x4-chunk-size <N>` | حجم الجزء بالبايت | `5` |
| `--x4-no-key-wrap` | تعطيل لف المفاتيح | مفعّل |
| `--x4-no-shuffle` | تعطيل بعثرة الأجزاء | مفعّل |
| `--x4-obfuscate-ints` | تقسيم الثوابت الرقمية XOR | مفعّل |
| `--x4-flatten-cfg` | تسطيح control flow | مفعّل |

### متغيرات البيئة

```bash
export CYTHON2X4_SEED=0xDEADBEEFCAFEBABE
export CYTHON2X4_LEVEL=3
export CYTHON2X4_DECOYS=2000
export CYTHON2X4_ALGO=sbox_xor
```

> ⚠️ `--x4-seed` يُستخدم **زمن الترجمة فقط** — لا يُخزّن في `.so`.

---

## 🛠️ أدوات المشروع

| الملف | الوظيفة |
|-------|---------|
| `cython2x4.py` | مشغّل مباشر (Python wrapper) |
| `bin/cython2x4` | مشغّل CLI |
| `build_so_x4.py` | بناء `.so` بأعلام `gcc` صلبة + `strip` |
| `verify_x4.py` | فحص أمني آلي شامل |
| `Cython/Compiler/X4*.py` | وحدات الحماية (6 وحدات) |

---

## 🔐 وحدات الحماية الداخلية

| الوحدة | الوظيفة |
|--------|---------|
| `X4Config.py` | قراءة الإعدادات وتطبيق الحدود الدنيا |
| `X4Crypto.py` | خوارزميات 64-bit محلية (`sbox_xor`, `arx_rolling`, `splitmix64`) + `wrap_chunk_key` + `__x4_wipe` |
| `X4Decoys.py` | توليد 1500+ نص وهمي واقعي غير مشفّر |
| `X4Transforms.py` | مسح docstrings + تعمية رموز + تقسيم ثوابت XOR |
| `X4ControlFlow.py` | تسطيح CFG داخل `switch/state` |
| `X4Codegen.py` | بديل `generate_pystring_constants()` — يقطّع، يشفّر، يلفّ، يبعثر، يحقن |

---

## 🧭 متى تستخدمه؟

✅ حماية مفاتيح API · حماية منطق الأعمال · توزيع `.so` لمستخدمين غير موثوقين · منع `strings`/`objdump`/`ghidra`

❌ غير كافٍ ضد مهاجم متمكّن بوقت غير محدود · تشفير بيانات مخزنة (AES-GCM/ChaCha20) · حماية الشبكة (TLS + pinning)

---

## ⚠️ ملاحظات أمنية

- البذرة **زمن الترجمة فقط** — لا تُخزّن في `.so`
- `wrap_chunk_key` يعتمد على مفتاح رئيسي في `.rodata.x4`
- النصوص الوهمية **واضحة** — فخّ إحصائي
- `-fno-ident` + `strip --remove-section=.comment` لإخفاء الآثار
- `-fstack-protector-strong` للحماية من تجاوز المخزن
- `--gc-sections` + `__X4_KEEP` للحفاظ على النصوص الوهمية

---

## 📊 الأداء

| العامل | التأثير |
|--------|---------|
| حجم `.so` | +~30-40% |
| زمن الترجمة | +~20-30% |
| زمن التشغيل | +~5% |
| الذاكرة | +~2-5 MB |

---

## 🤝 المساهمة

```bash
git checkout -b feature/xyz
git commit -am 'Add xyz'
git push origin feature/xyz
# ثم افتح Pull Request
```

---

## 📜 الترخيص والحقوق

```
Copyright (c) SHBILY — @RP_X4
Licensed under the Apache License, Version 2.0
https://www.apache.org/licenses/LICENSE-2.0

Derived from Cython (https://cython.org/) — Apache 2.0.
Original Cython copyright notices are preserved.
```

> **⚠️ إشعار**: عمل مشتق من Cython. حقوق Cython الأصلية محفوظة. راجع `NOTICE`.

---

## 🔗 روابط سريعة

- 🌐 https://github.com/rp-x4/cython2x4
- 🐛 https://github.com/rp-x4/cython2x4/issues
- 💬 https://github.com/rp-x4/cython2x4/discussions
- 📖 [README_X4.md](./README_X4.md) · 📝 [CHANGELOG_X4.md](./CHANGELOG_X4.md)

---

<p align="center">
  <img src="https://media.giphy.com/media/3o7TKSjRrfIPjeiVyM/giphy.gif" alt="Security" width="180"/>
  <br/>
  <b>🛡️ cython2x4</b> — <i>احمِ كودك كما تحمي أسرارك</i>
  <br/>
  <sub>صُنع بـ ❤️ بواسطة <b>SHBILY</b> — <code>@RP_X4</code></sub>
</p>
