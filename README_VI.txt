VANLAISTU08 LEGAL HUB PRO 2027 – V1.0
Web app/PWA tra cứu pháp luật đa lĩnh vực.

CÁCH CHẠY NHANH
- Giải nén ZIP.
- Mở index.html bằng Chrome/Edge để sử dụng các chức năng giao diện.
- Để cài như ứng dụng PWA và dùng cache offline, đưa toàn bộ thư mục lên GitHub Pages hoặc web hosting HTTPS.
- Trên Chrome/Edge: mở website đã host, chọn Install app/Cài đặt ứng dụng.

CHỨC NĂNG V1.0
- Tra cứu theo số hiệu, từ khóa, lĩnh vực, loại văn bản, tình trạng hiệu lực.
- Tạo truy vấn tới các miền nguồn: vbpl.vn, vanban.chinhphu.vn, congbao.chinhphu.vn, phapdien.moj.gov.vn.
- Tìm kiếm cập nhật: mới ban hành, sắp có hiệu lực, hết hiệu lực/bãi bỏ, sửa đổi/bổ sung, QCVN/TCVN.
- Tra cứu quan hệ văn bản: truy vấn sửa đổi, bổ sung, thay thế, bãi bỏ, văn bản hợp nhất.
- So sánh hai đoạn văn bản theo từng dòng (diff).
- Lưu truy vấn trên thiết bị, nhập/xuất JSON.
- PWA cache vỏ ứng dụng; giao diện responsive máy tính/điện thoại.

GIỚI HẠN QUAN TRỌNG
- V1.0 chưa có API chính thức được cấp quyền để đồng bộ dữ liệu VBPL/NDXP trực tiếp.
- Tra cứu web sử dụng truy vấn tìm kiếm theo miền website chính thức; kết quả tìm kiếm là bước tìm nguồn, không phải bản ghi pháp lý đã xác thực.
- Phải mở trang nguồn và kiểm tra toàn văn, số hiệu, ngày ban hành, hiệu lực, sửa đổi/thay thế và điều khoản chuyển tiếp.
- Không tự động kết luận văn bản hết hiệu lực hoặc bị thay thế.
- Chức năng so sánh chỉ xử lý nội dung người dùng dán vào, không tự tải toàn văn hai văn bản.
- Không có dữ liệu mẫu giả mạo hiệu lực văn bản.
- Không lưu token hoặc thông tin xác thực API trong localStorage. Cấu hình kết nối chính thức cần backend bảo mật.

NGUỒN ƯU TIÊN
1. https://vbpl.vn/ – Cơ sở dữ liệu quốc gia về pháp luật.
2. https://vanban.chinhphu.vn/ – Cổng văn bản Chính phủ.
3. https://congbao.chinhphu.vn/ – Công báo Chính phủ.
4. https://phapdien.moj.gov.vn/ – Bộ pháp điển.
5. Cổng Bộ/ngành, địa phương và tổ chức công bố QCVN/TCVN có thẩm quyền.

ĐỊNH HƯỚNG V2
- Đọc tài liệu kết nối chính thức theo Quyết định 2397/QĐ-BTP và triển khai adapter API/NDXP khi được cấp endpoint/quyền truy cập.
- Backend, database, lịch đồng bộ, log nguồn, checksum và lịch sử trạng thái.
- Mỗi văn bản có timeline hiệu lực, văn bản sửa đổi/bãi bỏ/thay thế, phạm vi điều khoản bị tác động và căn cứ nguồn.
- Cảnh báo văn bản mới/sắp hiệu lực/sắp hết hiệu lực theo lĩnh vực theo dõi.
- Tìm kiếm toàn văn OCR/PDF, so sánh phiên bản tự động.
- Phân quyền quản trị và sao lưu dữ liệu.
