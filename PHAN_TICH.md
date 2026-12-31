PHAN TICH BAI 8 - DOANH THU THEO KHOANG NGAY

1. Mang cong don cua muoi ngay mau

Doanh thu: [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]
Mang cong don: [0, 42, 80, 131, 191, 266, 346, 393, 432, 487, 550]

2. Loi 1: Cong thuc tinh tong khoang ngay bi lech

Ma cu tinh prefix[last_day] - prefix[first_day], nen bi bo mat doanh thu cua ngay first_day.
Vi du ngay 3 den 5: prefix[5] - prefix[3] = 266 - 131 = 135. Ket qua nay chi gom ngay 4 va ngay 5, tuc 60 + 75, bi bo mat ngay 3 la 51.
Vi tri danh dau sua trong code: [DA SUA LOI 1] tai ham period_total.
Cong thuc dung: prefix[last_day] - prefix[first_day - 1].
Voi ngay 3 den 5: prefix[5] - prefix[2] = 266 - 80 = 186.

3. Loi 2: Dung lai mang cong don trong moi cau hoi

Ma cu dat lenh build_prefix(revenue) ben trong vong lap xu ly queries. Vi vay moi cau hoi lai dung lai mang cong don tu dau.
Vi tri danh dau sua trong code: [DA SUA LOI 2] tai ham answer_all.
Cach sua: dua build_prefix(revenue) ra truoc vong lap, chi dung mot lan cho tat ca cau hoi.

4. Kiem tra chi so

Ngay first_day den last_day tuong ung voi revenue[first_day - 1:last_day].
Voi 1 <= first_day <= last_day <= n, chi so first_day - 1 va last_day deu hop le trong mang prefix co n + 1 phan tu.
Khi first_day = 1, cong thuc su dung prefix[0] = 0.

5. Nam bo du lieu thu

Bo 1 - Ngay dau tien:
revenue = [42], queries = [(1, 1)]
Ket qua mong doi: ["Ngay 1 den 1: 42 trieu dong"]
Ket qua thuc te: ["Ngay 1 den 1: 42 trieu dong"]

Bo 2 - Ngay cuoi cung:
revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63], queries = [(10, 10)]
Ket qua mong doi: ["Ngay 10 den 10: 63 trieu dong"]
Ket qua thuc te: ["Ngay 10 den 10: 63 trieu dong"]

Bo 3 - Toan bo ky:
revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63], queries = [(1, 10)]
Ket qua mong doi: ["Ngay 1 den 10: 550 trieu dong"]
Ket qua thuc te: ["Ngay 1 den 10: 550 trieu dong"]

Bo 4 - Hai ngay lien tiep:
revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63], queries = [(3, 4)]
Ket qua mong doi: ["Ngay 3 den 4: 111 trieu dong"]
Ket qua thuc te: ["Ngay 3 den 4: 111 trieu dong"]

Bo 5 - Danh sach cau hoi rong:
revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63], queries = []
Ket qua mong doi: []
Ket qua thuc te: []

6. Do phuc tap

Truoc khi sua: O(n*q), vi mang cong don bi dung lai q lan, moi lan ton O(n).
Sau khi sua: O(n+q), vi dung mang cong don mot lan O(n), moi cau hoi tra loi O(1).
Bo nho phu: O(n) cho mang cong don va O(q) cho danh sach ket qua.

7. Ket qua kiem thu

Chay lenh: pytest -q
Ket qua: 5 passed.
