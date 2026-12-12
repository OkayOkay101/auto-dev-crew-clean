# STATE: auto-dev-crew-clean

ID: B
Updated 2026-11-25. Folder: `C:\Users\Smart\Documents\archive\auto-dev-crew-clean`. Git remote `origin` = https://github.com/OkayOkay101/auto-dev-crew-clean (private). Default branch `master`; `chore/remove-dead-features` is merged into it.

## Goal
Auto Dev Crew: local GUI (`auto_dev_crew/gui.py`) + runner. Thai and English UI (Thai default).

## Open
- [x] B1 ยกเลิก: ลบระบบล็อกอินรหัสผ่านทั้งหมดแล้ว (`auth.py`, `static/login.html`, `--require-login`, `/login`, `/api/login`, `/api/logout`) — ไม่ต้องแปลหน้า login อีก
- [x] B2 แปลข้อความ UI ใน gui.py (30 จุด, ไม่แตะ log/PR body/print) — เสร็จ 2026-11-18 (tests/test_gui_user_messages_i18n.py)
- [x] B3 แปลข้อความ "token ไม่ถูกต้อง" ใน `gui_patches.py` — เสร็จ 2026-11-18 (เทสต์ใหม่ใน test_mission_control_and_security.py)
- [x] B4 เพิกถอน Pollinations key ที่ enter.pollinations.ai — user ทำแล้ว 2026-11-18
- [x] B5 อัปโหลด GitHub แบบ private — สร้าง repo private และ push 2026-11-18 (ตรวจ secret ใน working tree และ history แล้ว: ไม่พบ key จริง)
- [x] B6 endpoint `/api/github/*` และ `github_login.py` ที่ UI ไม่ใช้: ลบแล้ว 2026-11-18 (อนุมัติโดยผู้ใช้)
- [x] B7 ลบ route `/classic` แล้ว 2026-11-18 (อนุมัติโดยผู้ใช้) — ไฟล์ `static/index.html` ยังอยู่เพราะ test_gui_layout และ test_api_crud ยังอ่านไฟล์นี้ (ไม่ถูกเสิร์ฟ)
- [x] B8 ลบ `deploy/oracle/` และ config.yaml ที่ผูกกับ Oracle ออกจาก git (commit `6d9e186`); เหลือ `config.example.yaml` เป็นไฟล์ tracked
- [x] B9 ทำเอกสารให้ตรงกับโค้ด: README หลักเป็นภาษาอังกฤษ, README.md เป็นอังกฤษอย่างเดียว ภาษาไทยอยู่ใน `README_TH.md` (`README.th.md` ถูกลบแล้ว `f32b0e2`); GitHub description เป็นภาษาอังกฤษ (2026-11-18)
- [ ] B10 ให้คนที่อ่านภาษาอังกฤษได้ตรวจ `docs/*_EN.md` และ README.md ส่วนอังกฤษ (ยังไม่ได้ทำ; ผู้ช่วยทำเองไม่ได้)
- [ ] B11 เทียบเอกสารไทย/อังกฤษทีละประโยค (ตรวจแล้วแค่ส่วนที่มีความต่างชัดเจนและ token ในโค้ด)

## In progress
- Task: github-docs pass on this repo (user approved outline 2026-11-18: pairs NAME_EN/NAME_TH, whole set in one round, release notes skipped). Done in working tree; not committed.
- Next step: user decides commit branch and PR (not done). Then B10 native-speaker review, B11 sentence-by-sentence sync.
- Files: `C:\Users\Smart\Documents\archive\auto-dev-crew-clean\README.md`, `...\README_TH.md`, `...\docs\ABOUT.md`
- Watch out (2026-11-18, after rename): README pair passes check_bilingual. Pairs are `NAME_EN.md` / `NAME_TH.md` in `docs/`; anchors differ by language, so per-page check_bilingual flags anchor text (checker limitation). Not committed yet.

