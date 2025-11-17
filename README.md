# 🛡️ WebBanHangOnline - CSRF Attack Demo

Dự án demo tấn công **Cross-Site Request Forgery (CSRF)** trên hệ thống ASP.NET MVC e-commerce.

## 📋 Tổng quan

Đây là một ứng dụng web bán hàng trực tuyến được phát triển bằng ASP.NET MVC Framework, có tích hợp demo về lỗ hổng bảo mật CSRF và cách phòng chống.

## 🚀 Công nghệ sử dụng

- **Framework:** ASP.NET MVC 5.2.7
- **Database:** SQL Server (Entity Framework 6.5.1)
- **Authentication:** ASP.NET Identity 2.2.3 với OWIN
- **Frontend:** Bootstrap 3.4.1, jQuery 3.4.1
- **Tools:** Visual Studio, IIS Express

## 🔧 Cài đặt và chạy dự án

### Yêu cầu hệ thống:
- Visual Studio 2019+ 
- .NET Framework 4.8
- SQL Server (hoặc SQL Server Express)

### Bước 1: Clone repository
```bash
git clone https://github.com/YOUR-USERNAME/WebBanHangOnline-CSRF-Demo.git
cd WebBanHangOnline-CSRF-Demo
```

### Bước 2: Restore NuGet packages
```bash
# Trong Visual Studio: Tools → NuGet Package Manager → Restore
```

### Bước 3: Cấu hình Database
1. Mở `Web.config`
2. Sửa connection string:
```xml
<connectionStrings>
    <add name="DefaultConnection" 
         connectionString="Data Source=[YOUR-SERVER];Initial Catalog=WebBanHangOnline_demo_2;Integrated Security=True" 
         providerName="System.Data.SqlClient" />
</connectionStrings>
```

### Bước 4: Chạy Migration
```bash
# Package Manager Console:
Update-Database
```

### Bước 5: Chạy dự án
- Nhấn **F5** trong Visual Studio
- Hoặc **Ctrl+F5** (không debug)

## 👤 Tài khoản mặc định

### Admin:
- **Username:** `admin`
- **Password:** `Admin123*`
- **URL:** `https://localhost:44375/Admin/Account/Login`

### Demo Users:
- **nhanvien1** - `nhanvien1@gmail.com`
- **lethithanhphuong2492004@gmail.com**

## 🎯 CSRF Attack Demo

### Mô tả:
Dự án bao gồm demo hoàn chỉnh về tấn công CSRF để mục đích giáo dục.

### Các endpoint demo:

#### 🔴 Vulnerable Endpoint (Không có bảo vệ):
```
POST /Admin/Account/VulnerableChangePassword
- Không có [ValidateAntiForgeryToken]
- Có thể bị tấn công CSRF
```

#### 🟢 Protected Endpoint (Có bảo vệ):
```
POST /Admin/Account/ProtectedChangePassword
- Có [ValidateAntiForgeryToken]
- An toàn trước CSRF attack
```

### Cách thực hiện demo:

1. **Đăng nhập Admin:**
   ```
   https://localhost:44375/Admin/Account/Login
   ```

2. **Truy cập trang demo:**
   ```
   https://localhost:44375/Admin/Account/VulnerableDemo
   ```

3. **Test internal forms** (cùng domain):
   - Vulnerable form (đỏ): Thành công
   - Protected form (xanh): Thành công (có token tự động)

4. **Test external attack:**
   - Mở file: `tmp_rovodev_csrf_attack.html`
   - Nhập mật khẩu muốn hack (ví dụ: `demo123`)
   - Click "🚨 Execute CSRF Attack" → Thành công
   - Click "Test Attack on Protected Form" → Thất bại (lỗi anti-forgery)

### Kết quả mong đợi:

#### Internal Attack (từ cùng domain):
- ✅ **Vulnerable form**: Thành công đổi password
- ✅ **Protected form**: Thành công (có anti-forgery token)

