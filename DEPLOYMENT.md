# Deployment miễn phí

## Render: backend

1. Tạo Blueprint từ repository và dùng `render.yaml`.
2. Nhập `DATABASE_URL` là connection string Supabase bằng driver PostgreSQL.
3. Nhập `GOOGLE_CLIENT_ID` nếu dùng Google Sign-In.
4. Nhập `BOOTSTRAP_ADMIN_PASSWORD` bằng mật khẩu mạnh và giữ `RESET_ADMIN_PASSWORD=false` sau bootstrap.
5. Render sinh `AUTH_SECRET_KEY`.
6. Deploy và lưu URL public, ví dụ `https://nagoyaka-api.onrender.com`.

Render sử dụng Dockerfile ở thư mục gốc và chạy migration bằng `python -m app.release` trước khi khởi động API.

## Vercel: frontend

1. Tạo project mới từ repository.
2. Đặt Root Directory là `frontend`.
3. Build Command: `npm run build`.
4. Output Directory: `dist`.
5. Thêm production environment variable:

```text
VITE_API_BASE_URL=https://nagoyaka-api.onrender.com/api/v1
VITE_GOOGLE_CLIENT_ID=<Google OAuth Web Client ID>
```

6. Redeploy frontend.

## CORS và Google

- Fly không còn là backend mặc định.
- `CORS_ORIGINS` trên Render phải chứa đúng `https://jl-flax.vercel.app`, không có slash cuối.
- Google OAuth JavaScript origin phải chứa `https://jl-flax.vercel.app` và `http://localhost:5173`.

## Dọn cấu hình cũ

- Không commit file `.env` có credential.
- Không cần giữ thư mục `.vercel` local.
- Sau khi Render và Supabase hoạt động, xóa hoặc bỏ cấu hình `Fly` khỏi Vercel/environment nếu không còn dùng.