## Done (verified)
- **2026-11-25 English Default, Remove Security Quiz, Simple Mode & Guided Tutorial:**
  - เปลี่ยนภาษาเริ่มต้นเป็น English (`auto_dev_crew/i18n.py` `DEFAULT = "en"`, `auto_dev_crew/static/i18n.js`, `auto_dev_crew/static/index_sidebar.html`) พร้อมคงตัวเลือกสลับ EN/TH และเพิ่มคำแปลใหม่ 20 คีย์ใน `auto_dev_crew/locales/en.json`
  - ลบ Security Quiz (`#quizBox`, `#toolSafety`, `#kpiQuiz`, `renderSafetyQuiz`, `gradeSafetyQuiz`, `QUIZ_ITEMS`, `hasPassedSafetyQuiz`, `guardHighAutonomySelection`, `adc_safety_quiz_passed`) ออกทั้งหมด โดยคง 1-click `confirm()` เฉพาะตอนเปลี่ยน `merge_mode` เป็น `merge-all`
  - เพิ่ม **Simple Mode** (ค่าเริ่มต้น `adc_ui_mode = "simple"`): ปุ่มสลับ `#modeToggleBtn` บน Topbar + `#uiModeSel` ใน Settings, ซ่อนแท็บ `Work & Logs` / `Studio` และตัวเลือกขั้นสูงบน Overview
  - เพิ่ม **4-Step Spotlight Guided Tutorial**: เปิดอัตโนมัติครั้งแรก (`adc_tutorial_done`) และกดเปิดซ้ำได้ผ่าน `#tourBtn` บน Topbar, รองรับ `Back`/`Next`/`Skip`/`Esc` และ `prefers-reduced-motion`
  - Spec: `docs/superpowers/specs/2026-11-25-english-simple-mode-tutorial-design.md` · Plan: `docs/superpowers/plans/2026-11-25-english-simple-mode-tutorial.md`
  - ตรวจแล้ว: `python -m pytest -q tests/test_i18n_core.py tests/test_i18n_routes.py tests/test_i18n_js_loader.py tests/test_i18n_english_coverage.py tests/test_gui_i18n_wiring.py tests/test_gui_sidebar.py tests/test_gui_layout.py tests/test_gui_security.py` -> **88 passed**
  - รีเมค UI Guided Tutorial & Topbar ใหม่ด้วยตัวเอง: แก้พื้นหลัง `.adc-tour-card` ให้ทึบแสงตาม token `--panel`/`--line-strong`/`--shadow-lg`, เพิ่มแถบ progress bar + step badge, แก้ Topbar responsive ไม่ให้ซ้อนทับ `#topSlots`, และเพิ่มคำแปล `ไฟล์ล็อก` / `🔒 0 ไฟล์ล็อก` ใน `en.json` (ตรวจหน้าจอจริงพอร์ต 8766 แล้ว)
  - อัปเดตเอกสาร `docs/gui_EN.md`, `docs/gui_TH.md`, `docs/configuration_EN.md`, `docs/configuration_TH.md` และถ่ายภาพหน้าจอใหม่ครบทั้ง 6 ส่วนใน `docs/images/` (`gui_tour.png`, `gui_main.png`, `gui_advanced.png`, `gui_work.png`, `gui_studio.png`, `gui_settings.png`); ตรวจด้วย `github-docs` (`check_links.py`: 0 broken links, `check_thai_style.py`: clean) แล้ว pushed ขึ้น `origin/master`
- **2026-11-25 UI/UX Redesign (Modern SaaS / Linear-style, 4-Menu Action-First):**
  - รื้อโครงสร้าง `auto_dev_crew/static/index_sidebar.html` ใหม่เป็นสไตล์ Modern SaaS / Linear (Light, Dark, Auto + Responsive Mobile Bottom Bar), ยุบเหลือ 4 เมนูหลัก (`ภาพรวม`, `งาน & บันทึก`, `สตูดิโอ`, `ตั้งค่า`), คลีน Top Bar (ปุ่ม `+ สั่งงาน` ปุ่มเดียว), Action Inbox กดจัดการ/ดู Diff ได้ทันที, แถบ 3 ช่องทำงานแถวเดียว, รายการคลังโค้ดแบบ Compact กดขยายได้, สตูดิโอแบ่ง 2 คอลัมน์, และหน้าตั้งค่าแบบ Sub-tabs พร้อมเมนู `⋯` ในแถวโมเดล BYOP/Provider และ Tooltip `(?)` แทนคำอธิบายยาว
  - ซิงค์คำแปลภาษาอังกฤษใน `auto_dev_crew/locales/en.json` (+130 คีย์) และอัปเดต `tests/test_gui_sidebar.py`
  - อัปเดตเอกสาร `docs/gui.md`, `docs/en/gui.md` และภาพหน้าจอ `docs/images/gui_main.png` ให้ตรงกับ UI 4 เมนูใหม่
  - Spec: `docs/superpowers/specs/2026-11-25-ui-redesign-design.md` · Plan: `docs/superpowers/plans/2026-11-25-ui-redesign.md`
