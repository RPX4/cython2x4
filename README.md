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
| **المطوّر** | **شبلي (Shibli)** |
| **المعرّف** | `@RP_X4` |
| **البريد** | `rp.x4@proton.me` |
| **الإصدار** | `cython2x4` — مبني فوق Cython (Apache 2.0) |
| **الترخيص** | Apache 2.0 + NOTICE |

> 💎 **كل الحقوق محفوظة لشبلي (Shibli) — `@RP_X4`**

---

## 🎯 الفكرة في سطر واحد

`cython2x4` تأخذ كود Python/Pyx عادي وتُخرجه كملف `.so` **محمي متعدد الطبقات**:
نصوص مشفّرة، مفاتيح ملفوفة، نصوص وهمية مدسوسة، أسماء معمّاة، ثوابت مكسورة،
و`control flow` مُسطّح — بحيث لا يستطيع أي مهاجم أو أداة `strings`/`objdump`/`ghidra`
استخراج منطقك أو بياناتك الحساسة بسهولة.

---

## 🖼️ نظرة عامة على المعمارية

<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/1/10/Pipeline_Architecture.svg/640px-Pipeline_Architecture.svg.png" alt="Pipeline" width="500"/>
</p>

```
  ┌─────────────────────────────────────────────────────────┐
  │  كود Python / .pyx  (نصوص سرية، مفاتيح API، روابط...)    │
  └────────────────────────┬────────────────────────────────┘
                           │
              ┌────────────▼────────────┐
              │   Pipeline (Cython)     │
              │  + X4 Transforms        │
              └────────────┬────────────┘
                           │
    ┌──────────────────────┼──────────────────────┐
    ▼                      ▼                      ▼
┌─────────┐          ┌───────────┐          ┌──────────┐
│ X4Decoy │          │ X4Codegen │          │ X4Crypto │
│ نصوص    │          │ تقسيم     │          │ sbox_xor │
│ وهمية   │          │ النصوص    │          │ arx      │
│ 1500+   │          │ + خلط     │          │ splitmix │
└────┬────┘          └─────┬─────┘          └────┬─────┘
     │                     │                     │
     └──────────┬──────────┴─────────────────────┘
                ▼
        ┌────────────────┐
        │  ملف .so محمي  │
        │  (مُخرَج نهائي) │
        └────────────────┘
```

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

### 1) من المصدر (مستحسن)

```bash
git clone https://github.com/rp-x4/cython2x4.git
cd cython2x4
pip install -e .
```

### 2) التحقق من التثبيت

```bash
cython2x4 --version
# cython2x4 (X.Y.Z) - by شبلي (Shibli) | @RP_X4
```

### 3) المتطلبات

```bash
python --version   # 3.8+
gcc --version      # أو clang
pip install cython setuptools wheel
```

---

## 🚀 الاستخدام السريع

### المثال الأول — أبسط استخدام

```bash
cython2x4 --x4 myscript.py
```

هذا يُشغّل الحماية الكاملة (level=3) ويُنتج `myscript.c` ثم يُصرّف إلى `.so` محمي.

### المثال الثاني — بناء `.so` كامل

```bash
python build_so_x4.py myscript.py
```

يُنتج `myscript.cpython-3xx-x86_64-linux-gnu.so` بأعلام `gcc` صلبة:
`-O3 -shared -fPIC -fvisibility=hidden -fno-ident -fstack-protector-strong -Wl,--gc-sections -Wl,-s`
ثم `strip --strip-unneeded --remove-section=.comment`.

### المثال الثالث — فحص النتيجة

```bash
python verify_x4.py myscript.so
```

يُخبرك:
- ✅ النصوص السرية اختفت من الـ `.so`
- ✅ `__x4_unwrap_key` و `__x4_order` موجودان
- ✅ عدد النصوص الوهمية `>= 1000`
- ✅ حقوق المطوّر موجودة

---

## ⚙️ الخيارات (Flags)

### الخيارات الرئيسية

| العلم | الوصف | الافتراضي |
|-------|--------|-----------|
| `--x4` | تفعيل كل الحماية | `False` |
| `--no-x4` | تعطيل الحماية | — |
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

> ⚠️ **مهم**: `--x4-seed` يُستخدم **زمن الترجمة فقط** لتوليد جدول ثابت داخل `.so`.
> البذرة نفسها **لا تُخزّن** في الملف النهائي.

---

