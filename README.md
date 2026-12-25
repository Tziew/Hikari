# WINDOWS - Hikari

PowerShell

$B = "C:\hk\dist"
$bom = New-Object Text.UTF8Encoding($true)

# ---------- WINDOWS ----------
$rw = @'
================================================================
 HIKARI STUDIO - GO PRO VINH VIEN
 HE DIEU HANH: WINDOWS 10 / 11 (64-BIT)
 Goi: windows-v1.0   |   Test tren app: v5.9.3
================================================================

Doc het muc 1 va 2 truoc khi lam. Moi buoc deu co buoc
kiem chung; lam sai thu tu se hong.

MUC LUC
 1. Kiem tra dieu kien
 2. Canh bao va sao luu
 3. Cai dat (5 buoc)
 4. Kiem chung ket qua
 5. Su dung hang ngay
 6. Khi app cap nhat ban moi
 7. Xu ly su co theo ma loi
 8. Go sach (rollback)
 9. Cach hoat dong
 10. FAQ
 11. Ghi chu phap ly

----------------------------------------------------------------
1. KIEM TRA DIEU KIEN
----------------------------------------------------------------
Chay trong PowerShell (khong can Admin) va doi chieu:

  [Environment]::Is64BitOperatingSystem
  (Get-CimInstance Win32_OperatingSystem).Caption
  Test-Path "C:\Program Files\Hikari Studio\core\app\ui\release_manifest.json"

Phai duoc: True / Windows 10 hoac 11 / True.
Neu dong thu 3 ra False: app cai o cho khac. Tim bang:

  Get-ChildItem C:\ -Filter "release_manifest.json" -Recurse -Depth 6 -EA SilentlyContinue

Roi sua bien APP trong install.bat, uninstall.bat, run.bat,
patch_manifest.ps1, make_shortcut.ps1 cho dung.

Tat Defender cho thu muc lam viec (chi de do phien):

  Add-MpPreference -ExclusionPath "C:\hk\crack"

----------------------------------------------------------------
2. CANH BAO VA SAO LUU
----------------------------------------------------------------
- Sao luu du an dang do. Binh thuong khong mat, nhung cu sao luu.
- KHONG mo x64dbg / Process Hacker / IDA khi app dang chay:
  app co phat hien cong cu debug va bao tamper.
- App cap nhat gan nhu hang ngay. Ban moi co the lam vo goi.
- Day la ban dung ca nhan, khong ban lai.

----------------------------------------------------------------
3. CAI DAT
----------------------------------------------------------------
Buoc 1: Giai nen goi nay ra thu muc CO DINH, vi du C:\hk\crack
        Khong chay truc tiep trong khung xem ZIP cua Windows.
        Khong dat trong thu muc co dau cach o cuoi ten.

Buoc 2: Kiem tra du file canh install.bat:
        shim\__init__.py, patch_manifest.ps1, make_shortcut.ps1

Buoc 3: Nhay dup install.bat -> bam Yes o hop UAC.

Buoc 4: Doi den khi hien dong "XONG." (khoang 5-10 giay).

Buoc 5: Ngoai Desktop xuat hien shortcut "Hikari Studio (Pro)".

install.bat lam dung 7 viec, theo thu tu:
  1 kill hikaristudio / hikari_guard / launcher
  2 sao luu .pyd, manifest, guard vao backup\
  3 doi ten hikari_guard.exe -> .off
  4 doi ten hikari_license_guard.pyd -> .off
  5 dat package hikari_license_guard\__init__.py
  6 cap nhat hash shim vao release_manifest.json
  7 tao shortcut Desktop goi run.bat

----------------------------------------------------------------
4. KIEM CHUNG KET QUA
----------------------------------------------------------------
Chay:

  Test-Path "C:\Program Files\Hikari Studio\core\app\ui\hikari_license_guard.pyd"
  Test-Path "C:\Program Files\Hikari Studio\core\app\ui\hikari_license_guard\__init__.py"
  Test-Path "C:\Program Files\Hikari Studio\core\hikari_guard.exe"

Phai ra: False / True / False.

Sau do bam shortcut. Ket qua dung:
  - Khong hien hop thoai nhap key
  - Khong hien hop thoai "Bao ve toan ven"
  - Tieu de khong con chu "Dung thu", khong dem ngay
  - Mo License info thay ghi Pro

