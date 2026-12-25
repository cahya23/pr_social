PR.SOCIAL — by Budi Hertanto
================================

Install dependensi (sekali saja, di Termux):
  pkg install python -y
  pip install rich requests
  pip install pysocks        (hanya kalau pakai proxy SOCKS5)

Jalankan tanpa proxy:
  unset PR_SOCIAL_PROXY
  python run.py

Jalankan dengan proxy:
  python run.py --proxy "http://user:pass@host:3128"
  python run.py --proxy "socks5://host:1080"

Keluar:
  Dashboard: q / Esc / Ctrl+C
  Prompt cookie: ketik exit lalu Enter

PENTING: ekstrak dan jalankan dari home Termux, bukan folder Download:
  mkdir -p ~/pr_social
  cd ~/pr_social
  python -m zipfile -e ~/storage/downloads/pr_social_so_aarch64_py314.zip .
  python run.py
  (Android menolak memuat file .so dari shared storage/Download.)

Catatan:
  File .so ini terikat arsitektur CPU dan versi Python saat build.
  Pembeli harus memakai Termux aarch64 dengan versi Python yang sama
  (cek: python --version).
