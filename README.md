# Death Note của Datto

App nhỏ để theo dõi tiền cho mượn: **Thêm nợ**, **Giảm nợ**, tổng còn nợ của từng người và tổng số tiền đang cho mượn.

Mở app: https://miku3108-dat.github.io/Loan/

## Cài như app trên điện thoại

- **iPhone:** mở link bằng Safari → nút Chia sẻ → **Thêm vào MH chính**.
- **Android:** mở bằng Chrome → menu ⋮ → **Cài đặt ứng dụng** (hoặc **Thêm vào màn hình chính**).

App mở được cả khi không có mạng.

## Dữ liệu nằm ở đâu

Dữ liệu nợ **không có trong repo này** (repo công khai). Nó chỉ nằm trên điện thoại của bạn (localStorage của trình duyệt).

- **Nhập file JSON:** lần đầu mở app, bấm *Nhập file JSON* và chọn file `data.json` của sổ nợ.
- **Xuất file JSON:** sau khi ghi khoản mới, bấm *Xuất file JSON* (hoặc *Chia sẻ file* / *Sao chép JSON*) để sao lưu. App nhắc số thay đổi chưa xuất.
- **Hoàn tác lần nhập file:** nếu nhập nhầm file, bấm nút này để lấy lại dữ liệu cũ trên máy.

`.gitignore` chặn `data.json` và các file `so-no-*.json`, để không lỡ đưa dữ liệu thật lên GitHub.

## Cấu trúc file JSON

Xem `data.example.json` (dữ liệu ví dụ).

```json
{
  "app": "so-no-datto",
  "version": 1,
  "currency": "JPY",
  "people": [ {"id": "a", "name": "Tên", "order": 0} ],
  "entries": [ {"id": "e1", "pid": "a", "kind": "add", "amount": 10000, "date": "2026-12-01", "note": "", "seq": 1} ]
}
```

- `kind`: `"add"` = thêm nợ (cho mượn thêm), `"pay"` = giảm nợ (người đó trả).
- `amount`: số tiền (円), số dương.
- `date`: dạng `2026-12-31`, để `""` nếu không rõ ngày (app ghi là "Sổ cũ").
- `pid`: phải trùng `id` của một người trong `people`.
- `id` và `seq` có thể bỏ trống khi tự thêm khoản bằng tay, app tự đặt khi nhập file.

## Các file

- `index.html`: toàn bộ app (một file).
- `manifest.json`, `sw.js`, `icons/`: để cài như app và chạy khi không có mạng.
