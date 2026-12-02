---
name: lam-ro-net-de-v2
description: Lam ro net, khu bong mo va chuyen anh chup de bai, de thi, phieu bai tap thanh file PDF chuan in an, giu nguyen 100% bo cuc, phong chu, cong thuc toan va hinh ve nhung dam, sac net hon nhu van ban in, dong thoi tu kiem tra 2 lop va hieu chinh chat luong truoc khi hoan thanh. Su dung khi nguoi dung goi lam ro net de v2, lam-ro-net-de-v2, hoac gui anh chup de bai/tai lieu mo toi va yeu cau lam ro net, lam dam chu, scan dep, hoac xuat thanh file PDF de in.
---

# Lam Ro Net De Bai Tu Anh Chup Thanh PDF (v2)

Skill nay xu ly truc tiep anh chup de thi, de cuong, phieu bai tap de tao ra file PDF sach se, nen trang tinh, chu den dam va sac net nhu ban in goc ma khong lam thay doi bo cuc, phong chu, cong thuc hay hinh ve hinh hoc, kem theo quy trinh tu kiem tra 2 lop (tu dong do chi so anh + doi chieu hinh anh tung trang) truoc khi tra ket qua.

## Khi Nao Su Dung

- Nguoi dung goi ten skill `lam ro net de v2` hoac `lam-ro-net-de-v2`.
- Nguoi dung tai len mot hoac nhieu anh chup de bai, de thi, bai tap va yeu cau lam ro net, khu bong toi, lam dam chu hoac chuyen thanh file PDF.
- Nguoi dung muon chuan hoa anh chup tai lieu bi mo, thieu sang, nghieng lech thanh ban PDF chuan kho A4 de in an hoac luu tru.

## Nguyen Tac Xu Ly Cot Loi

- **Giu nguyen anh goc da phuc che, khong go lai van ban:** Tuyet doi khong dung OCR de danh may lai de bai vi se lam sai lech phong chu, khoang cach dong, cong thuc toan hoc va hinh ve hinh hoc.
- **Lam phang anh sang va khu nhieu mem:** Loai bo bong dien thoai, nen giay xam/vang va nhieu hat truoc khi tang do tuong phan de giu tron ven dau thanh dieu tieng Viet, dau cham, dau tru, so mu va net ve manh.
- **Tang do dam co kiem soat (Anti-aliased Print Tone):** Su dung duong cong muc xam lien tuc ket hop lam day net vi mo thay vi nguong nhi phan cung (hard threshold) de chu vua dam hon nhu muc in laser vua khong bi rang cua hay bet net.
- **Bat buoc tu kiem tra truoc khi hoan thanh:** Khong bao gio tra ngay file PDF khi chua qua buoc tu kiem tra chat luong tung trang va xac minh toan ven tep PDF.

## Quy Trinh Thuc Hien

### Buoc 1: Tai Script Xu Ly Anh

Goi `skills:get_skill_resources` voi `name="user:lam-ro-net-de-v2"` va `filenames=["scripts/enhance_exam_pdf.py"]` de lay ma nguon xu ly anh va tu kiem tra chuan.

### Buoc 2: Kiem Tra Anh Dau Vao Va Thu Tu Trang

- Xac dinh tat ca tep anh nguoi dung da tai len trong phien lam viec (`.jpg`, `.jpeg`, `.png`, `.webp`) hoac cac trang anh trich xuat tu file PDF mo.
- Neu co nhieu trang, sap xep dung thu tu trang theo ten tep hoac so trang in tren de bai truoc khi ghep PDF.

### Buoc 3: Chay Pipeline Phuc Che Va Tu Kiem Tra Dinh Luong

Chay ham `images_to_crisp_pdf(...)` trong `enhance_exam_pdf.py` bang Python. Script se tu dong:

