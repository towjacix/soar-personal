# Soar personal

Kho Soar cục bộ cho x86_64 Linux, theo định dạng `pkg.toml` và version pin của [sbuild](https://docs.pkgforge.dev/packaging/packaging). Theo dõi LinguaGacha, Zalo ZaDark, DashBeam, Nuvio Desktop và DBX. Bitwarden vẫn thuộc `soarpkgs`; CodeG không được đưa vào kho này.

## Cập nhật

Cần `mise` và `gh` đã đăng nhập. Tại thư mục repo:

```sh
mise install
export GITHUB_TOKEN="$(gh auth token)"
mise exec -- sbuild resolve .
mise exec -- sbuild hashfill .
mise exec -- sbuild validate .
mise exec -- sbuild meta --arch x86_64-linux --output metadata-x86_64-linux.json
mise exec -- soar json2db metadata-x86_64-linux.json metadata.sdb -r tracker
```

Xem lại pin mới trước khi tin dùng: `sbuild resolve` lấy release từ GitHub; `hashfill` tải artifact để tính BLAKE3. Zalo chọn bản ZaDark, DBX chọn asset ứng với phiên bản. Các release có tag alpha/beta có thể được chọn nếu upstream không đánh dấu chúng là prerelease.

## Thêm ứng dụng

Tạo recipe mẫu rồi sửa `packages/<tên>/pkg.toml` theo [tài liệu recipe](https://docs.pkgforge.dev/packaging/recipe):

```sh
mise exec -- sbuild new ten-app owner/repo --type appimage
```

Khai báo `[pkg]`, `[host]`, `[update]` và `[source]`; chọn glob asset đủ cụ thể để chỉ khớp đúng một AppImage. Sau đó chạy các lệnh cập nhật ở trên. Các file `<family>-<version>.toml` là pin do sbuild tạo, không cần sửa thủ công.

Repo chưa được thêm vào cấu hình Soar, chưa tự chạy theo lịch và chưa chuyển các app đã cài sang nguồn này. Index chưa ký và không phù hợp để phân phối công khai mà không có cơ chế xác thực.

