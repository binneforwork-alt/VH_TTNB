# Marketing Dashboard 2027 – Viet Huong Group

Bảng điều khiển quản lý Marketing năm 2027 (giao diện tiếng Việt), một trang HTML tĩnh.

## Các trang
- **Tổng quan**: số liệu chính, roadmap 4 quý, phễu marketing thu gọn, tiến độ, ngân sách, KPI.
- **Phễu Marketing**: Ocean → Lead → KH tiềm năng → Hợp đồng, theo phễu trên Canva. Mỗi bước chuyển tầng có nội dung trọng tâm, cách làm, kênh, Marketing Materials, kế hoạch – ngân sách (tính từ chiến dịch gắn với bước), chiến dịch và KPI. Số lượng mỗi tầng và tỷ lệ chuyển đổi lấy từ KPI thực tế đã nhập.
- Kế hoạch tổng thể, Chiến dịch, Timeline, KPI Performance, Ngân sách, Báo cáo, Cài đặt.

## Dữ liệu
- Bản trên claude.ai dùng cơ sở dữ liệu của artifact; mở file `index.html` ở nơi khác thì dữ liệu lưu trong localStorage của trình duyệt.
- `seed.json` là dữ liệu **mẫu** (gắn nhãn "Mẫu"): chỉ gồm kế hoạch và mục tiêu, kết quả KPI và chi phí thực tế để trống.
- Lược đồ SQL (Supabase/PostgreSQL) xem trong trang Cài đặt.

## Chạy thử
```
python3 -m http.server 8000
# mở http://localhost:8000
```
