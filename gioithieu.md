Mình đã đọc readme.md. Đây là phần giới thiệu dữ liệu Dry Bean Dataset.
Dataset này dùng cho bài toán phân loại hạt đậu khô. Dữ liệu gồm 13,611 mẫu, mỗi mẫu là một hạt đậu được chụp bằng camera độ phân giải cao, sau đó trích xuất đặc trưng bằng xử lý ảnh.
Thông tin chính:
Tên dữ liệu: Dry Bean Dataset
Bài toán: Classification
Số mẫu: 13,611
Số thuộc tính: 17
Không có giá trị thiếu
Cột cuối cùng là nhãn lớp
Có 7 loại đậu:Seker
Barbunya
Bombay
Cali
Dermosan
Horoz
Sira

Dữ liệu có 16 đặc trưng đầu vào, chủ yếu mô tả kích thước và hình dạng hạt đậu, ví dụ:
Area: diện tích vùng hạt đậu
Perimeter: chu vi
MajorAxisLength: độ dài trục chính
MinorAxisLength: độ dài trục phụ
AspectRatio: tỉ lệ giữa trục chính và trục phụ
Eccentricity: độ lệch tâm
ConvexArea: diện tích bao lồi
EquivDiameter: đường kính tương đương
Extent, Solidity, Roundness, Compactness
ShapeFactor1 đến ShapeFactor4
Tóm lại, đây là bộ dữ liệu dạng bảng được tạo từ ảnh hạt đậu, dùng để huấn luyện mô hình học máy phân loại hạt đậu thành 7 nhóm dựa trên các đặc trưng hình học. Lưu ý: dòng tiếng Việt đầu file đang bị lỗi mã hóa, nhưng ý chính là: dữ liệu nằm ở sheet còn lại, cột cuối cùng là cột nhãn.


Mình đã đọc sơ qua file CSV trong data:
File: data/D03 - Dry_Bean_Dataset - Copy.csv
Dữ liệu đúng như README mô tả:
Số dòng dữ liệu: 13,611
Số cột: 17
Cột cuối: Class là nhãn phân loại
Có 16 cột đặc trưng số và 1 cột nhãn
File dùng dấu ; để ngăn cách cột
Số thập phân dùng dấu phẩy ,, ví dụ 610,291
Các cột gồm:
Area
Perimeter
MajorAxisLength
MinorAxisLength
AspectRation
Eccentricity
ConvexArea
EquivDiameter
Extent
Solidity
roundness
Compactness
ShapeFactor1
ShapeFactor2
ShapeFactor3
ShapeFactor4
Class
Phân bố các lớp:
BARBUNYA   1322
BOMBAY      522
CALI       1630
DERMASON   3546
HOROZ      1928
SEKER      2027
SIRA       2636
Một vài lưu ý nhỏ cho lúc xử lý bằng Python:
Khi đọc bằng pandas nên dùng sep=';'.
Vì số thập phân dùng dấu phẩy, nên thêm decimal=','.
Tên cột AspectRation có vẻ bị viết sai, thường là AspectRatio.
Cột roundness viết thường, trong khi các cột khác đa số viết hoa chữ cái đầu.