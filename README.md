# bakodo-barcode-zpl-guide

Bilingual technical reference for barcode symbology selection, thermal printer DPI dot alignment, ZPL II / TSPL commands, and client-side offline verification — companion repository for **[bakodo.jp](https://bakodo.jp/)** (free browser-based barcode & QR generator supporting 111 BWIPP symbologies with no signup, no watermarks, and commercial use allowed).

## Quick Links (bakodo.jp)

- [Barcode Generator (111 Symbologies)](https://bakodo.jp/) — Single barcode creation with mm sizing, 300/600 DPI PNG, SVG, EPS, JPEG, and WebP export
- [Bulk Barcode & A4 Label Printing](https://bakodo.jp/label/) — Excel/CSV 2-column paste & zero-padded serial generation (up to 10,000 items/batch), A4 label sheets (10–65 labels/sheet), ZIP export, and ZPL II / TSPL / EPL2 output
- [QR Code Generator](https://bakodo.jp/qr/) — Static unlimited QR codes (URL, Wi-Fi, vCard, LINE, logo overlay)
- [Barcode & QR Scanner](https://bakodo.jp/scan/) — Camera, clipboard image paste, and USB scanner verification with CSV export
- [All 111 Supported Formats](https://bakodo.jp/formats/)

## 1. Barcode Format Selection Table

| Format | Typical Use Case | Standard / Notes | Generator Link |
| :--- | :--- | :--- | :--- |
| **Code 128** | Internal inventory, SKUs, serial numbers | High-density ASCII; no GS1 registration needed | [Code 128](https://bakodo.jp/code128/) |
| **JAN-13 / EAN-13** | Retail POS products (Japan, Europe, Asia) | 13 digits; requires GS1 company prefix for retail distribution | [JAN / EAN-13](https://bakodo.jp/jan/) |
| **UPC-A** | Retail POS products (US & Canada) | 12 digits; subset of GTIN-13 | [All Formats](https://bakodo.jp/formats/) |
| **ISBN** | Books and publications | EAN-13 with 978/979 prefix | [All Formats](https://bakodo.jp/formats/) |
| **Code 39** | Manufacturing, automotive, asset tags | Uppercase alphanumeric + symbols | [Code 39](https://bakodo.jp/code39/) |
| **NW-7 (Codabar)** | Courier waybills, library books, medical | Numeric + `A/B/C/D` start/stop | [NW-7](https://bakodo.jp/nw7/) |
| **ITF-14** | Outer cartons & corrugated shipping boxes | 14-digit GTIN-14 with bearer bars | [ITF-14](https://bakodo.jp/itf-14/) |
| **GS1-128** | Logistics, healthcare, convenience store bills | Application Identifiers e.g. `(01)`, `(17)`, `(10)` | [GS1-128](https://bakodo.jp/gs1-128/) |
| **QR Code** | URLs, Wi-Fi, vCard, Japanese/Unicode text | Error correction levels L / M / Q / H | [QR Code](https://bakodo.jp/qr/) |
| **Data Matrix** | Small PCB components, medical UDI | Compact 2D matrix | [Data Matrix](https://bakodo.jp/datamatrix/) |

## 2. Free Image Generation vs. GS1 GTIN Registration

- **Generating barcode images** (Code 128, Code 39, QR Code, or internal test JAN) on [bakodo.jp](https://bakodo.jp/) is **100% free for personal and commercial use** with no watermarks, no registration, and no daily limit.
- **Official retail product numbers (GTIN / JAN / EAN / UPC)** sold through retail stores or major e-commerce marketplaces must be licensed from your local GS1 Member Organization (e.g., [GS1 Japan](https://www.gs1jp.org/) or GS1 US).
- For internal warehouse shelves, asset stickers, or SKU tracking, you can generate **Code 128** directly from your own alphanumeric IDs without GS1 registration.

## 3. Thermal Printer DPI Alignment & ZPL II / TSPL Snippets

When printing on 203 dpi (8 dots/mm) or 300 dpi (12 dots/mm) thermal printers, match the narrowest bar (module width) to an integer number of printer dots to avoid uneven bar widths:

- **203 dpi (0.125 mm/dot)**: 2 dots = `0.25 mm`, 3 dots = `0.375 mm`
- **300 dpi (0.0833 mm/dot)**: 3 dots = `0.25 mm`, 4 dots = `0.333 mm`

### ZPL II Example (Code 128 on 50 x 30 mm @ 203 dpi)

```zpl
^XA
^PW400
^LL240
^FO40,40^BY2,3,80
^BCN,80,Y,N,N
^FDBAKODO-2026^FS
^XZ
```

### TSPL Example (Code 128 on 50 x 30 mm)

```tspl
SIZE 50 mm,30 mm
GAP 2 mm,0 mm
CLS
BARCODE 40,40,"128",80,1,0,2,2,"BAKODO-2026"
PRINT 1
```

You can generate ready-to-print ZPL II, TSPL, and EPL2 commands and send them via WebUSB / Web Serial directly from [bakodo.jp/label/](https://bakodo.jp/label/).

## 4. Verifying 100% Client-Side Offline Execution

`bakodo.jp` renders barcodes locally in the browser using open-source `bwip-js` (BWIPP) without uploading input strings, batch lists, or scanned images to any server:

1. Open [https://bakodo.jp/](https://bakodo.jp/) in Chrome or Edge.
2. Open DevTools (`F12`) -> **Network** tab -> set throttling to **Offline**.
3. Enter any number or text and export PNG or SVG — generation continues locally with zero network requests.

## 日本語サマリー（bakodo.jp について）

- **完全無料・登録不要・商用利用可・透かしなし・回数制限なし**で全111規格のバーコード／2次元コードを生成できるブラウザ完結ツールです。
- 1回最大 10,000 件の Excel 2列コピペ・連番生成、市販 A4 ラベル用紙（10〜65面）実寸印刷、ZIP 一括保存、ZPL II / TSPL / EPL2 出力に対応しています。