#### External Attack (từ domain khác):
- ✅ **Vulnerable endpoint**: Attack thành công, password bị thay đổi
- ❌ **Protected endpoint**: Attack thất bại với error:
  ```
  Server Error in '/' Application.
  The required anti-forgery form field "__RequestVerificationToken" is not present.
  ```

## 📁 Cấu trúc dự án

```
WebBanHangOnline/
├── 📁 Areas/Admin/           # Admin panel
│   ├── Controllers/
│   │   └── AccountController.cs    # CSRF demo endpoints
│   └── Views/Account/
│       ├── Login.cshtml
│       └── VulnerableDemo.cshtml   # Demo page
├── 📁 Controllers/          # Public controllers
├── 📁 Models/              # Data models, ViewModels
├── 📁 Views/               # Razor views
├── 📁 Content/             # CSS, images
├── 📁 Scripts/             # JavaScript files
└── Web.config              # Cấu hình (đã sửa auth mode)

📄 tmp_rovodev_csrf_attack.html    # External attack page
```

## 🔐 Các vấn đề bảo mật đã được fix

1. **Authentication Conflict:**
   - ❌ Trước: Forms Authentication vs OWIN conflict
   - ✅ Sau: `authentication mode="None"` cho OWIN

2. **CSRF Protection:**
   - ✅ Thêm `[ValidateAntiForgeryToken]` cho protected endpoints
   - ✅ Demo so sánh vulnerable vs protected

3. **Password Reset Utility:**
   - ✅ `/Admin/Account/ResetAdminPassword` - để recovery
   - ✅ `/Admin/Account/CheckAdminStatus` - để debug

## 🎓 Mục đích giáo dục

Demo này nhằm:
- 📚 **Hiểu rõ CSRF attack** hoạt động như thế nào
- 🛡️ **Học cách phòng chống** CSRF
- 🔍 **So sánh** code có/không có protection
- ⚠️ **Nhận thức** về tầm quan trọng của web security

## ⚠️ Cảnh báo bảo mật

- 🔴 **Chỉ dùng cho mục đích học tập/demo**
- 🔴 **Không triển khai vulnerable code lên production**
- 🔴 **Xóa debug actions** trước khi deploy thật
- 🔴 **Luôn sử dụng anti-forgery tokens** cho production

### Các files đã thêm/sửa cho demo

### Files mới:
- `tmp_rovodev_csrf_attack.html` - Trang tấn công external với giao diện đẹp
- `Areas/Admin/Views/Account/VulnerableDemo.cshtml` - Demo page so sánh 2 form
- `README.md` - Hướng dẫn chi tiết

### Files đã sửa:
- `Areas/Admin/Controllers/AccountController.cs` - Thêm các action demo CSRF
- `Controllers/AccountController.cs` - Thêm debug utilities cho password reset  
- `Web.config` - Sửa authentication mode từ Forms sang None

## 📞 Hỗ trợ

### Nếu gặp vấn đề:

#### 🔧 Lỗi Database:
1. Kiểm tra connection string SQL Server trong `Web.config`
2. Đảm bảo SQL Server đang chạy
3. Run migration: `Update-Database` trong Package Manager Console

#### 🔧 Lỗi Build:
1. Rebuild solution: **Build → Rebuild Solution**
2. Restore NuGet packages: **Tools → NuGet Package Manager → Restore**
3. Kiểm tra .NET Framework version

#### 🔧 Lỗi Đăng nhập:
1. Reset admin password: `https://localhost:44375/Admin/Account/ResetAdminPassword`
2. Hoặc: `https://localhost:44375/Account/ResetAdminPassword`

#### 🔧 Lỗi CSRF Demo:
1. Đảm bảo đã đăng nhập admin trước khi test external attack
2. Nếu vẫn có CORS error, sử dụng internal demo tại `/Admin/Account/VulnerableDemo`
3. Kiểm tra browser console để debug

---

**🎯 Happy Learning & Stay Secure!** 🛡️