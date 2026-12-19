# Soar personal

Kho Soar cục bộ cho x86_64 Linux, theo định dạng `pkg.toml` và version pin của [sbuild](https://docs.pkgforge.dev/packaging/packaging). Theo dõi LinguaGacha, Zalo ZaDark, DashBeam, Nuvio Desktop và DBX. Bitwarden vẫn thuộc `soarpkgs`; CodeG không được đưa vào kho này.

## Dùng repository

Sau khi repository GitHub được chuyển sang public, thêm nguồn đã ký:

```sh
soar repo add soar-personal \
  "https://github.com/towjacix/soar-personal/releases/latest/download/metadata-x86_64-linux.json" \
  --pubkey "RWRv1v8UefYtKVwAXy/eTtEVN96czlKEDBYwvlZAW4yhn61jOBYoaav9"
soar sync
```

Soar kiểm tra chữ ký metadata bằng public key ở `minisign.pub`, rồi kiểm tra hash của mỗi artifact. Khi repo còn private, URL release yêu cầu xác thực và lệnh trên không hoạt động như một URL công khai.

Các ứng dụng trước đây cài từ URL thuộc repo `local`. Thêm nguồn mới không tự chuyển chúng sang nguồn này; phải cài lại từ `soar-personal` một lần nếu muốn các bản cài đó nhận cập nhật qua repo. Soar chỉ kiểm tra cập nhật khi chạy `soar update`; repo không tự cài phần mềm trên máy.

## Cập nhật tự động

GitHub Actions kiểm tra release upstream mỗi 6 giờ, tạo pin và hash mới, xác thực index rồi commit bằng GitHub API và phát hành metadata có chữ ký. Mỗi push lên `main` cũng được kiểm tra và phát hành; pull request chỉ kiểm tra. Release và metadata chỉ truy cập công khai sau khi repo chuyển public.

Để chạy thủ công từ bản checkout, cần `mise` và `gh` đã đăng nhập:

```sh
mise install
export GITHUB_TOKEN="$(gh auth token)"
mise exec -- sbuild resolve .
mise exec -- sbuild hashfill .
mise exec -- sbuild validate --strict .
mise exec -- sbuild meta --arch x86_64-linux --output metadata-x86_64-linux.json
```

Zalo chọn bản ZaDark, DBX chọn asset ứng với phiên bản. Các release có tag alpha/beta có thể được chọn nếu upstream không đánh dấu chúng là prerelease. `sbuild` hiện theo nightly và có thể thay đổi hành vi.

## Thêm ứng dụng

Tạo recipe mẫu rồi sửa `packages/<tên>/pkg.toml` theo [tài liệu recipe](https://docs.pkgforge.dev/packaging/recipe):

```sh
mise exec -- sbuild new ten-app owner/repo --type appimage
```

Khai báo `[pkg]`, `[host]`, `[update]` và `[source]`; chọn glob asset đủ cụ thể để chỉ khớp đúng một AppImage. Sau đó chạy các lệnh cập nhật ở trên. Các file `<family>-<version>.toml` là pin do sbuild tạo, không cần sửa thủ công.


