# openidea-offline

Gói cài **offline** cho [OpenIDEA](https://github.com/l0ng-ai/openidea) trên **Windows x64**, dành cho máy bị chặn mạng
và không được phép cài công cụ build. Mọi thứ được build sẵn bằng GitHub Actions (runner Windows) — trên máy đích
chỉ giải nén và copy file.

## Trong gói `openidea-offline-win-x64.zip`

| Thành phần | Vì sao cần |
|---|---|
| `tools/java-analyzer-mani/bin/java-analyzer.exe` | java-analyzer **có bản vá** [`patches/`](patches/): `@Value` ở module thư viện (vd `engine-core`) điều hướng được tới `application.yml` của module app và ngược lại (find usages). |
| `tools/java-analyzer/bin/java-analyzer.exe` | Bản gốc cùng phiên bản, đặt đúng chỗ OpenIDEA tự tải về → OpenIDEA coi là đã cài, không cố tải nữa. Dùng khi chạy `install.ps1 -NoPatched`. |
| `tools/node_modules/` (yaml-language-server) | Điều hướng / gợi ý trong `application.yml`. Cài bằng npm trên Windows nên có sẵn shim `.cmd`. |
| `tools/node_modules/.bin/node.exe` | Node portable cho yaml-language-server — chỉ nằm trong thư mục tool của OpenIDEA (đã có trong PATH của OpenIDEA), **không** cài Node vào máy. |
| `plugins/lanfunoe.dark-plus-0.1.0.oiplugin` | Theme VS Code Dark+ (gói có chữ ký của marketplace OpenIDEA), thay cho theme import từ IntelliJ. |
| `install.ps1`, `install.cmd` | Script cài. |

Lombok và các jar hỗ trợ Java (`java-usages`, `jvm-inspect`, …) đã nằm sẵn trong OpenIDEA, không cần mang theo.

## Cài trên máy công ty

1. Tải `openidea-offline-win-x64.zip` ở trang **Releases** của repo này, giải nén ra một thư mục bất kỳ.
2. **Thoát OpenIDEA.**
3. Chạy `install.cmd` (bấm đúp). Script sẽ:
   - copy `tools\*` vào `%LOCALAPPDATA%\ai.l0ng.openidea\tools` (hoặc thư mục cache tuỳ chỉnh / `OPENIDEA_LOCAL_DATA_DIR`),
   - gỡ nhãn "tải từ Internet" để SmartScreen không chặn `.exe`,
   - ghi vào `%APPDATA%\ai.l0ng.openidea\settings.toml` (có backup `.bak-<thời gian>`):
     ```toml
     [tools.java-analyzer]
     path = 'C:\Users\<bạn>\AppData\Local\ai.l0ng.openidea\tools\java-analyzer-mani\bin\java-analyzer.exe'
     ```
   Dùng bản gốc: `powershell -ExecutionPolicy Bypass -File install.ps1 -NoPatched`.
4. Mở OpenIDEA → **Settings › Plugins › ⚙ › Install Plugin from Package File…** → chọn
   `plugins\lanfunoe.dark-plus-0.1.0.oiplugin` → **Settings › Appearance › Theme = VSCode Theme**.
5. Kiểm tra: **Settings › Language Servers › java-analyzer** phải trỏ tới `java-analyzer-mani\...\java-analyzer.exe`.
   Nếu không, dán đường dẫn đó vào ô **Path** (OpenIDEA không tự đọc lại `settings.toml` khi đang chạy).

## Build lại gói (máy có mạng)

Workflow [`.github/workflows/bundle.yml`](.github/workflows/bundle.yml) chạy khi push tag `v*` hoặc bấm **Run workflow**:
checkout `l0ng-ai/java-analyzer` theo `JAVA_ANALYZER_TAG`, áp `patches/*.patch`, `cargo build` ra `.exe`,
`npm install` yaml-language-server, tải `node.exe` + theme, chạy thử `install.ps1` vào thư mục tạm, rồi đăng zip lên Release.

Đổi phiên bản: sửa `JAVA_ANALYZER_TAG` / `NODE_VERSION` / `YAML_LS_VERSION` / `THEME_URL` trong workflow rồi push tag mới.
Khi upstream java-analyzer đã có bản sửa tương đương thì bỏ file patch đi.

## Giấy phép

Các thành phần giữ nguyên giấy phép gốc: java-analyzer (MIT/Apache-2.0), yaml-language-server (MIT), Node.js (MIT),
theme `lanfunoe.dark-plus` (MIT). Bản vá trong `patches/` theo giấy phép của java-analyzer.
