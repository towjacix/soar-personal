# Soar Personal

Kho package [Soar](https://github.com/pkgforge/soar) cho Linux x86-64.
Các package được khai báo bằng recipe TOML và trỏ tới AppImage từ GitHub Releases
của từng dự án.

## Package

| Package | Ứng dụng |
| --- | --- |
| `dashbeam` | DashBeam |
| `dbx` | DBX |
| `linguagacha_v0` | LinguaGacha |
| `nuvio-linux-0.1.27-alpha` | Nuvio Desktop |
| `zalo` | Zalo for Linux, bản ZaDark |

## Thêm repository vào Soar

Repository GitHub hiện là private. Các lệnh dưới đây chỉ dùng được sau khi
repository được chuyển sang public.

```sh
BASE="https://github.com/towjacix/soar-personal/releases/latest/download"
soar repo add soar-personal \
  "$BASE/metadata-x86_64-linux.json" \
  --pubkey "RWRv1v8UefYtKVwAXy/eTtEVN96czlKEDBYwvlZAW4yhn61jOBYoaav9"
soar sync
```

Public key cũng có trong [`minisign.pub`](minisign.pub). Soar dùng key này để
xác minh chữ ký index trước khi sử dụng metadata.

Cài một package từ repository:

```sh
soar install dashbeam:soar-personal
```

Để kiểm tra và cài bản cập nhật, chạy `soar update`. Các ứng dụng đã cài trực
tiếp từ URL thuộc nguồn `local`; thêm repository không tự chuyển chúng sang nguồn
mới. Cần cài chúng từ `soar-personal` nếu muốn Soar theo dõi phiên bản qua
repository này.

## Cập nhật metadata

GitHub Actions kiểm tra upstream theo lịch 6 giờ một lần. Khi có phiên bản mới,
workflow tạo pin, tải artifact để tính hash, kiểm tra metadata rồi phát hành
index có chữ ký. Push lên `main` cũng kích hoạt kiểm tra và phát hành; pull
request chỉ chạy kiểm tra.

Workflow theo dõi bản `nightly` của `sbuild`, nên hành vi của công cụ có thể
thay đổi. Zalo sử dụng asset ZaDark; DBX sử dụng asset khớp với phiên bản
release. Upstream có thể phát hành tag chứa `alpha` hoặc `beta` mà không đánh
dấu là prerelease trên GitHub.

## Thêm package

Cài [mise](https://mise.jdx.dev/) và đăng nhập GitHub CLI (`gh`), sau đó tạo recipe:

```sh
mise install
mise exec -- sbuild new ten-app owner/repo --type appimage
```

Sửa `packages/<tên>/pkg.toml` theo
[tài liệu recipe](https://docs.pkgforge.dev/packaging/recipe). Chọn mẫu asset
phù hợp với kiến trúc và biến thể cần dùng, rồi tạo pin và index:

```sh
export GITHUB_TOKEN="$(gh auth token)"
mise exec -- sbuild resolve .
mise exec -- sbuild hashfill .
mise exec -- sbuild validate --strict .
mise exec -- sbuild meta --arch x86_64-linux --output metadata-x86_64-linux.json
```

Commit recipe, file pin do `sbuild` tạo và `metadata-x86_64-linux.json`. Sau khi
thay đổi được đưa lên `main`, workflow sẽ phát hành index mới.
