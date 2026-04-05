# KẾ HOẠCH THỰC HIỆN DỰ ÁN (Plan)
**Dự án: Hệ thống Quản lý Nhà trọ - Phiên bản UI Demo**
**AI Agent: Antigravity**

## 1. Phân tích Yêu cầu (Analysis)
- **Nguồn thiết kế**: Link Figma phần 2.1 (ylVfV... - Website Quản lý nhà trọ).
- **Phân hệ chính**: Dashboard (Kiệt), Phòng (Thành), Thu - Chi (VaRi), Hóa đơn (Quân), Nhà trọ (Quỳnh).
- **Yêu cầu kỹ thuật**: HTML5, CSS3 (Slate & Blue System), JavaScript (Chuyển hướng trang).

## 2. Các giai đoạn triển khai (Timeline)
- **Giai đoạn 1**: Thiết lập kết nối **Figma MCP Server** để đồng bộ màu sắc và icon.
- **Giai đoạn 2**: Code khung Layout Sidebar và Header đồng bộ cho toàn bộ 11 trang.
- **Giai đoạn 3**: Phát triển chi tiết các module riêng biệt cho từng thành viên nhóm.
- **Giai đoạn 4**: **Preview Code** và thực hiện **Test Debug** để tinh chỉnh giao diện nền trắng, chú thích tool.

## 3. Danh sách màn hình (Pages)
1. `index.html` - [Kiệt] Dashboard tổng quan tài chính.
2. `rooms.html` - [Thành] Quản lý trạng thái thuê/trống.
3. `transactions.html` - [VaRi] Nhật ký dòng tiền hàng ngày.
4. `invoices.html` - [Quân] Quản lý danh sách hóa đơn.
5. `properties.html` - [Quỳnh] Quản lý đa cơ sở nhà trọ.
(Các trang phụ trợ: Người thuê, Công nợ, Hợp đồng, Báo cáo, Nhân sự, Cài đặt).

## 4. Kiểm tra & Bàn giao (QA)
- Check tính đồng bộ giữa các liên kết Menu.
- Check độ tương đồng 100% so với Figma phần 2.1.
- Lưu trữ lịch sử Chat với AI Agent để làm bằng chứng thực hiện.