Neu sai mot trong cac muc tren, xem muc 7.

----------------------------------------------------------------
5. SU DUNG HANG NGAY
----------------------------------------------------------------
Chi bam shortcut "Hikari Studio (Pro)". Khong dung icon goc.
Shortcut goi run.bat: tat guard roi mo core\hikaristudio.exe.
Tat app bang nut X binh thuong.

----------------------------------------------------------------
6. KHI APP CAP NHAT BAN MOI
----------------------------------------------------------------
1) De app cap nhat (hoac tai Setup moi va cai de).
2) Chay lai install.bat.
3) Neu van hien "Bao ve toan ven": xoa file
   core\app\ui\hikari_license_guard.pyd roi chay lai install.bat.
4) Neu app bao thieu thuoc tinh: xem muc 7 ma [E].

----------------------------------------------------------------
7. XU LY SU CO THEO MA LOI
----------------------------------------------------------------
[A] Van hien hop thoai nhap key
    Nguyen nhan: .pyd chua bi doi ten.
    Sua: doi ten hikari_license_guard.pyd -> .pyd.off, mo lai app.

[B] Hien "Bao ve toan ven"
    Nguyen nhan: guard con song hoac shortcut tro sai.
    Sua: doi ten core\hikari_guard.exe -> .off.
         Kiem tra shortcut: Target phai la run.bat, khong phai
         Hikari Studio.exe.

[C] App bat len roi tat ngay
    Sua: chay uninstall.bat ve trang thai goc. Sau do dung tam
         bang reset_trial.bat va bao lai.

[D] Bao "Thieu thuoc tinh" / traceback
    Sua: mo shim\__init__.py, them ham bi thieu tra ve True
         (hoac dict rong), chay lai install.bat.

[E] Het 3 ngay du khong biet vi sao
    Sua: chay reset_trial.bat truoc moi lan mo app. Trial cap
         lai 3 ngay, khong bao gio het.

[F] Shortcut bi xoa
    Sua: chay lai make_shortcut.ps1 bang PowerShell.

[G] Muon ve hoan toan ban goc
    Sua: chay uninstall.bat.

----------------------------------------------------------------
8. GO SACH (ROLLBACK)
----------------------------------------------------------------
Chay uninstall.bat, bam Yes.

No se: xoa package shim, phuc hoi .pyd, phuc hoi manifest,
phuc hoi guard, xoa shortcut.
Du lieu, du an, kho giong, tu dien giu nguyen.

----------------------------------------------------------------
9. CACH HOAT DONG
----------------------------------------------------------------
App bao ve bang: license ky Ed25519 (khong keygen duoc, server
gia cung khong du), license.dat ma hoa DPAPI, registry
LicenseClock chong lui dong ho, manifest SHA256 + guard
watchdog, chong debug va chong inject Python.

Cach go:
 - Doi ten .pyd: Python uu tien .pyd hon .py, buoc nay bat buoc
 - Dat package tra Pro cho moi ham app goi, co __getattr__ du phong
 - Cap nhat hash shim vao manifest
 - Tat guard, chay thang core\hikaristudio.exe

----------------------------------------------------------------
10. FAQ
----------------------------------------------------------------
H: Co patch file exe khong?
D: Khong. Chi thay module nen de phuc hoi va de cap nhat hon.

H: Mat du an khong?
D: Khong. Du an nam ngoai vung cai dat.

H: Offline dung duoc khong?
D: Phan license khong can mang. Tinh nang cloud (dich AI, tai
   phim, TTS) van can mang.

H: Chay tren may khac duoc khong?
D: Phai chay install.bat tren may do.

H: Dung chung voi key that duoc khong?
D: Khong. Shim tra Pro bat ke key. Muon dung key that thi
   chay uninstall.bat truoc.

----------------------------------------------------------------
11. GHI CHU PHAP LY
----------------------------------------------------------------
Script: MIT. Phan mem Hikari Studio: ban quyen tac gia goc.
Dung cho muc dich ca nhan, hoc tap.
'@
[IO.File]::WriteAllText("$B\windows\README-WINDOWS.txt", $rw, $bom)

"Da viet README Windows: " + (Get-Item "$B\windows\README-WINDOWS.txt").Length + " bytes"

