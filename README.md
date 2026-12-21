<p align="center">
  <img src="src/mdsava.jpg" width="600">
</p>

<h1 align="center">MDS SHADER</h1>

<p align="center">
  <strong>Automatic Shader & Texture Setup Add-on for Blender</strong>
</p>

<p align="center">
  Created by <strong>Mxray Design</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Blender-5.0.1%2B-orange?style=for-the-badge&logo=blender&logoColor=white">
  <img src="https://img.shields.io/badge/Call%20of%20Duty-Supported-111111?style=for-the-badge&logo=callofduty&logoColor=white">
  <img src="https://img.shields.io/badge/Status-Active-success?style=for-the-badge">
</p>

<p align="center">
  <a href="#-features">Features</a> •
  <a href="#-supported-games">Supported Games</a> •
  <a href="#-installation">Installation</a> •
  <a href="#-usage">Usage</a> •
  <a href="#-all-nodes">Nodes</a> •
  <a href="#-export-tools">Export Tools</a> •
  <a href="#-social-links">Social</a>
</p>

---

## ✦ About

**MDS Shader** is a custom Blender add-on designed to automatically set up shaders and textures for models from the **Call of Duty** series.

The add-on simplifies the workflow by automatically detecting textures and assigning them to customized shader setups, allowing you to get a properly configured material with minimal manual work.

> **Recommended Blender version:** `5.0.1+`

---

## ✨ Features

- 🎨 **Automatic shader setup**
- 🖼️ **Automatic texture detection**
- ⚙️ Custom **MDS shader nodes**
- 🔄 **DirectX / OpenGL normal map control**
- 🧩 Support for multiple Call of Duty titles
- 📦 Works directly with exported game assets
- 🚫 **No texture conversion required**
- 🎛️ Custom UI designed specifically for the workflow
- 🧱 Includes specialized shader nodes for different material types

---

## 🎮 Supported Games

Currently supported Call of Duty games:

| Game                                | Support |
| ----------------------------------- | :-----: |
| Call of Duty: Modern Warfare (2019) |    ✅    |
| Call of Duty: Modern Warfare II     |    ✅    |
| Call of Duty: Modern Warfare III    |    ✅    |
| Call of Duty: Black Ops 6           |    ✅    |
| Call of Duty: Black Ops 7           |    ✅    |
| Call of Duty: Modern Warfare 4      |    ✅    |

> More games may be supported in future versions.

---

## 🖥️ Preview

<p align="center">
  <a href="https://www.youtube.com/watch?v=hpri0gLGo-Y">
    <img src="src/123.jpg" width="900">
  </a>
</p>

<p align="center"><i>Click the image to watch the video</i></p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=_7r-SiWezrQ">
    <img src="src/weapon.jpg" width="900">
  </a>
</p>

<p align="center"><i>Weapon shader / material workflow</i></p>

---

# 📦 Installation

### Requirements

- **Blender 5.0.1 or newer**
- Supported Call of Duty game assets
- Exported model in `.cast` format
- Textures in one of the supported formats

### Supported texture formats

```text
.tiff
.dds
.png
.tga
```

### Installation

1. Download the latest version of **MDS Shader**.
2. Open Blender.
3. Go to:

```text
Edit → Preferences → Extensions
```

4. Install the MDS Shader add-on.
5. Enable the add-on.
6. Restart Blender if required.

---

# 🚀 Usage

MDS Shader is designed to make the material setup as automatic as possible.

Simply provide the exported model and its textures, and the add-on will detect the available texture maps and build the appropriate shader setup.

### Important

> **You do NOT need to convert your textures before using the add-on.**

Keep the original texture files in their original formats.

---

# 🔵 DirectX / OpenGL

The add-on includes a **DirectX / OpenGL** slider that controls the normal-map orientation used by the shader workflow.

This is especially important when exporting normal maps through **SALUKI**.

| Normal Map | Value |
| ---------- | :---: |
| DirectX    |  `0`  |
| OpenGL     |  `1`  |

### Recommended settings

```text
DirectX → 0
OpenGL  → 1
```
## 🪟 Addon sections

