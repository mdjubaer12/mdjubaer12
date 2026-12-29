<a href="https://mdjubaer12.github.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="100%" alt="Md Jubaer Rahman, Medical Image Analysis and Clinical AI Researcher">
  </picture>
</a>

<p>
  <a href="https://mdjubaer12.github.io"><img src="assets/link-website.svg" height="34" alt="Website"></a>
  <a href="https://scholar.google.com/citations?user=bSi8hSQAAAAJ&hl=en"><img src="assets/link-scholar.svg" height="34" alt="Google Scholar"></a>
  <a href="https://www.linkedin.com/in/jubaer-rahman-a57b96192/"><img src="assets/link-linkedin.svg" height="34" alt="LinkedIn"></a>
  <a href="mailto:jubaerr27@gmail.com"><img src="assets/link-email.svg" height="34" alt="Email"></a>
</p>

My research examines how well medical imaging models generalize to new patients, scanners and hospitals. I currently work as a remote researcher in the [lab of Professor Ulas Bagci](https://bagcilab.com/) at Northwestern University, Chicago, IL, USA.

## Ongoing research

<table>
  <tr>
    <th width="50%">3D CBCT</th>
    <th width="50%">Retinopathy of prematurity</th>
  </tr>
  <tr>
    <td align="center"><a href="https://mdjubaer12.github.io/projects.html"><img src="assets/3d-cbct.webp" width="380" alt="Illustration: 3D jaws that turn and become see-through, showing separately colored teeth, canals and sinuses"></a></td>
    <td align="center"><a href="https://mdjubaer12.github.io/projects.html"><img src="assets/retina.webp" width="320" alt="Illustration: infant retina that changes into a map of arteries in red and veins in blue"></a></td>
  </tr>
  <tr>
    <td valign="top">Tooth segmentation, missing tooth detection and morphological measurement in cone-beam CT.</td>
    <td valign="top">Artery and vein segmentation in infants treated with anti-VEGF injections, to study persistent avascular retina.</td>
  </tr>
</table>

For my master's thesis, I am creating a Bangladesh-representative fundus image dataset for semi-supervised detection and grading of diabetic retinopathy.

## Code

Click a project to open it.

<details>
<summary><b>Periapical radiograph classification</b>, Best Paper Award at IEEE ICSPIS 2026</summary>
<br>

Compares pretrained networks on dental X-rays with patient-level splits, and tests the best one across two clinics.

`PyTorch` `TorchXRayVision` `DenseNet` `EfficientNet` `ResNet` `Grad-CAM`

[Repository](https://github.com/mdjubaer12/icspis2026DentIRO) · [Preprint](https://arxiv.org/abs/2609.14703)

</details>

<details>
<summary><b>GAVE2 challenge</b>, 9th of 247 at MICCAI 2026</summary>
<br>

Segments retinal arteries and veins in color fundus and fluorescein angiography images, then estimates vascular biomarkers. Team PixelPulse.

`PyTorch` `MONAI` `U-Net` `ConvNeXt` `DINOv3` `Image registration` `Docker`

[Repository](https://github.com/mdjubaer12/MICCAI2026-Challenge-GAVE2)

</details>

<details>
<summary><b>Dengue classifiers across hospitals</b>, presented at ICCIT 2026</summary>
<br>

Tests whether classifiers trained on routine blood counts from one hospital still work at another, and recalibrates them when they do not.

`Python` `Calibration` `SHAP` `LIME`

[Repository](https://github.com/mdjubaer12/dengue-recalibration-xai)

</details>

<details>
<summary><b>BanglaTraffic-18</b>, manuscript submitted</summary>
<br>

A dataset of 18 vehicle types seen on roads in Bangladesh, with YOLOv8 to v12 trained on it.

`YOLO` `TensorFlow` `Streamlit`

[Repository](https://github.com/mdjubaer12/BanglaTraffic-18) · [Dataset](https://universe.roboflow.com/bd-poribohon/banglatraffic-18)

</details>

All papers are on the [publications page](https://mdjubaer12.github.io/publications.html).
