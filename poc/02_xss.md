# 02 — Cross-Site Scripting (Reflected + Stored)

## Informasi Temuan
- **File Reflected:** `xss_get.php:144`
- **File Stored:** `xss_stored_1.php:81,338`
- **Kategori OWASP:** A03:2021 — Injection (XSS)
- **CWE:** CWE-79 (Cross-Site Scripting)
- **Security Level:** Low (0)

## Deskripsi
### Reflected XSS
Aplikasi langsung menampilkan (echo) input user dari parameter GET tanpa sanitasi:

```php
// xss_get.php line 144 (VULNERABLE)
echo "Welcome " . xss($firstname) . " " . xss($lastname);
```

Pada security level `low`, fungsi `xss()` memanggil `no_check()` — tidak ada HTML encoding.

### Stored XSS
Entry blog disimpan ke database tanpa sanitasi output:

```php
// xss_stored_1.php line 81 (VULNERABLE - stored without sanitization)
$sql = "INSERT INTO blog (date, entry, owner) VALUES (now(),'" . $entry . "','" . $owner . "')";

// Line 338 (VULNERABLE - displayed without sanitization)
<td><?php echo $row->entry; ?></td>
```

## Proof of Concept

### Reflected XSS
**URL:**
```
http://localhost/xss_get.php?firstname=%3Cscript%3Ealert(1)%3C%2Fscript%3E&lastname=Test&form=submit
```

**Payload:** `<script>alert(1)</script>`

**Hasil:** Payload direfleksikan mentah di halaman — browser akan mengeksekusi JavaScript.

### Stored XSS
**POST ke `xss_stored_1.php`:**
```
entry=<script>alert(document.cookie)</script>&entry_add=on&blog=submit
```

**Hasil:** Payload tersimpan di database dan ditampilkan tanpa sanitasi setiap kali halaman blog diakses.

## Dampak
- Session hijacking via `document.cookie`
- Defacement halaman
- Keylogging, phishing form injection
- Serangan ke seluruh pengguna yang melihat blog (stored)

## CVSS v3.1 (Sementara)
| Metrik | Nilai (Reflected) | Nilai (Stored) |
|---|---|---|
| AV | Network (N) | Network (N) |
| AC | Low (L) | Low (L) |
| PR | None (N) | Low (L) |
| UI | Required (R) | Required (R) |
| S | Changed (C) | Changed (C) |
| C | Low (L) | Low (L) |
| I | Low (L) | Low (L) |
| A | None (N) | None (N) |
| **Skor** | **6.1 (Medium)** | **5.4 (Medium)** |
