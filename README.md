# QLMT – Quản lý môi trường KCN Sông Mây

Repository triển khai website nội bộ phục vụ công tác quản lý môi trường tại KCN Sông Mây.

## Trạng thái hiện tại

- `index.html`: phiên bản giao diện thử nghiệm ban đầu, chạy trực tiếp trên trình duyệt.
- Có các phân hệ: Tổng quan; Công việc Phòng Môi trường; Doanh nghiệp; Vận hành XLNT; Quan trắc tự động; Kiểm tra, giám sát; Sự cố môi trường; Hồ sơ – văn bản; Cây xanh – cảnh quan; Báo cáo – thống kê; Cấu hình và dữ liệu.
- Phiên bản hiện tại lưu dữ liệu bằng `localStorage` trên trình duyệt đang sử dụng. Dữ liệu không tự đồng bộ giữa nhiều người dùng hoặc máy tính.

**Lưu ý:** Đây mới là bản giao diện/prototype. Không nhập hồ sơ chính thức, dữ liệu mật hoặc thông tin nhạy cảm của doanh nghiệp vào phiên bản này. Chưa triển khai đăng nhập, phân quyền và cơ sở dữ liệu dùng chung.

## Kiến trúc triển khai đã định hướng

- Frontend: React + TypeScript.
- Backend: Supabase (PostgreSQL, Auth và Storage).
- Phân quyền dự kiến: Quản trị hệ thống, Ban Giám đốc/Quản lý, Nhân viên và Người xem.
- Phạm vi sử dụng: nội bộ Công ty CP Phát triển KCN Sông Mây.
- Repository này độc lập, không thay đổi website hoặc repository QLVH.

## Chạy bản giao diện hiện tại

Có thể mở trực tiếp `index.html` bằng trình duyệt hoặc bật GitHub Pages theo hướng dẫn bên dưới.

## Triển khai GitHub Pages

1. Mở repository **Settings → Pages**.
2. Trong **Build and deployment**, chọn **Source: GitHub Actions**.
3. Đẩy commit lên nhánh `main`; workflow trong `.github/workflows/pages.yml` sẽ triển khai website.
4. Sau khi workflow hoàn tất, truy cập: https://anhthanhkcnsm.github.io/QLMT/

GitHub Pages chỉ lưu trữ frontend tĩnh, không thay thế cơ sở dữ liệu hoặc máy chủ xác thực.

## Các bước tiếp theo

1. Chuyển giao diện prototype sang React + TypeScript.
2. Tạo dự án Supabase và cấu hình biến môi trường; không đưa khóa bí mật/service-role key vào repository.
3. Xây dựng bảng dữ liệu, đăng nhập, phân quyền theo vai trò và chính sách Row Level Security (RLS).
4. Bổ sung lưu trữ hồ sơ/tệp đính kèm, nhật ký thao tác, sao lưu và kiểm thử phục hồi.
5. Kiểm thử nghiệp vụ trước khi đưa vào sử dụng nội bộ.