## 🧪 مثال عملي كامل

### `secret_app.py`

```python
# ملف فيه أسرار
API_KEY   = "sk_live_51H8xQ2eZvKYlo2C"
DB_URL    = "postgresql://user:pass@db.internal:5432/prod"
ENDPOINT  = "https://api.myservice.com/v2/secret"

def connect():
    return f"{DB_URL}?key={API_KEY}"

def call_api():
    return f"POST {ENDPOINT}/token"
```

### الخطوة 1 — ترجمة مع الحماية

```bash
cython2x4 --x4 --x4-level 3 --x4-decoys 2000 --x4-seed 0xA1B2C3D4E5F6 secret_app.py
```

### الخطوة 2 — بناء `.so` صلب

```bash
python build_so_x4.py secret_app.py
```

### الخطوة 3 — التحقق من الأمان

```bash
# 1. هل النصوص الحقيقية موجودة؟
strings secret_app.so | grep "sk_live_51H8xQ2eZvKYlo2C"
# ❌ لا شيء (مشفّرة)

# 2. هل النصوص الوهمية موجودة؟
strings secret_app.so | grep "sk_fake_" | wc -l
# ✅ 1500+

# 3. هل الحقوق موجودة؟
strings secret_app.so | grep "RP_X4"
# ✅ @RP_X4

# 4. فحص شامل
python verify_x4.py secret_app.so
```

### الخطوة 4 — استيراد طبيعي

```python
import secret_app
secret_app.connect()   # يعمل كالمعتاد
```

> المستخدم النهائي لا يلاحظ أي فرق — الحماية شفافة تماماً في زمن التشغيل.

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

### `X4Config.py`
يقرأ الإعدادات ويطبّق الحدود الدنيا (مثلاً `decoys >= 1000` عند التفعيل).

### `X4Crypto.py`
- خوارزميات محلية 64-bit **بدون اعتماد على `zlib`/`zstd`/`lzss`**
- `wrap_chunk_key` / `unwrap_chunk_key`
- `__x4_wipe` لتصفير الذاكرة بـ `volatile`
- `__X4_KEEP` مع `used, retain` (يمنع `-O3` و`--gc-sections` من الحذف)

### `X4Decoys.py`
يولّد نصوص وهمية **واضحة غير مشفّرة** بصيغة أكواد Python واقعية
(`import`, `def`, `class`, `ENDPOINT_`, `sk_fake_`, `SQL`, `env.get`)
ويوزّعها على مصفوفات مربوطة بـ `volatile` خلف شرط رياضي مستحيل.

### `X4Transforms.py`
- `X4MetadataStripTransform` — مسح docstrings
- `X4SymbolMangleTransform` — تعمية أسماء `cfunc` غير العامة
- `X4ConstantObfuscateTransform` — تقسيم الثوابت إلى أزواج XOR

### `X4ControlFlow.py`
`emit_cfg_dispatcher_block` — تغليف حلقة فك التشفير داخل `switch/state`.

### `X4Codegen.py`
بديل كامل لـ `GlobalState.generate_pystring_constants()` — يقطّع، يشفّر، يلفّ، يبعثر، ويحقن.

---

## 🧭 متى تستخدم `cython2x4`؟

✅ **مناسب لـ:**
- حماية مفاتيح API داخل تطبيقات إنتاجية
- حماية منطق أعمال حسّاس (business logic)
- توزيع كود Python كـ `.so` لمستخدمين غير موثوقين
- منع الهندسة العكسية السريعة (`strings`, `objdump`, `ghidra`)

❌ **غير كافٍ وحده لـ:**
- حماية ضد مهاجم متمكّن بوقت غير محدود (تحتاج طبقات إضافية)
- تشفير بيانات مخزنة (استخدم AES-GCM / ChaCha20-Poly1305)
- حماية بروتوكولات الشبكة (استخدم TLS + pinning)

---

## ⚠️ ملاحظات أمنية

- **البذرة زمن الترجمة فقط** — لا تُخزّن في `.so`
- **`wrap_chunk_key` يعتمد على مفتاح رئيسي في قسم منفصل** (`.rodata.x4`)
- **النصوص الوهمية واضحة** — فخّ إحصائي للمهاجم
- **`-fno-ident` + `strip --remove-section=.comment`** لإخفاء الآثار
- **`-fstack-protector-strong`** للحماية من تجاوز المخزن
- **`--gc-sections` + `__X4_KEEP`** للحفاظ على النصوص الوهمية