- **2026-11-25 UI Remake (Google Material 3 + Google Fonts):**
  - รีเมค `auto_dev_crew/static/index_sidebar.html`, `auto_dev_crew/public/index.html`, `auto_dev_crew/static/index.html`, และ `auto_dev_crew/static/mission_control.js` ด้วย Google Material 3 Tokens (`--md-sys-color-*`, Google Blue `#1a73e8` / `#a8c7fa`), Google Fonts (`Plus Jakarta Sans` + `Noto Sans Thai` + `JetBrains Mono`), `Material Symbols Rounded`, Collapsible Navigation Rail (80px ↔ 256px), และสวิตช์ธีม Auto / Light / Dark
  - อัปเดต `tests/test_gui_sidebar.py` และรัน `python -m pytest -q -k gui` ผ่านครบ **219 passed**
- Commits: `60f941c` (login + ฐาน i18n), `badfc44` (ADC_INIT, /api/i18n, /api/settings/language, แปล 46 ข้อความ error ฝั่ง backend), `890be71` (แก้ flaky test fake_sleep), `6d9e186` (ลบ Oracle/GitHub login), `e054139`, `eedfc7d` (sync เอกสาร และ gate 3/4 wording), `fed6d2b` (README อังกฤษหลัก), `dab0da5` (handoff)
- ล่าสุด: `master` = `a548555` (merge ของ `chore/remove-dead-features`)
- pytest เต็มชุด (2026-11-18, หลังทุกการเปลี่ยนแปลง): 1401 passed, 6 skipped, 55 subtests passed
- ทดสอบเบราว์เซอร์พอร์ต 8766 แล้ว: UI และ error backend เป็นอังกฤษ, config จริงไม่ถูกแก้
- Restart GUI พอร์ต 8765 แล้ว (PID 15456, โค้ดใหม่, ADC_INIT และ /api/i18n ตอบปกติ)

## Files
- Core: `auto_dev_crew/i18n.py`, `i18n_routes.py`, `locales/en.json`, `static/i18n.js`
- gui.py: `_inject_adc_init`, `set_config_path`, route `/api/i18n`, `/api/settings/language`
- README: `README.md` (อังกฤษ), `README_TH.md` (ไทย)
- Handoff: `docs/HANDOFF.md`
- Plan: `docs/superpowers/plans/2026-11-18-bilingual-th-en.md`; spec: `docs/superpowers/specs/2026-11-18-bilingual-th-en-design.md`

## How to check
- `python -m pytest -q -p no:cacheprovider` (expect 1401 passed, 6 skipped)
- เปิดเว็บ http://127.0.0.1:8765/ แล้วสลับภาษาใน Settings (`#langSel`)
- restart: python -m auto_dev_crew.gui --port 8765

## Decisions (2026-11-18, user)
- Oracle Cloud dropped; use VPS or home PC + Cloudflare Tunnel.
- Simple mode (โหมดง่าย) removed completely.
- Pollinations is only an AI model provider here, not a hosting platform.
- Bilingual approach B: key = ข้อความไทย, `ui_language` ใน config.yaml (default `th`).
- AI prompts, logs, PR bodies stay Thai.
- Documentation: write English first, Thai afterward. GitHub README shows both languages.
- GitHub repo description (About) is in English and says what the program does.

## Summary
- สองภาษาใช้งานได้ทั้ง UI และเอกสาร; B1–B9 ปิดแล้ว
- เหลือ B10 (ผู้อ่านภาษาอังกฤษตรวจ) และ B11 (เทียบเอกสารทีละประโยค) ซึ่งต้องทำโดยคน/ทำเพิ่มภายหลัง
- ไม่มีระบบล็อกอินรหัสผ่านใน GUI แล้ว หน้า control ผูกกับ 127.0.0.1 และเข้าผ่าน SSH tunnel
