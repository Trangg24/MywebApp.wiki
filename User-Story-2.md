Ghép nối những kiến thức trong phần User Story 1 và minh họa cụ thể bằng các phần code trong Laravel Framework.

# Laravel Framework Web App (repo Project)


# Khái niệm:
Route(tuyến đường) là cơ chế xác định đường đi của một request từ trình duyệt đến phần xử lý trong ứng dụng. Khu người dùng gõ một URL(ví dụ: http://example.com/home), Laravel sẽ dựa vào Route để quyết định nên trả về nội dung gì.

Chức năng chính:

Mapping (ánh xạ) giữa URL và logic xử lý (Closure, Controller, View).
Giúp tổ chức code gọn gàng, dễ bảo trì.
Hỗ trợ nhiều phương thức HTTP: GET, POST, PUT, DELETE,…
#Code bài tập
Route trong ứng dụng Web

Thiết lập đường dẫn để bộ điều khiển (Controller) đưa dữ liệu (Model) ra bộ hiển thị (View)
Thiết lập đường dẫn để yêu cầu từ bộ hiển thị View (với tương tác người dùng) để thực hiện các yêu cầu gửi tới bộ điều khiển, nhận và gửi các dữ liệu và hoặc thực hiện các logic của doanh nghiệp.

Ví dụ
```

// định tuyến cơ bản

Route::get('/post', function(){
     return "Đây là trang bài viết";
 });

// Đường dẫn dành cho admin
Route::get('/admin/product', function(){
     return "Trang quản lí sản phẩm";
});

// Đường dẫn vào trang admin thêm sản phẩm
Route::get('/admin/product/add', function(){
    return "Trang thêm sản phẩm";
});

// định tuyến có tham số
Route::get('/posts/{id}', function($id){
     return $id;
});
```