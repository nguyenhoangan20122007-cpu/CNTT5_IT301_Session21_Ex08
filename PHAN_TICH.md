PHAN TICH BAI 8 - DOANH THU THEO KHOANG NGAY

1. Mang cong don cua muoi ngay mau

Doanh thu: [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]
Mang cong don: [0, 42, 80, 131, 191, 266, 346, 393, 432, 487, 550]

Voi ngay 3 den 5, ma cu tinh prefix[5] - prefix[3] = 266 - 131 = 135. Ket qua nay thuc chat la doanh thu ngay 4 va ngay 5, tuc 60 + 75, bi bo mat ngay 3.

2. Doi khoang ngay sang chi so mang

Ngay 3 den het ngay 5 tuong ung voi revenue[2:5]. Do do lo = 2 va hi = 5.
Cong thuc tong quat la revenue[first_day - 1:last_day].
Tong doanh thu = prefix[last_day] - prefix[first_day - 1].

3. Nguyen nhan cac khoang mot ngay bang 0

Ma cu lay prefix[day] - prefix[day], nen ket qua luon bang 0.
Sau khi sua, period_total(prefix, 1, 1) tinh prefix[1] - prefix[0] = 42 - 0 = 42.

4. Kiem tra gioi han chi so

Voi 1 <= first_day <= last_day <= n, ta co first_day - 1 >= 0 va last_day <= n.
Mang prefix co n + 1 phan tu, cac chi so hop le tu 0 den n. Vi vay ca prefix[first_day - 1] va prefix[last_day] deu nam trong mang.
Khi first_day = 1, cong thuc su dung prefix[0], la gia tri 0.

5. Nguyen nhan cham va so phep cong

Dong prefix = build_prefix(revenue) nam ben trong vong lap answer_all la nguyen nhan. Moi cau hoi lai dung mang cong don tu dau.
Voi n = 20.000 ngay va q = 20.000 cau hoi, ma cu lap lai viec dung prefix 20.000 lan, can khoang n * q = 400.000.000 phep cong de tao cac mang cong don, chua tinh cac phep tinh phu.
Sau khi sua, build_prefix chi chay mot lan, can n = 20.000 phep cong. Moi cau hoi chi can mot phep tru, tong cong q = 20.000 phep tru.
Tong the: truoc sua O(n*q), sau sua O(n+q).

6. Sua doanh thu sau khi da dung mang cong don

Neu doanh thu mot ngay thay doi sau khi da tao prefix, mang prefix cu khong tu cap nhat. Cac cau tra loi tiep theo co the sai neu van dung mang cu. Can dung lai mang cong don tu du lieu moi.

7. Do phuc tap

Truoc khi sua: answer_all co do phuc tap O(n*q), boi vi dung lai prefix trong moi cau hoi.
Sau khi sua: answer_all co do phuc tap O(n+q), boi vi dung prefix mot lan O(n), sau do tra loi q cau hoi, moi cau O(1).
period_total co do phuc tap O(1).

8. Nam bo du lieu thu

Bo 1 - Mot ngay dau:
Du lieu: revenue = [42], queries = [(1, 1)]
Ket qua mong doi: ["Ngay 1 den 1: 42 trieu dong"]
Ket qua chay that: ["Ngay 1 den 1: 42 trieu dong"]

Bo 2 - Mot ngay cuoi:
Du lieu: revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63], queries = [(10, 10)]
Ket qua mong doi: ["Ngay 10 den 10: 63 trieu dong"]
Ket qua chay that: ["Ngay 10 den 10: 63 trieu dong"]

Bo 3 - Ca ky:
Du lieu: revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63], queries = [(1, 10)]
Ket qua mong doi: ["Ngay 1 den 10: 550 trieu dong"]
Ket qua chay that: ["Ngay 1 den 10: 550 trieu dong"]

Bo 4 - Hai ngay lien nhau:
Du lieu: revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63], queries = [(3, 4)]
Ket qua mong doi: ["Ngay 3 den 4: 111 trieu dong"]
Ket qua chay that: ["Ngay 3 den 4: 111 trieu dong"]

Bo 5 - Danh sach cau hoi rong:
Du lieu: revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63], queries = []
Ket qua mong doi: []
Ket qua chay that: []

Ket qua kiem thu: 5 passed in 0.15s.
