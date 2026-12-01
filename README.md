# Card Program

A Windows desktop app for tracking the value of a trading card collection. You browse TCGplayer inside the app, add cards with one click, and the app keeps a price history and tells you when a card you're watching drops in price.

Currently built around the **One Piece Card Game**.

> Unofficial hobby project. Not affiliated with or endorsed by TCGplayer or Bandai.

## Features

**Collection**
- Add cards by browsing TCGplayer in an embedded browser (WebView2). The app reads the card name, set, price and image from the product page.
- It checks that the page is a single card, and turns away non-card products and Japanese variants.
- Organize cards into folders. Each folder shows its total value.
- Quantity and notes per card, plus search.

**Price tracking**
- Stores the market and low price for each card, and appends every refresh to a price history.
- Prices refresh when the app starts, then once an hour while it's open. A card's detail window refreshes every 30 minutes, and there is a manual refresh button.
- The card detail view draws a price graph (all / 1W / 1M / 3M / 6M / 1Y) with current, high and low values.

**Watch list**
- Track cards you don't own yet.
- Shows the change since the last refresh and over roughly the last month.
- Shows a Windows tray notification when a refresh finds a card down 10% or more from the first price recorded for it.
- Move a watched card into your collection when you buy it.

**Scan a card from your screen**
- Click **Scan Card**, then drag a box around a card anywhere on your screen (a browser tab, a photo viewer, a stream).
- OpenCV finds the card's edges and crops to it. If it can't find a card shape, it uses your selection as is.
- Windows OCR reads the card name and card number (for example `OP01-001`), and the app searches TCGplayer for the match.
- You confirm or correct the match, then the card is saved with its image and current price. Scanning a card you already own adds to its quantity.

**Screen snip**
- Select a region of the screen to capture a card image.

**Local storage**
- Everything is stored as JSON and PNG files under `%APPDATA%\CardProgram` (`collection.json`, `folders.json`, `watchlist.json`, `cards\`). No account and no server.

## Tech stack

| Area | What it uses |
| --- | --- |
| Language / runtime | C# 12, .NET 8 |
| UI | WPF (with WinForms interop for the tray icon) |
| Embedded browser | Microsoft WebView2 |
| Persistence | Newtonsoft.Json |
| Image processing | OpenCvSharp4 |
| OCR | `Windows.Media.Ocr` (built into Windows) |
| Graphics | System.Drawing.Common |

## How it's organized

```
Models/      Card, WatchedCard, Folder, PricePoint (plain data + price-change helpers)
Services/    CardStorageService        load/save JSON and card images
             TcgPlayerScraperService   TCGplayer card search and price lookups (JSON endpoints, with a page-scrape fallback)
             ScreenCaptureService      Win32 screen capture for the snip and scan tools
             CardDetectionService      OpenCV card finder
             OcrService                Windows OCR with preprocessing and card-number matching
             TcgPlayerService          client for the official TCGplayer API (not used yet)
             AppSettingsService        stores API keys (not used yet)
*.xaml(.cs)  Windows and dialogs (main window, card viewer, browser add, snip overlay, scan confirm, ...)
```

### How a scan works

`ScanCard_Click` in `MainWindow.xaml.cs` runs the pipeline:

1. **Capture**: the region overlay returns a rectangle, and `ScreenCaptureService` grabs those pixels.
2. **Detect**: `CardDetectionService` runs grayscale, blur, Canny edges, dilation and contour finding, then keeps the largest four-sided shape with a card-like aspect ratio (about 2.5 x 3.5) and crops to it.
3. **Read**: `OcrService` upscales the image and runs Windows OCR at several contrast levels and crop regions. It pulls out a card number such as `OP01-001` and picks the most name-like line.
4. **Match**: `TcgPlayerScraperService` searches TCGplayer. If the name search finds nothing, it retries with the card number alone.
5. **Confirm and save**: `CardConfirmWindow` shows the match, and the card is saved with its image, product link and first price point.

### Still unused

The official API client (`TcgPlayerService`, plus a settings window for API keys) is built but not connected. The app currently uses TCGplayer's public search and price endpoints instead.

## Getting started

**Requirements**
- Windows 10 (build 19041) or newer
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) (already installed on most up-to-date Windows machines)

**Run it**

```bash
git clone https://github.com/LoganS00/CardProgram.git
cd CardProgram
dotnet run --project CardProgram.csproj
```

Or open `CardProgram.slnx` in Visual Studio 2022 and press F5.

## Known limitations

- Prices and search come from TCGplayer's public endpoints, which are undocumented and can change or break without notice.
- Scan accuracy depends on the image: a clear, straight-on card with a visible name works best, and busy backgrounds or glare can confuse edge detection and OCR. You always get a confirm step.
- One Piece only. Search, card-number matching and the game filter are One Piece specific.
- Windows only.
- No automated tests in the repo yet.
- The watch list refreshes when you click Refresh, not on a background timer.
- The 10% drop alert compares against the first price recorded, not the previous refresh.

## Roadmap

- Scan from a webcam or image file, not just the screen.
- Let the user pick between several search matches (for example different printings) instead of only the top result.
- Automatic watch list refresh with a configurable target price alert.
- Unit tests for the price-change logic, OCR text parsing and card detection.
- Support for more card games.

## About

Built by Logan Schinzing as a personal project while finishing a B.S. in Computer Software Engineering at WGU.

[GitHub](https://github.com/LoganS00) · [LinkedIn](https://www.linkedin.com/in/logan-schinzing-20416a273/)
