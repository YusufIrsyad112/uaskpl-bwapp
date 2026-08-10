# 04 — Broken Authentication

## Informasi Temuan
- **File:** `ba_insecure_login_1.php:137`
- **Kategori OWASP:** A07:2021 — Identification & Authentication Failures
- **CWE:** CWE-287 (Improper Authentication) + CWE-798 (Hardcoded Credentials)
- **Security Level:** Low (0)

## Deskripsi
Aplikasi menggunakan kredensial yang di-hardcode dalam source code untuk verifikasi login, tanpa mekanisme rate-limiting:

```php
// ba_insecure_login_1.php line 137 (VULNERABLE)
if($_POST["login"] == "tonystark" && $_POST["password"] == "I am Iron Man")
{
    $message = "<font color=\"green\">Successful login! You really are Iron Man :)</font>";
}
```

Kredensial ditampilkan di halaman sebagai hint: `tonystark` / `I am Iron Man` (dalam font putih — "tersembunyi" tapi bisa di-inspect).

## Proof of Concept

### POST Request
```
POST /ba_insecure_login_1.php HTTP/1.1
Host: localhost

login=tonystark&password=I am Iron Man&form=submit
```

### Hasil
```
Successful login! You really are Iron Man :)
```

## Analisis Tambahan
- **Tidak ada rate limiting:** Attacker bisa brute-force tanpa batasan
- **Password plaintext di source code:** `I am Iron Man` terbaca jelas
- **Hint di halaman login:** `tonystark` dan `I am Iron Man` ditampilkan di label dengan `color="white"` (tersembunyi dari user biasa, tapi terlihat di source HTML)

## Dampak
- Akses tidak sah ke akun dengan kredensial hardcoded
- Tidak ada mekanisme lockout → brute-force dimungkinkan
- Kredensial tersimpan di source code → bocor saat code review/repo publik

## CVSS v3.1 (Sementara)
| Metrik | Nilai |
|---|---|
| AV | Network (N) |
| AC | Low (L) |
| PR | None (N) |
| UI | None (N) |
| S | Unchanged (U) |
| C | High (H) |
| I | High (H) |
| A | None (N) |
| **Vector** | CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N |
| **Skor** | **9.1 (Critical)** |
