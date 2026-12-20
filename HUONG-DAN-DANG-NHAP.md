# Bật đăng nhập Google, lưu tiến trình và bảng xếp hạng

Game dùng Firebase (miễn phí ở mức dùng cá nhân). Làm một lần theo các bước dưới đây.
Đăng nhập chỉ chạy khi game nằm trên tên miền của bạn, ví dụ GitHub Pages. Trên bản xem thử trong Claude, nút đăng nhập sẽ báo "Chưa cấu hình".

## 1. Tạo dự án Firebase
1. Vào https://console.firebase.google.com, bấm **Add project** (Tạo dự án), đặt tên, có thể tắt Google Analytics.

## 2. Bật đăng nhập Google
1. Vào **Build > Authentication > Get started > Sign-in method**.
2. Chọn **Google**, bật **Enable**, chọn email hỗ trợ, bấm **Save**.
3. Vào tab **Settings > Authorized domains > Add domain**, thêm `ten-tai-khoan.github.io` (thay bằng tên GitHub của bạn).

## 3. Tạo cơ sở dữ liệu và quy tắc bảo mật
1. Vào **Build > Firestore Database > Create database**, chọn vùng gần bạn (ví dụ asia-southeast1), bắt đầu ở chế độ production.
2. Vào tab **Rules**, xóa nội dung cũ, dán đoạn sau rồi bấm **Publish**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /players/{uid} {
      allow read: if true;
      allow create, update: if request.auth != null && request.auth.uid == uid
        && request.resource.data.best is number
        && request.resource.data.best >= 0
        && request.resource.data.best <= 1000000
        && request.resource.data.name is string
        && request.resource.data.name.size() <= 40;
      allow delete: if false;
    }
  }
}
```

## 4. Lấy cấu hình và dán vào game
1. Bấm biểu tượng bánh răng, chọn **Project settings**, kéo xuống **Your apps**, bấm biểu tượng web `</>`, đăng ký ứng dụng.
2. Sao chép các giá trị `apiKey`, `authDomain`, `projectId`, `appId`.
3. Mở file `index.html`, tìm dòng `DÁN CẤU HÌNH FIREBASE Ở ĐÂY`, điền vào `FB_CONFIG`:

```js
const FB_CONFIG={apiKey:'...',authDomain:'...',projectId:'...',appId:'...'};
```
4. Lưu và đưa lại lên GitHub (Commit changes). Đợi 1 đến 2 phút rồi mở trang game.

## Lỗi thường gặp
- `auth/unauthorized-domain`: chưa thêm tên miền ở bước 2.3.
- `auth/popup-blocked`: trình duyệt chặn cửa sổ bật lên, hãy cho phép.
- `permission-denied`: chưa dán hoặc chưa bấm Publish quy tắc ở bước 3.

## Lưu ý
- Khóa `apiKey` của Firebase trên web không phải bí mật. Việc bảo vệ dữ liệu nằm ở quy tắc Firestore.
- Tên và ảnh Google của người chơi hiển thị công khai trên bảng xếp hạng.
- Điểm do trình duyệt tự gửi lên nên quy tắc chỉ giới hạn cơ bản. Người rành kỹ thuật vẫn có thể gian lận. Muốn chống gian lận triệt để cần thêm máy chủ kiểm tra điểm (Cloud Functions).
