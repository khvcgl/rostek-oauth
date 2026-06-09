# RosteK — Auth confirm sayfası + e-posta şablonu

Kullanıcı kayıt e-postasındaki onay linkine basınca açılan **markalı statik sayfa** + Supabase Auth **confirm-signup e-posta şablonu**. WalleK `oauth-consent/` paraleli (CCE/WalleK #confirm-page-S243). Palet: cream `#fdf9f0` / green `#006e28`, deep-link `rostek://`.

## Dosyalar
- `confirmed.html` — onay sonrası açılan landing (✓ + RosteK logo + "Uygulamayı Aç" `rostek://` + 600ms oto-açma). **Site URL hedefi.**
- `confirm-email.html` — Supabase Auth > Email Templates > **Confirm signup** kutusuna yapıştırılacak markalı şablon. `{{ .ConfirmationURL }}` AYNEN kalmalı.
- `rostek-icon.png` — `confirmed.html`'in referansı (aynı dizinde yayınlanmalı).

## Deploy (Emrah — bunlar Dashboard/GitHub, otonom yapılmadı)
1. **GitHub Pages:** bu klasörü Pages-aktif bir repoya koy (öneri `khvcgl.github.io/rostek-oauth/`) → `confirmed.html` + `rostek-icon.png` aynı dizinde. WalleK örneği: `https://khvcgl.github.io/wallek-oauth/confirmed.html`.
2. **Supabase > Auth > URL Configuration > Site URL** → yayınlanan link (örn. `https://khvcgl.github.io/rostek-oauth/confirmed.html`). Redirect allow-list'e de ekle.
3. **Supabase > Auth > Email Templates > Confirm signup** → `confirm-email.html` içeriğini yapıştır (`{{ .ConfirmationURL }}` korunur).

> NOT: Bu klasör app bundle'ına GİRMEZ (src/ dışı) — yalnız web deploy kaynağı.
