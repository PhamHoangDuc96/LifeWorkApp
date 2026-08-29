# LifeWork - App Quản Lý Cá Nhân & Công Việc

App Android hiện đại với 3 chức năng chính:
1. **Quản lý Công việc** - Thêm, ưu tiên, hoàn thành, xóa
2. **Ghi chú** - Tìm kiếm, lưu nhanh
3. **Quản lý Chi tiêu** - Thu/Chi, số dư, danh mục, biểu đồ

**Công nghệ:** Kotlin + Jetpack Compose + Material 3 + Room Database (lưu offline)

## Cách lấy file APK (Dành cho người không biết lập trình)

### Cách A: Build tự động 1 click (Khuyên dùng, không cần cài gì)
1. Tạo tài khoản miễn phí tại https://github.com
2. Tạo repo mới -> Upload toàn bộ thư mục `LifeWorkApp` lên
3. Vào tab `Actions` -> Chọn `Build APK` -> Bấm `Run workflow` -> Đợi 3-5 phút
4. Vào lại `Actions` -> Bấm vào lần chạy mới nhất -> Tải file `LifeWork-APK` về -> Giải nén ra được `app-debug.apk`
5. Gửi file APK vào điện thoại Android và cài đặt (cho phép cài từ nguồn không xác định)

### Cách B: Dùng Android Studio (nếu có máy tính)
1. Cài Android Studio mới nhất
2. Mở thư mục `LifeWorkApp`
3. Đợi Gradle sync xong -> Bấm `Build` -> `Build APK(s)` -> File APK sẽ nằm trong `app/build/outputs/apk/debug/`

## Cấu trúc dự án
```
app/src/main/java/com/lifework/app/
├── MainActivity.kt (Navigation chính)
├── data/
│   ├── Models.kt (Task, Note, Expense)
│   ├── AppDatabase.kt (Room)
│   └── AppViewModel.kt
└── ui/
    ├── theme/Theme.kt (Material 3)
    └── screens/Screens.kt (4 màn hình)
```

## Tùy chỉnh
- Đổi tên app: sửa `strings.xml` và `build.gradle.kts` -> applicationId
- Đổi màu chủ đạo: sửa `Theme.kt` -> LightPrimary
- Thêm chức năng: mở `Screens.kt` và `AppViewModel.kt`
