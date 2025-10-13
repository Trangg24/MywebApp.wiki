# Chương 2. Laravel cơ bản - Routing, Controllers, View, Migration, Eloquent ORM

## 1.Route trong ứng dụng web?
- Route sẽ thiết lập đường dẫn (https://example.com/home) để bộ điều khiển (controller) lấy và hoặc xử lý gửi dữ liệu (model) ra bộ hiển thị (View)
- thiết lập đường dẫn để thực hiện yêu cầu từ bộ hiển thị View (tương tác/dữ liệu người dùng) để bộ điều khiển, nhận và gửi các dữ liệu và hoặc thực hiện các logic của doanh nghiệp.
VD: 
```
Route::get('hello', function () {
    return 'Hello World';
});
```
Code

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