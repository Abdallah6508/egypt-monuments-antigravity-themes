# 24 Monuments of Egypt — Google Antigravity UI Theme Pack

24 custom **Google Antigravity** UI themes (**16 Dark**, **8 Light**) celebrating Egypt's timeless architectural and natural heritage across the eras — pairing realistic fine-art photography with image-sampled, WCAG AA-verified surface and syntax palettes.

- **Single unified plugin:** `egypt-monuments-themes/` (`24` themes, well within Antigravity's 32-theme-per-plugin limit)
- **Wallpapers:** `home` at `94%` opacity, `chat` at `22%` opacity for comfortable reading & coding
- **Accessibility:** Every theme verified above **WCAG AA** (`>= 5.17:1` minimum contrast across UI & syntax tokens)

---

## Install in 10 Seconds (Inside Antigravity)

Paste this prompt into any **Google Antigravity** chat:

```text
Download and unzip https://github.com/Abdallah6508/egypt-monuments-antigravity-themes/releases/download/v2.0.0/egypt-monuments-24-themes-pack.zip, copy egypt-monuments-themes into ~/.gemini/config/plugins/, and show me how to apply an Egypt theme.
```

---

## Manual Install

### macOS / Linux
```bash
curl -L -o egypt-monuments-24-themes-pack.zip \
  https://github.com/Abdallah6508/egypt-monuments-antigravity-themes/releases/download/v2.0.0/egypt-monuments-24-themes-pack.zip
unzip -o egypt-monuments-24-themes-pack.zip -d egypt-pack
mkdir -p ~/.gemini/config/plugins
cp -r egypt-pack/egypt-monuments-themes ~/.gemini/config/plugins/
```

### Windows (PowerShell)
```powershell
Invoke-WebRequest -Uri "https://github.com/Abdallah6508/egypt-monuments-antigravity-themes/releases/download/v2.0.0/egypt-monuments-24-themes-pack.zip" -OutFile "egypt-monuments-24-themes-pack.zip"
Expand-Archive -Path "egypt-monuments-24-themes-pack.zip" -DestinationPath "egypt-pack" -Force
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.gemini\config\plugins" | Out-Null
Copy-Item -Recurse -Force "egypt-pack\egypt-monuments-themes" "$env:USERPROFILE\.gemini\config\plugins\"
```

Then:
1. Open **Google Antigravity** -> **Customizations** -> **Plugins** and confirm **Egypt Monuments Themes** is enabled (refresh or restart the app if the newly copied directory has not surfaced yet).
2. Open **Customizations** -> **Themes** (or **Settings** -> **Appearance** -> **Preset**) and click **Apply** on your favorite Egyptian monument.

---

## Included Themes (`24`)

### Giza & Memphite Necropolis (`6`)
| Theme | Mode |
| :--- | :--- |
| **Giza — Golden Sunset** | Dark |
| **Giza — Twilight Dunes** | Dark |
| **Giza — Starry Night** | Dark |
| **Giza — Sphinx Sound & Light** | Dark |
| **Saqqara — Step Pyramid Morning** | Light |
| **Dahshur — Bent Pyramid Amber** | Dark |

### Upper Egypt — Luxor, Aswan, Qena, Edfu & Sohag (`10`)
| Theme | Mode |
| :--- | :--- |
| **Luxor — Karnak Hypostyle Glow** | Dark |
| **Luxor — Temple Avenue Dusk** | Dark |
| **Luxor — Hatshepsut Limestone Dawn** | Light |
| **Luxor — Valley of the Kings Canyon** | Dark |
| **Aswan — Abu Simbel First Light** | Dark |
| **Aswan — Philae Island Morning** | Light |
| **Qena — Dendera Temple Night** | Dark |
| **Edfu — Temple of Horus Noon** | Light |
| **Aswan — Kom Ombo Nile Dusk** | Dark |
| **Sohag — Abydos Sacred Reliefs** | Light |

### Historic Cairo (`4`)
| Theme | Mode |
| :--- | :--- |
| **Cairo — Saladin Citadel Sunset** | Dark |
| **Cairo — Al-Muizz & Lanterns** | Dark |
| **Cairo — Sultan Hassan Marble** | Light |
| **Cairo — Baron Empain Dusk** | Dark |

### Alexandria, Siwa, Sinai & Western Oases (`4`)
| Theme | Mode |
| :--- | :--- |
| **Alexandria — Qaitbay Mediterranean** | Light |
| **Siwa — Shali Fortress Dusk** | Dark |
| **Sinai — St. Catherine Granite** | Dark |
| **Kharga — Hibis Oasis Sunlight** | Light |
