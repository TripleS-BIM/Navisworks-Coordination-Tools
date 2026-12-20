<h1 align="center">Navisworks Coordination Tools</h1>

<p align="center">
  Three free one-click add-ins for <b>Autodesk Navisworks Manage &amp; Simulate 2025, 2026 and 2027</b><br>
  <b>Element Search</b> · <b>Select by Revit ID</b> · <b>Section Box Fit</b>
</p>

<p align="center">
  <a href="https://github.com/TripleS-BIM/Navisworks-Coordination-Tools/raw/main/Navisworks_Coordination_Tools_V.02.zip"><b>⬇️ Download the latest version</b></a>
  &nbsp;·&nbsp;
  <a href="https://youtu.be/XH0S5vG-84Y">▶️ Watch the 2-minute demo</a>
  &nbsp;·&nbsp;
  <a href="https://apps.autodesk.com/NAVIS/en/Detail/Index?id=2081208833373848219&appLang=en&os=Win64">Autodesk App Store</a>
</p>

<p align="center">
  <a href="https://youtu.be/XH0S5vG-84Y"><img src="https://img.youtube.com/vi/XH0S5vG-84Y/maxresdefault.jpg" width="720" alt="Watch the demo on YouTube"></a>
</p>

After installing, the three buttons appear on the **Tool add-ins** tab: **Select by Revit ID**, **Element Search** and **Section Box Fit**.

---

## 🔎 Element Search

Find elements by name inside the model files you choose, and see how many were selected.

1. **Step 1 – Model files:** type part of a file name, e.g. `ST` (structural) or `ST;AR`. Files nested inside an NWD are listed too. Leave empty for all files, or click files to use only some.
2. **Step 2 – Element name:** type the name you are looking for.
3. Press **Search & Select** (or Enter). The window shows the number of selected elements.
4. Use **Zoom to result**, **Show only result**, **Hide result** or **Show all**. **Tip:** leave Step 2 empty and the buttons work on the Step 1 files directly. Type `ST` in Step 1 and press **Show only result** to see only the structural files.

| You type | It finds |
|---|---|
| `W14` | W14x109, W14x31, W14x90 … (name contains W14) |
| `W14*` | names that **start** with W14 |
| `*x109` | names that **end** with x109 |
| `W14x?09` | `?` = one unknown character → W14x109, W14x209 |
| `"W14x109"` | exactly this name only |
| `W14;W10` | all W14 and all W10 |

Upper / lower case does not matter.

## 🎯 Select by Revit ID

Navisworks has no built-in way to select by Revit Element ID, but clash reports, RFIs and Revit warnings all use it.

1. Copy IDs from a clash report, an RFI, or Revit (**Manage › IDs of Selection**).
2. Click **Select by Revit ID** and paste the IDs (separated by spaces, commas or new lines).
3. Click **Select**. Missing IDs are listed.
4. **Zoom**, cut a **Section box** around them, **Clear section**, or use **Move / Rotate / Scale**.

## 📦 Section Box Fit

Select elements and click **Section Box Fit** (or press **Ctrl+Shift+B**): sectioning turns on in Box mode, the box is fitted to the selection, the view zooms in and the **Scale** tool is ready.
Tip: right-click the button → **Add to Quick Access Toolbar**.

---

## ⬇️ Install

1. Download **Navisworks_Coordination_Tools_V.02.zip** from [this link](https://github.com/TripleS-BIM/Navisworks-Coordination-Tools/raw/main/Navisworks_Coordination_Tools_V.02.zip).
2. Close Navisworks.
3. Extract the zip and double-click **Install.bat**.
4. Open Navisworks 2025, 2026 or 2027 → **Tool add-ins** tab.

**Uninstall:** run **Uninstall.bat** (or delete `%APPDATA%\Autodesk\ApplicationPlugins\Navisworks_Coordination_Tools.bundle`).

> Windows may show a "downloaded from the internet" warning. The installer unblocks the files automatically.

## Requirements

- Autodesk Navisworks **Manage** or **Simulate** 2025, 2026 or 2027 (Windows 64-bit)
- Select by Revit ID needs models exported from Revit (NWC) that carry the Element ID property.

## Privacy

The add-ins run locally, make no network connections and collect no data. They only write a small troubleshooting log to the Windows temporary folder.

## Support

Questions, bugs or ideas: **tech.sabrisalah@gmail.com**, or open an [issue](https://github.com/TripleS-BIM/Navisworks-Coordination-Tools/issues) with your Navisworks version and a screenshot.

---

<p align="center">Made by <b>Triple S</b> – Sabry Salah, Structural BIM Coordinator</p>
