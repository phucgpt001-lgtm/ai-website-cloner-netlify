# Hướng dẫn deploy project này lên Netlify

Project này đã được chỉnh để deploy trên Netlify với Next.js.

## 1. Yêu cầu

- Node.js 24 trở lên
- GitHub/GitLab/Bitbucket repo
- Tài khoản Netlify

File `.nvmrc` đã đặt Node `24`. File `netlify.toml` cũng đặt `NODE_VERSION = "24"`.

## 2. Chạy kiểm tra local

```bash
npm install
npm run check
```

Nếu chỉ muốn chạy thử:

```bash
npm run dev
```

Mở:

```text
http://localhost:3000
```

## 3. Biến môi trường

Nếu app sau khi clone giao diện có dùng API key, tạo file `.env.local` từ `.env.example`:

```bash
cp .env.example .env.local
```

Sau đó thêm giá trị thật, ví dụ:

```env
OPENAI_API_KEY=sk-...
NEXT_PUBLIC_SITE_URL=https://ten-site-cua-ban.netlify.app
```

Trên Netlify cũng cần thêm các biến này tại:

```text
Site configuration -> Environment variables
```

## 4. Deploy bằng Netlify Dashboard

1. Push project này lên GitHub.
2. Vào Netlify -> Add new site -> Import an existing project.
3. Chọn repository.
4. Netlify sẽ đọc `netlify.toml` tự động.

Thông số build đã có sẵn:

```text
Build command: npm run build
Publish directory: .next
Node version: 24
```

## 5. Lưu ý quan trọng

- Không dùng `output: "standalone"` trong `next.config.ts` khi deploy Netlify. Bản này đã bỏ cấu hình đó.
- Publish directory dùng `.next`, không dùng `out` hoặc `.netlify/static`.
- Nếu build lỗi vì package, chạy local `npm install` rồi commit cả `package-lock.json` mới nhất.

## 6. Quy trình sau khi dùng AI clone website

Sau khi AI agent tạo giao diện mới, hãy chạy:

```bash
npm run check
```

Nếu không lỗi, commit và push lại. Netlify sẽ tự build/deploy.
