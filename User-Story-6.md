## 1. Controller là gì?
- Controller trong Laravel là lớp PHP nằm trong thư mục app/Http/Controllers, chịu trách nhiệm xử lý các yêu cầu HTTP từ người dùng, tương tác với Model để lấy hoặc lưu trữ dữ liệu, và cuối cùng trả về View để hiển thị kết quả cho người dùng.
- Controller được xem như trung tâm điều khiển của hệ thống, tất cả thao tác xử lý nên được thực hiện ở đây.
- Kết quả xử lý sẽ được trả về view.

Ví dụ:
```
<?php

namespace App\Http\Controllers;

use App\Models\User;

class UserController extends Controller
{
    public function show($id)
    {
        return view('user.profile', [
            'user' => User::findOrFail($id)
        ]);
    }
}
```

## 2. Lợi ích 
- Tổ chức mã nguồn rõ ràng: Tách biệt logic xử lý và giao diện người dùng.

- Dễ bảo trì và mở rộng: Thêm, sửa đổi chức năng dễ dàng mà không ảnh hưởng đến các phần khác.

- Hỗ trợ Dependency Injection: Dễ dàng chèn các phụ thuộc như Request, Validation, Service vào Controller.

- Tích hợp với Middleware: Áp dụng các lớp trung gian để xử lý yêu cầu trước hoặc sau khi đến Controller.