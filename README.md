<div align="center">
<img src="logo.svg" alt="PeelLab logo" width="110">

# 🍌 PeelLab
**Explore the science of banana color and condition.**

[![Live Website](https://img.shields.io/badge/OPEN_LIVE_DEMO-176747?style=for-the-badge)](https://peellab-app.vercel.app)
[![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f6d33c?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![TensorFlow.js](https://img.shields.io/badge/AI-TensorFlow.js-f48a32?style=for-the-badge&logo=tensorflow&logoColor=white)](https://www.tensorflow.org/js)

<img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=19&duration=3200&pause=900&color=176747&center=true&vCenter=true&width=600&lines=Upload+a+photo.+Explore+color.;Understand+what+a+banana+looks+like.;Turn+everyday+fruit+into+a+science+experiment." alt="Animated PeelLab message">

</div>

---

## 🌱 What is PeelLab?
**PeelLab** is a simple browser-based science project for exploring the *visible condition* of bananas. Upload a banana photo, enter a measured mass, analyze visible peel colors, and generate a downloadable scientific observation.

This is an educational experiment, **not** a food-safety assessment or laboratory-grade ripeness test.

## ✨ Features

| Feature | Description |
| --- | --- |
| 📷 **Image upload** | Select a banana photograph. |
| 🧠 **Banana detection** | Uses TensorFlow.js and COCO-SSD in the browser. |
| 🎨 **Color analysis** | Examines visible colors with image processing and HSV thresholds. |
| ⚖️ **Measured mass** | Enter a real weight in grams or kilograms. |
| 🔬 **Scientific observation** | Generate a clear interpretation with reasoning and caveats. |
| 📄 **Download** | Save the observation as a plain-text report. |
| 🌿 **Animated welcome** | Farm-themed interactive intro with minimalist PeelLab branding. |

## 🔍 Advanced AI Vision Lab

- Actual banana bounding box and COCO-SSD detection score.
- Color-coded segmentation and original sampled-pixel view.
- Side-by-side fresh and old sample comparison, held temporarily in memory.
- Manual spoilage checklist and conditional eating-suitability guidance in the downloadable report.

The detection score is not a food-safety probability. Brown peel alone does not prove spoilage. Comparing two different bananas does not measure mass loss over time.

## 🚀 Use it in four steps

**1. Upload an image.** Choose a well-lit photo containing a banana.

**2. Apply weight and color.** Enter the mass you measured. PeelLab analyzes colors from the image.

**3. Manual safety inspection.** Check the fruit for spoilage signs.

**4. Observe.** Generate and download the scientific observation.

👉 **[Try PeelLab now](https://peellab-app.vercel.app)**

## 🔬 How it works

```mermaid
flowchart TD
A["📷 Upload a photo"] --> B["🧠 Detect banana with COCO-SSD"]
B --> C["🎨 Analyze visible color pixels"]
D["⚖️ Enter measured mass"] --> E["🔬 Scientific observation"]
C --> E
E --> F["📄 Download text report"]
```

Colors can vary with lighting, background, shadows and camera settings. The mass is supplied manually, not estimated from the photo.

## 🛠️ Built with
- **HTML, CSS and JavaScript** for the interface
- **TensorFlow.js and COCO-SSD** for object detection
- **Canvas** for image and color measurements
- **SVG** for vector artwork and logo animation
- **Vercel** for hosting

## 💻 Run it locally

```bash
git clone https://github.com/ameer-maro/Peel-Lab.git
cd Peel-Lab
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000). An internet connection is required to load the machine-learning libraries from the CDN.

## 📁 Files

```text
Peel-Lab/
├── index.html     # Full interactive application
├── logo.svg       # Animated minimalist P logo
├── farm.svg       # Daytime farm illustration fallback
└── README.md      # This project guide
```

## ⚠️ Scientific limitations
A photograph can reveal visible color, but **cannot determine microbial contamination, internal quality or whether food is safe to eat**. The report is for observation and learning, and should not be treated as a food safety certification.

---

<div align="center">

**🍌 Simple experiments. Better questions.**

[**🌍 Launch PeelLab**](https://peellab-app.vercel.app) · [**👨‍💻 GitHub profile**](https://github.com/ameer-maro)

</div>
