# User story 7: Database mode
Database model (mô hình cơ sở dữ liệu) là cách tổ chức, cấu trúc và định nghĩa các mối quan hệ giữa các phần tử dữ liệu trong một hệ quản trị cơ sở dữ liệu. Nói cách khác, nó là kiến trúc logic mô tả cách dữ liệu được lưu trữ, truy xuất và quản lý trong cơ sở dữ liệu.

Các thành phần chính trong database model:
* Bảng (Table) – lưu trữ dữ liệu theo hàng và cột (trong mô hình quan hệ).
* Thuộc tính (Attribute) – các cột trong bảng, đại diện cho thông tin chi tiết.
* Thực thể (Entity) – một đối tượng cụ thể trong code (ví dụ: sinh viên, sản phẩm...).
* Quan hệ (Relationship) – mô tả mối liên kết giữa các thực thể.
# User Story 8: Mirgration
Migration được coi như là version control cho database, cho phép team có thể dễ dàng thay đổi và chia sẻ schema của database trong chương trình với nhau. Migratiom cơ bản được sử dụng cùng với schema builder để dễ dàng xây dựng cấu trúc cho database schema.

### Cấu trúc
Một migration class chứa hai hàm cơ bản là: up và down. Hàm up được dùng để tạo table, cột hay index mới vào trong database, trong khi hàm down đơn giản chỉ dùng để làm ngược lại những thao tác ở hàm up.

### Code mẫu
B1: Cú pháp tạo bảng qua migration
```
php artisan make:migration create_post_table
```
B2: Kích hoạt migration
```
php artisan migrate
```
```
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('posts', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('NSX');
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('posts');
    }
};
```
# User story 9: ORM
ORM (Object-Relational Mapping) là kỹ thuật ánh xạ (mapping) giữa:

Các đối tượng (Object) trong lập trình hướng đối tượng (như class, thuộc tính, phương thức)

Và các bảng dữ liệu (Table) trong cơ sở dữ liệu quan hệ (SQL).

Nói cách khác, ORM cho phép bạn làm việc với dữ liệu như với các đối tượng trong code, mà không cần quan tâm đến chi tiết SQL như SELECT, INSERT, UPDATE, hay DELETE.

### Cách hoạt động
ORM tự động thực hiện các bước sau:

Ánh xạ (Mapping): Tạo mối liên kết giữa các class trong chương trình và các bảng trong database.

* Mỗi **class ↔ table**
* Mỗi **attribute (thuộc tính) ↔ column (cột)**
* Mỗi **object instance ↔ record** (bản ghi)

Chuyển đổi dữ liệu (Data translation):

* Khi lập trình viên tạo/sửa/xóa một đối tượng trong code, ORM sẽ tự động chuyển đổi thành lệnh SQL tương ứng để cập nhật CSDL.
* Truy xuất dữ liệu (Querying):
* Thay vì viết câu SQL, ta có thể truy vấn bằng cú pháp của ngôn ngữ lập trình (ví dụ: User.objects.filter(name="Trang")).
```
# Thêm dữ liệu
student = Student(name="Trang", age=21)
student.save()

# Lấy dữ liệu
students = Student.objects.all()

# Cập nhật dữ liệu
student.age = 22
student.save()

# Xóa dữ liệu
student.delete()
```