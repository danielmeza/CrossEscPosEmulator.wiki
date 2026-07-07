# Blazor Web App (`samples/CrossEscPos.Web`)

A **Blazor WebAssembly** app that runs the whole emulator in the browser: feed it ESC/POS, see the
rendered receipt, and **switch the render engine at runtime** — managed **ImageSharp** (default) or
native **SkiaSharp**. It's the showcase for the managed backend: with ImageSharp there's **no native
relink** and the runtime stays the stock size.

```mermaid
flowchart LR
    input["paste text / upload file / sample"] --> host["EmulatorHost<br/>(ReceiptPrinter + active backend)"]
    host -->|"Render()"| png["PNG (data URI)"]
    png --> view["&lt;ReceiptView&gt; (Razor)"]
    host --> state["PrinterState"] --> panel["&lt;PrinterStatePanel&gt; (Razor)"]
    selector["engine selector"] -->|"UseBackend()"| host
```

## Run it

```sh
dotnet run --project samples/CrossEscPos.Web
```

Opens a dev server; the page auto-renders a sample ticket. Pick the engine on the left, paste ESC/POS
text or upload a `.escpos` file, and the receipt renders on the fly. The active engine is remembered
across reloads (`localStorage`).

> **Building requires the `wasm-tools` workload** (`dotnet workload install wasm-tools`). Because the app
> includes **both** engines, SkiaSharp's native `libSkiaSharp.a` is relinked into the runtime
> (`dotnet.native.wasm` ≈ 23 MB). ImageSharp alone needs none of that — that's the whole point of the
> managed backend; the app carries Skia only so you can A/B the two engines in one place.

## How it's wired

The app is a thin shell over the same headless `Core` the desktop uses — the only browser-specific part
is the composition root.

| Piece | Role |
| --- | --- |
| `RenderBackend` | A small **named registry** — resolves `"imagesharp"` / `"skia"` to a factory + typefaces + encoder triple |
| `EmulatorHost` | Owns the `ReceiptPrinter` and the active backend; `Render(bytes)`, `UseBackend(id)`, exposes `Receipts` + `State` |
| `ReceiptView.razor` | Shows one receipt as a PNG with a download link (the Razor analogue of the Avalonia `ReceiptView`) |
| `PrinterStatePanel.razor` | Two-way binds the `PrinterState` (online, cover, paper, drawer, …) |

Switching the engine simply re-creates the printer with the other backend triple and re-renders the
current input — the core, the receipt model, and the Razor components are all backend-agnostic:

```csharp
public void UseBackend(string id)
{
    var next = RenderBackend.ById(id);      // "imagesharp" | "skia"
    if (next.Id == _backend.Id) return;
    _backend = next;
    Rebuild(preserveState: true);            // new factory/typefaces/encoder; replay last input
}
```

## Live connections (Web Serial / WebUSB)

Beyond paste/upload, the app can receive a **live ESC/POS session** from real hardware via the
**Web Serial** and **WebUSB** APIs — the browser analogue of the desktop transports. The *Live
connections* panel exposes a **Connect** button for each; a connected device streams ESC/POS straight
into the emulator and the printer's status replies (`DLE EOT`, `GS r`, Automatic Status Back — driven by
the state panel) go back over the same link.

- `WebSerialTransport` ⇄ `SerialServer`, `WebUsbTransport` ⇄ `UsbPrinter` — both implement
  `IReceiptTransport : IPrinterResponder` and feed `EmulatorHost.FeedLive`, so the core logic is
  identical to desktop.
- Needs a **Chromium** browser, a **secure context** (HTTPS or `localhost`), and a **user gesture** for
  the device picker. Feature-detected — the buttons show *unsupported* where the API is absent.

See **[Transports → Browser transports](Transports#browser-transports-web-serial--webusb)** for the data
flow and the WebUSB endpoint-direction note.

## Publish

```sh
dotnet publish samples/CrossEscPos.Web -c Release -o publish/web
```

`publish/web/wwwroot/` is a static site (no server runtime) you can host anywhere — GitHub Pages, a CDN,
any static host. Serve `_framework/` as static files.

## Embedding the pipeline in your own Blazor app

Don't need the demo UI? Reference `CrossEscPos.Core` + `CrossEscPos.Rendering.ImageSharp` and call the
two-line pipeline from [Getting Started](Getting-Started) — the managed backend means it "just works" in
WASM with no extra toolchain:

```csharp
var printer = new ReceiptPrinter(PaperConfiguration.Default,
    new ImageSharpImageFactory(), new ImageSharpTypefaceProvider());
printer.FeedEscPos(bytes);
byte[] png = new ImageSharpImageEncoder().EncodePng(printer.CurrentReceipt.Render());
// → data:image/png;base64,{Convert.ToBase64String(png)} into an <img>
```
