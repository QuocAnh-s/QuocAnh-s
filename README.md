<div align="center">
  <img src="./assets/header.svg" alt="Huynh Quoc Anh — Computer Science Student @ IUH" width="100%" />
</div>

<br/>

<div align="center">

[![Email](https://img.shields.io/badge/Email-huynhquocanh11112222%40gmail.com-0f172a?style=for-the-badge&logo=gmail&logoColor=38bdf8&labelColor=1e293b)](mailto:huynhquocanh11112222@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0f172a?style=for-the-badge&logo=linkedin&logoColor=38bdf8&labelColor=1e293b)](https://www.linkedin.com/in/qu%E1%BB%91c-anh-undefined-2611113a8/)
[![CI](https://img.shields.io/github/actions/workflow/status/QuocAnh-s/water-meter-ocr-edge/ci.yml?style=for-the-badge&label=Flagship%20CI&labelColor=1e293b)](https://github.com/QuocAnh-s/water-meter-ocr-edge/actions)

</div>

---

### Achievements & Research

- **Co-author — Student Scientific Research Paper (Successfully Defended, Faculty Level — FIT, IUH):** *MeterReadAI: A Deep Learning-based Water Meter Digit Recognition System* ([original team repo](https://github.com/GiaThinh110605/MeterReadAI)). Contributed `YOLOE-v8s-seg` training, Tesseract OCR baseline evaluation, dataset labeling, and billing rules specification.

---

### Core Stack

<p align="left">
  <img src="https://skillicons.dev/icons?i=python,java,cs,pytorch,opencv,fastapi,docker,git,githubactions,sqlite,mysql,unity,linux&theme=dark&perline=13" alt="Tech Stack" />
</p>

> `Python` · `PyTorch` · `Ultralytics YOLO` · `ONNX Runtime` · `OpenCV` · `Tesseract` · `FastAPI` · `Java Web` · `Docker` · `Pytest` · `GitHub Actions`

---

### Featured Projects

<table>
  <tr>
    <td width="56%" valign="top">
      <h4 align="left">
        <a href="https://github.com/QuocAnh-s/water-meter-ocr-edge">water-meter-ocr-edge</a>
      </h4>
      <p>
        End-to-end water meter reading microservice built for pure CPU <b>ONNX Runtime</b>
        (no PyTorch required at inference). Combines <b>YOLO11n-seg</b> instance segmentation,
        <b>4-point perspective rectification</b>, pluggable <b>CRNN-CTC / Tesseract OCR</b>,
        and human-in-the-loop billing safety guards behind a CLI, REST API &amp; 1-click Web UI.
      </p>
      <p>
        <code>11.1 MB ONNX</code> · <code>~64ms CPU</code> · <code>25 CI Tests</code> · <code>Docker</code>
      </p>
    </td>
    <td width="44%" align="center" valign="middle">
      <a href="https://github.com/QuocAnh-s/water-meter-ocr-edge">
        <img src="https://raw.githubusercontent.com/QuocAnh-s/water-meter-ocr-edge/main/docs/demo_overlay.png" alt="YOLO11n-seg Segmentation & Oriented Box" width="100%" />
      </a>
      <br/>
      <img src="https://raw.githubusercontent.com/QuocAnh-s/water-meter-ocr-edge/main/docs/demo_rectified_crop.png" alt="Perspective-Rectified Dial Crop" width="88%" />
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h4 align="left">
        <a href="https://github.com/QuocAnh-s/VeBinhCoThach">VeBinhCoThach</a> <sub>(Team Project)</sub>
      </h4>
      <p>
        2D Tower Defense mobile game built with <b>Unity (URP 2D)</b> and <b>ARCore</b>,
        integrating a custom <b>3-layer CNN</b> gesture recognizer (<code>98.07%</code> test accuracy)
        deployed via <b>FastAPI</b>, <b>Docker</b>, and <b>Adafruit IO</b> telemetry.
      </p>
      <p>
        <code>Unity C#</code> · <code>TensorFlow / Keras</code> · <code>FastAPI</code> · <code>Docker</code>
      </p>
    </td>
  </tr>
</table>

---

### How I Build

| Edge Computer Vision | Backend & Reliability | Engineering Hygiene |
| :--- | :--- | :--- |
| Export trained models to **ONNX**, rectify real-world distortion, and benchmark latency honestly on CPU. | Expose models via typed **FastAPI / HTTP APIs** supporting multipart uploads, strict input checks & plausibility rules. | Package with **Docker**, deterministic **unit/integration tests**, and automated **GitHub Actions CI**. |
