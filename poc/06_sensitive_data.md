# 06 — Sensitive Data Exposure

## Informasi Temuan
- **File:** Cookie settings, `insecure_crypt_storage_1.php`, `ba_pwd_attacks.php`
- **Kategori OWASP:** A02:2021 — Cryptographic Failures
- **CWE:** CWE-614 (Cookie Without Secure Flag) + CWE-312 (Cleartext Storage)
- **Security Level:** Semua level

## Deskripsi

### 6a. Cookie Session Tanpa Proteksi
```
Set-Cookie: PHPSESSID=mpovmqshuv10f3qr5e09tfab11; path=/
```
- ❌ **HttpOnly:** TIDAK diset → cookie bisa dibaca JavaScript (XSS → session hijack)
- ❌ **Secure:** TIDAK diset → cookie dikirim via HTTP plaintext
- ❌ **SameSite:** TIDAK diset → rentan CSRF

### 6b. Penyimpanan Secret di localStorage Tanpa Enkripsi
```javascript
// insecure_crypt_storage_1.php line 70
localStorage.secret = "<?php echo $secret;?>";  // Plaintext!
```

### 6c. Weak Password Hashing (MD5/SHA1)
Password user disimpan dengan hash MD5 tanpa salt (terlihat di source code password attack pages).

## Proof of Concept

### Cookie Flags
```
$ curl -sI http://localhost/login.php | grep Set-Cookie
Set-Cookie: PHPSESSID=...; path=/
```
Tidak ada `HttpOnly`, `Secure`, atau `SameSite`.

### localStorage Secret
Buka browser console di halaman `insecure_crypt_storage_1.php`:
```javascript
console.log(localStorage.secret);  // Menampilkan secret dalam plaintext
```

## Dampak
- Session hijacking via XSS + cookie theft
- MITM attack dapat mencuri session cookie (tanpa Secure flag)
- Secret user terekspos di client-side storage
- Password hash lemah → mudah di-crack dengan rainbow table

## CVSS v3.1 (Sementara)
| Metrik | Nilai |
|---|---|
| AV | Network (N) |
| AC | Low (L) |
| PR | None (N) |
| UI | Required (R) |
| S | Unchanged (U) |
| C | High (H) |
| I | None (N) |
| A | None (N) |
| **Vector** | CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:N/A:N |
| **Skor** | **6.5 (Medium)** |