The addon has 7 sections for you to work with:
1. Main, for updating the add-on and downloading textures
2. For adjusting materials to specific settings
3. For loading camo textures onto weapons _(this window still doesn't work. I haven't yet figured out how to handle complex camo textures, so there's no point in using it for now)_
4. For sprite sheet image uploads, the section automatically animates them
5. Quick-access buttons for editing specific settings on material textures
6. A window where you can quickly load 3D models
7. A library of exported animations that you can modify or delete for a selected skeleton

<p align="center">
  <img src="src/sections.jpg" width="1000">
</p>

---

# 📁 Texture Folder Structure

The addon supports 2 types of `_images` folders.

### ✅ Option 1

```text
_Images/
├── body_c.dds
├── body_n.dds
├── body_s.dds
├── weapon_c.dds
├── weapon_n.dds
└── weapon_s.dds
```

### ✅ Option 2

```text
_Images/
├── material_name/
│   ├── body_c.dds
│   └── body_n.dds
│
├── material_name/
│   ├── weapon_c.dds
│   └── weapon_n.dds
```

> **The `_Images` folder should not contain material-named subfolders.**
> Put the texture files directly inside `_Images`.

---

# ⚠️ Important

> [!WARNING]
> MDS Shader currently supports images in:
>
> `.tiff` • `.dds` • `.png` • `.tga`
>
> Models must be exported in `.cast` format.

---

# 🧩 ALL NODES

<p align="center">
  <img src="src/nodes.jpg" width="1000">
</p>

MDS Shader includes a collection of custom shader nodes designed specifically for the supported Call of Duty material workflow.

---

# 🛠️ Export Tools

## Programs I use to export models

The following tools are used for the model extraction/export workflow:

- **[Cordycep](https://github.com/Scobalula/Cordycep) _(The page contains an old version. The current version is available on the developer's Discord channel)_**
- **[Saluki](https://github.com/echo000/saluki-releases)**

### dest1yo's Discord

All necessary export tools can be found in the official community:

<p align="center">

[**🔗 Official dest1yo's Discord**](https://discord.gg/VKWWHd9tf)

</p>

---

# ⚙️ My SALUKI Settings

**The required setting is highlighted in blue**
<p align="center">
  <img src="src/2tutor.png" width="1000">
</p>

These are the settings I currently use with **SALUKI** when preparing assets for MDS Shader.

---

# 🆕 MDS SHADER V2

A new version of MDS Shader is currently being developed with an updated workflow and improved UI.

<p align="center">
  <img src="src/v2info.png" width="1000">
</p>

### What's new in V2?

- ✨ New UI
- 🎨 Improved shader workflow
- ⚡ Faster material setup
- 🧩 Improved texture detection
- 🛠️ New tools and utilities
- 🔧 Better Blender 5.x integration

> More information and tutorials will be added as development continues.

---

# 📚 MDS SHADER V2 update tutorial

For tutorials and demonstrations, check the videos above or visit my social pages.

<p align="center">
  <a href="https://youtu.be/-02De-ruIGA?si=mgDuJd-kTpe_t45d">
    <img src="src/v2tutor.jpg" width="900">
  </a>
</p>

---

# 🌐 Social Links

<p align="center">

<a href="https://open3dlab.com/user/171587/">
  <img src="https://img.shields.io/badge/Open3DLab-Profile-222222?style=for-the-badge">
</a>

<a href="https://www.pinterest.com/mxrdsng/mxraydesign/">
  <img src="https://img.shields.io/badge/Pinterest-MxrayDesign-E60023?style=for-the-badge&logo=pinterest&logoColor=white">
</a>

<a href="https://steamcommunity.com/id/dilifamusic/">
  <img src="https://img.shields.io/badge/Steam-Dilifa-171A21?style=for-the-badge&logo=steam&logoColor=white">
</a>

<a href="https://www.instagram.com/prod.dilifa/">
  <img src="https://img.shields.io/badge/Instagram-@prod.dilifa-E4405F?style=for-the-badge&logo=instagram&logoColor=white">
</a>

</p>

<p align="center">

**Discord:** `DILIFA`

</p>

---

<h3 align="center">MDS SHADER</h3>

<p align="center">
  <i>Made for Call of Duty asset creators.</i>
</p>

<p align="center">
  <strong>Created by Mxray Design</strong>
</p>