1. Xu ly lam phang anh sang, khu nhieu, lam net va tang do dam chu.
2. **Tu kiem tra dinh luong tung trang (`process_page_with_self_check`):** Do ty le nen trang (`bg_white_ratio`), mat do va do den net muc (`ink_ratio`, `dark_ink_median`), va nguy co cat sat mep chu (`border_ink_ratio`). Neu phat hien loi (nen con xam, chu con nhat, net bi bet hoac le bi cat sat), script tu dong tinh chinh tham so va chay lai 1 lan cho trang do.
3. Xuat tung anh so sanh goc vs. sau xu ly (`preview_compare_page_1.png`, `preview_compare_page_2.png`, ...) va kiem tra toan ven tep PDF dau ra (`verify_output_pdf`).

Cac tham so co the tuy chinh thu cong khi can:

- `boldness` (mac dinh `0.32`, dai `0.0` den `0.55`): Tang len `0.40 - 0.50` neu chu in goc qua nhat hoac net manh; giam xuong `0.15 - 0.25` neu chu goc da dam san hoac co nhieu chu nho sat nhau.
- `white_point` (mac dinh `226`): Giam xuong `210 - 220` neu nen giay van con hoi xam; tang len `235` neu de bai co hinh ve to bong mo can giu lai.
- `black_point` (mac dinh `138`): Tang len `150 - 165` neu net chu bi mo nhat can keo ve den dam hon.
- `auto_crop` (mac dinh `True`): Tu dong can chinh phoi canh neu chup thay ro vien ban xung quanh to giay; dat `False` neu anh da duoc cat sat mep giay.

### Buoc 4: Tu Kiem Tra Doi Chieu Hinh Anh Truoc Khi Hoan Thanh (Bat Buoc)

Truoc khi gui ket qua cho nguoi dung, phai thuc hien 1 luot tu kiem tra toan dien tren bao cao JSON va tat ca tep anh `preview_compare_page_*.png`:

1. **Kiem tra bao cao dinh luong:** Xac nhan `pdf_verification.valid == true`, du so trang (`page_count` khop so anh dau vao), va trang thai cac trang deu dat `PASS` (khong con canh bao `WARN`).
2. **Kiem tra truc quan tung trang (`preview_compare_page_1.png`, ...):** Doi chieu anh ben trai (goc) va ben phai (ket qua) de dam bao 4 tieu chi:
   - **Khong mat noi dung:** Con nguyen tieu de, so thu tu cau, le tren/duoi/trai/phai va cac dap an A, B, C, D.
   - **Chu dam va tach net:** Chu den dam ro nhu in laser, cac dau thanh dieu tieng Viet (`a, a, e, o, o, u`, dau hoi/nga/nang) khong bi mat hay dinh bet.
   - **Cong thuc va hinh ve nguyen ven:** Phan so, dau can, so mu, chi so duoi, ky hieu goc va duong net dut trong hinh hoc van ro rang, khong bi dut doan.
   - **Nen sach chuan in:** Nen giay trang dong nhat, khong con vet bong toi hay nhieu hat.
3. **Tu sua loi 1 lan neu chua dat:** Neu phat hien bat ky trang nao bi cat le, nhat chu, xam nen hoac mat net manh trong hinh ve, tu dong dieu chinh tham so rieng cho trang do, xuat lai file PDF va kiem tra lai 1 lan nua truoc khi ket thuc.

### Buoc 5: Xuat Tep PDF Va Xac Nhan Ket Qua Tu Kiem Tra

- Tra ve tep PDF chuan kho A4 300 DPI cho nguoi dung.
- Kem tom tat ngan gon gom: so trang da xu ly, cac dieu chinh da ap dung (neu co) va xac nhan da hoan tat buoc tu kiem tra chat luong truoc khi xuat ban.

## Luu Y Tranh Loi Thuong Gap

- **Khong bo qua trang sau:** Khi xu ly de thi nhieu trang, phai kiem tra tat ca `preview_compare_page_1.png` den trang cuoi, khong chi xem moi trang 1 vi anh chup cac trang sau thuong co goc nghieng hoac anh sang khac nhau.
- **Bao toan net ve hinh hoc manh:** Voi de toan hinh hoc co duong net dut hoac ky hieu goc nho, uu tien giu `boldness` o muc vua phai (`0.25 - 0.35`) va `black_point` khoang `145` de cac net manh khong bi xoa mo.
