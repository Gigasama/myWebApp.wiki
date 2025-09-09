Route (Định tuyến):
Route là phần chịu trách nhiệm nhận các yêu cầu (request) từ trình duyệt hoặc client và chuyển hướng chúng đến Controller phù hợp. Route xác định URL nào sẽ được xử lý bởi controller nào và phương thức HTTP (GET, POST, PUT, DELETE,...) nào được phép. Ví dụ, khi người dùng truy cập địa chỉ example.com/products, route sẽ định tuyến yêu cầu này tới controller xử lý danh sách sản phẩm.

Controller (Điều khiển):
Controller là thành phần trung gian xử lý logic nghiệp vụ của ứng dụng. Nó nhận yêu cầu từ route, thực hiện các tác vụ cần thiết như truy vấn dữ liệu từ database, xử lý dữ liệu hoặc gọi các service, sau đó chọn view phù hợp để trả về cho người dùng. Controller đóng vai trò kết nối giữa model (dữ liệu) và view (giao diện).

View (Giao diện):
View là phần hiển thị dữ liệu ra cho người dùng. Đây là nơi chứa các file HTML, CSS, JavaScript hoặc các template động để trình bày nội dung do controller cung cấp. View giúp người dùng tương tác trực quan với ứng dụng.
![alt](https://media.geeksforgeeks.org/wp-content/uploads/20220224160807/Model1.png)