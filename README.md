# Scanner Check-in

Halaman scanner QR untuk check-in event. Scan dikirim ke webhook Automation Feishu Base.
Bisa dipakai offline: scan disimpan di HP dan dikirim saat internet kembali.

## File
- index.html : halaman scanner
- test.html : halaman uji webhook
- html5-qrcode.min.js : pembaca QR (disertakan agar bisa offline)
- sw.js, manifest.json, icon.svg : agar bisa dibuka offline dan dipasang di layar utama

## Pengaturan
URL webhook TIDAK ditulis di file ini.
Isi lewat menu Pengaturan di halaman scanner (tersimpan hanya di HP).

## Format data yang dikirim (POST, JSON)
{"action":"checkin","ticketId":"REG-001","scannedAt":"2026-12-04 10:00:00","device":"HP-1"}

Aksi "undo" dikirim ke URL webhook terpisah (batalkan check-in) dan hanya aktif di HP yang mengisi URL batal di Pengaturan.
