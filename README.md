# openidea-offline

Gói cài **offline** cho [OpenIDEA](https://github.com/l0ng-ai/openidea) trên **Windows x64**, dành cho máy:
- mạng nội bộ **chặn `*.githubusercontent.com`** (OpenIDEA không tự tải được language server / plugin; file Release và raw cũng nằm ở host này),
- **không được cài công cụ build** — mọi thứ đã build sẵn (`.exe`, `node_modules` đã cài), chỉ copy file.

Máy đích đã có **Node.js** và **JDK**, tải được gói npm / Maven; thứ bị chặn là các tool OpenIDEA tải từ GitHub Releases
(java-analyzer, lemminx, js-debug, theme) và từ Eclipse / Open VSX (jdtls, java-debug).

Gói được GitHub Actions (runner Windows) dựng và **commit thẳng vào branch [`bundle`](../../tree/bundle)** của repo này,
nên tải được qua chính `github.com`.

## Tải về máy công ty

Cách 1 — git (chỉ cần `github.com`):
```bat
git clone --depth 1 -b bundle https://github.com/danghung0503/openidea-offline.git
```
Cách 2 — trình duyệt: mở branch `bundle` › **Code › Download ZIP**
(hoặc `https://github.com/danghung0503/openidea-offline/archive/refs/heads/bundle.zip`, đi qua `codeload.github.com`), rồi giải nén.

## Cài

1. **Thoát OpenIDEA.**
   *(Tuỳ chọn — OpenIDEA bản vá)* chạy `openidea\OpenIDEA_<phiên bản>_x64-mani-setup.exe`: OpenIDEA cùng phiên bản
   `OPENIDEA_TAG` + các bản vá trong [`patches/openidea/`](patches/openidea/) (Ctrl+hover gạch chân cả key
   `${t24.api-key}` trong code, thay vì chỉ `api` / `key`). Bộ cài **không ký số** → SmartScreen: *More info › Run anyway*.
   Nếu đang dùng bản cài MSI, gỡ nó trước (Settings › Apps) để không có hai bản.
2. Bấm đúp `install.cmd` trong thư mục vừa tải. Script:
   - copy `tools\*` vào `%LOCALAPPDATA%\ai.l0ng.openidea\tools` (hoặc thư mục cache tuỳ chỉnh / `OPENIDEA_LOCAL_DATA_DIR`),
   - gỡ nhãn "tải từ Internet" để SmartScreen không chặn `.exe`,
   - ghi vào `%APPDATA%\ai.l0ng.openidea\settings.toml` (có backup `.bak-<thời gian>`) đường dẫn java-analyzer bản vá:
     ```toml
     [tools.java-analyzer]
     path = 'C:\Users\<bạn>\AppData\Local\ai.l0ng.openidea\tools\java-analyzer-mani\bin\java-analyzer.exe'
     ```
   Muốn dùng java-analyzer gốc: `powershell -ExecutionPolicy Bypass -File install.ps1 -NoPatched`.
3. Mở OpenIDEA › **Settings › Plugins › ⚙ › Install Plugin from Package File…** › chọn một theme trong `plugins\`:
   - `mani.material-oceanic-0.1.0.oiplugin` — giống **Material Oceanic** của IntelliJ (gói không ký: bấm xác nhận cảnh báo
     *unsigned* một lần) › **Settings › Appearance › Theme = Material Oceanic**;
   - `lanfunoe.dark-plus-0.1.0.oiplugin` — VS Code Dark+ › **Theme = VSCode Theme**.
4. Kiểm tra **Settings › Language Servers**: các server hiện *Installed*; java-analyzer trỏ tới `java-analyzer-mani\...`
   (nếu không, dán đường dẫn đó vào ô **Path**).

## Trong gói

Cài bằng **chính bộ cài của OpenIDEA** (`ide_tools::Tools::install`, xem [`prefetch/prefetch.rs`](prefetch/prefetch.rs))
chạy trên Windows → cấu trúc thư mục, launcher `.cmd` và manifest `.openidea-tool.json` giống hệt khi OpenIDEA tự tải.

| Dùng cho | Tool |
|---|---|
| Spring Boot | `java-analyzer` (gốc) + `java-analyzer-mani` (**bản vá** [`patches/`](patches/): `@Value` ở module thư viện ↔ `application.yml` của module app; Ctrl+click key trong `application.yml` về `@Value` / `getProperty`, kể cả key có sẵn của Spring Boot như `server.port` hay key thuộc `@ConfigurationProperties`), `jdtls`, `java-debug`, `lombok`, `lemminx` (pom.xml / XML), `yaml-language-server` |
| Angular / TypeScript | `vtsls`, `typescript-language-server`, `angular-language-server`, `vscode-html/css/json-language-server`, `eslint`, `prettier`, `stylelint`, `tailwindcss-language-server`, `css-modules-kit`, `typescript-styled-plugin`, `js-debug` (debug trên trình duyệt) |
| Giao diện | `plugins\mani.material-oceanic-0.1.0.oiplugin` — theme Material Oceanic (nguồn [`themes/material-oceanic`](themes/material-oceanic/), ảnh [screenshot](themes/material-oceanic/screenshot.png)); `plugins\lanfunoe.dark-plus-0.1.0.oiplugin` — VS Code Dark+ (có chữ ký marketplace OpenIDEA) |

Cần sẵn trên máy: **JDK** (jdtls, chạy app Java) và **Node.js** (các server Angular/TypeScript/YAML). Gói **không** kèm `node.exe`:
`tools\node_modules\.bin` đứng đầu PATH của OpenIDEA nên một `node.exe` ở đó sẽ che Node của dự án trong terminal / run config.
Các tool npm vẫn được đóng sẵn để mở dự án là chạy; muốn cập nhật thì OpenIDEA tự cài lại qua npm. Lombok và các jar hỗ trợ Java (`java-usages`, `jvm-inspect`) đã có trong OpenIDEA.

## Build lại gói

Workflow [`bundle.yml`](.github/workflows/bundle.yml) chạy khi push lên `main` hoặc bấm **Actions › Bundle › Run workflow**,
rồi ghi đè branch `bundle` (một commit duy nhất, không phình lịch sử).
Đổi phiên bản / danh sách tool: sửa `OPENIDEA_TAG`, `JAVA_ANALYZER_TAG`, `TOOLS`, `THEME_URL`.
Mỗi file phải < 100 MB (giới hạn của git trên GitHub; không dùng LFS vì LFS phục vụ qua githubusercontent) —
vd `biome` (101 MB) bị bỏ, máy công ty cài qua npm được.
Bản vá java-analyzer: `patches/*.patch`; bản vá OpenIDEA: `patches/openidea/*.patch` (job `openidea-app` build thành
`openidea/*-mani-setup.exe`). Khi upstream đã có bản sửa tương đương thì xoá file vá tương ứng.

## Giấy phép

Các thành phần giữ giấy phép gốc (java-analyzer MIT/Apache-2.0, jdtls/java-debug/lemminx EPL, các language server npm MIT,
Node.js MIT, theme `lanfunoe.dark-plus` MIT). Bản vá trong `patches/` theo giấy phép của java-analyzer.