---

## 🖼️ صور وروابط ذات صلة

### أدوات الهندسة العكسية التي يحاربها `cython2x4`

| الأداة | الرابط |
|--------|--------|
| **Ghidra** | https://ghidra-sre.org/ |
| **IDA Free** | https://hex-rays.com/ida-free/ |
| **radare2** | https://rada.re/n/ |
| **Binary Ninja** | https://binary.ninja/ |
| **strings (binutils)** | https://www.gnu.org/software/binutils/ |
| **objdump (binutils)** | https://www.gnu.org/software/binutils/ |
| **ltrace / strace** | https://strace.io/ |

### مراجع Cython

| المرجع | الرابط |
|--------|--------|
| **Cython Docs** | https://cython.readthedocs.io/ |
| **Cython GitHub** | https://github.com/cython/cython |
| **Cython Logo** | https://cython.org/ |
| **Cython Compilation** | https://cython.readthedocs.io/en/latest/src/tutorial/cython_tutorial.html |

### مراجع التشفير

| المرجع | الرابط |
|--------|--------|
| **S-box (Wikipedia)** | https://en.wikipedia.org/wiki/S-box |
| **SplitMix64** | https://prng.di.unimi.it/splitmix64.c |
| **ARX Ciphers** | https://en.wikipedia.org/wiki/ARX_(cipher) |
| **AES-GCM (NIST)** | https://csrc.nist.gov/publications/detail/sp/800-38d/final |
| **ChaCha20-Poly1305 (RFC 8439)** | https://datatracker.ietf.org/doc/html/rfc8439 |

### مراجع أمنية عامة

| المرجع | الرابط |
|--------|--------|
| **OWASP** | https://owasp.org/ |
| **CWE** | https://cwe.mitre.org/ |
| **NIST Cybersecurity** | https://www.nist.gov/cybersecurity |

### صور توضيحية

<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/1/10/Pipeline_Architecture.svg/640px-Pipeline_Architecture.svg.png" alt="Pipeline" width="400"/>
  <br/><sub>نموذج Pipeline</sub>
</p>

<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/0/0e/Reverse_engineering_%28vector%29.svg/320px-Reverse_engineering_%28vector%29.svg.png" alt="Reverse Engineering" width="300"/>
  <br/><sub>الهندسة العكسية — ما يحاربه cython2x4</sub>
</p>

---

## 📊 الأداء

| العامل | التأثير |
|--------|---------|
| **حجم `.so`** | +~30-40% بسبب النصوص الوهمية |
| **زمن الترجمة** | +~20-30% |
| **زمن التشغيل** | +~5% (فك تشفير مرة واحدة) |
| **الذاكرة** | +~2-5 MB (جدول النصوص الوهمية) |

---

## 🤝 المساهمة

1. Fork المشروع
2. أنشئ فرعاً: `git checkout -b feature/xyz`
3. Commit: `git commit -am 'Add xyz'`
4. Push: `git push origin feature/xyz`
5. افتح Pull Request

---

## 📜 الترخيص والحقوق

```
Copyright (c) شبلي (Shibli) — @RP_X4
Licensed under the Apache License, Version 2.0
https://www.apache.org/licenses/LICENSE-2.0

This project is derived from Cython (https://cython.org/),
which is licensed under the Apache License, Version 2.0.
Original Cython copyright notices are preserved.
```

> **⚠️ إشعار**: هذا المشروع عمل مشتق (derivative work) من Cython.
> حقوق Cython الأصلية محفوظة لأصحابها. راجع `NOTICE` للتفاصيل.

---

## 🔗 روابط سريعة

- 🌐 **المستودع**: https://github.com/rp-x4/cython2x4
- 🐛 **المشاكل**: https://github.com/rp-x4/cython2x4/issues
- 💬 **النقاشات**: https://github.com/rp-x4/cython2x4/discussions
- 📖 **التوثيق الكامل**: [README_X4.md](./README_X4.md)
- 📝 **سجل التعديلات**: [CHANGELOG_X4.md](./CHANGELOG_X4.md)

---

<p align="center">
  <b>🛡️ cython2x4</b> — <i>احمِ كودك كما تحمي أسرارك</i>
  <br/>
  <sub>صُنع بـ ❤️ بواسطة <b>شبلي (Shibli)</b> — <code>@RP_X4</code></sub>
</p>
