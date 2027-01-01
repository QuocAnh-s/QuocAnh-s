<div align="center">
  <img src="./assets/header.svg" alt="Huynh Quoc Anh — Computer Science Student @ IUH" width="100%" />
</div>

<br/>

<div align="center">

[![Email](https://img.shields.io/badge/Email-huynhquocanh11112222%40gmail.com-0f172a?style=for-the-badge&logo=gmail&logoColor=38bdf8&labelColor=1e293b)](mailto:huynhquocanh11112222@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-quocanh--s-0f172a?style=for-the-badge&logo=linkedin&logoColor=38bdf8&labelColor=1e293b)](https://www.linkedin.com/in/quocanh-s)
[![Paper](https://img.shields.io/badge/SSRC%202026-Published%20Paper-0f172a?style=for-the-badge&logo=googlescholar&logoColor=10b981&labelColor=1e293b)](https://ssrc.fit.iuh.edu.vn/conf/article/view/500)
[![CI](https://img.shields.io/github/actions/workflow/status/QuocAnh-s/water-meter-ocr-edge/ci.yml?style=for-the-badge&label=Flagship%20CI&labelColor=1e293b)](https://github.com/QuocAnh-s/water-meter-ocr-edge/actions)

</div>

---

### Publication & Award

> 🏆 **Best Presentation Award (*Giải Trình Bày Xuất Sắc*)** — 2nd Student Scientific Research Conference (SSRC 2026), Faculty of Information Technology, Industrial University of Ho Chi Minh City (IUH)

- **Paper:** [*MeterReadAI: Phân đoạn vùng số và nhận dạng chỉ số đồng hồ nước bằng YOLO và CRNN*](https://ssrc.fit.iuh.edu.vn/conf/article/view/500) — Published in *International Student Scientific Research Journal on ICT (SSRC)*, Vol. 2, No. 2 (2026), Computer Science & Data Science track.
- **Co-authors:** Nguyen Le Nguyen Khanh, Lam Gia Thinh, Tran Quang Hung, **Huynh Quoc Anh**, Pham Dang Khoa, Vo Nguyen Bao Duy, Nguyen Ngo Cong Hung, Le Thi Vinh Thanh.
- **Links:** [Published Article (SSRC)](https://ssrc.fit.iuh.edu.vn/conf/article/view/500) · [Team Live Demo (Hugging Face)](https://huggingface.co/spaces/Thinh11062005/MeterReadAI) · [Team Research Repo](https://github.com/GiaThinh110605/MeterReadAI) · [My Edge Deployment](https://github.com/QuocAnh-s/water-meter-ocr-edge)
- **My Contribution in Team Research:** Trained & benchmarked `YOLOE-v8s-seg` across D1–D4 (ablation against closed-set YOLO nano), implemented Zacharias et al. image preprocessing & Tesseract 5 OCR baseline (`3.18%–3.54%` SA vs `89.96%–95.96%` CRNN), labeled D4 sequences, and specified water tariff/billing validation rules.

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
        Standalone edge-deployment microservice extending our <b>SSRC 2026 MeterReadAI</b> research
        for pure CPU <b>ONNX Runtime</b> (zero PyTorch required). Combines <b>YOLO11n-seg</b>
        instance segmentation, <b>4-point perspective rectification</b>, pluggable
        <b>CRNN-CTC / Tesseract OCR</b>, and human-in-the-loop billing safety guards behind a CLI,
        REST API &amp; 1-click Web UI.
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
    <td width="56%" valign="top">
      <h4 align="left">
        <a href="https://github.com/QuocAnh-s/gesture-spell-api">gesture-spell-api</a>
      </h4>
      <p>
        Zero-TensorFlow gesture recognition microservice extracted &amp; upgraded from our
        2D Tower Defense game <a href="https://github.com/QuocAnh-s/VeBinhCoThach"><b>Vệ Binh Cổ Thạch</b></a>.
        Runs the trained 3-layer Quick, Draw! CNN (<b>98.07%</b> accuracy, 220k params) in
        <b>pure vectorized NumPy</b> (<code>2.71 ms</code> CPU latency), adds multi-signal
        <b>OOD stroke rejection</b> (confidence + entropy + margin), and ships an
        <b>interactive HTML5 Drawing Canvas UI</b>, Unity-compatible REST API &amp; Docker.
      </p>
      <p>
        <code>803 KB Pure NumPy</code> · <code>2.71ms CPU</code> · <code>13 CI Tests</code> ·
        <a href="https://quocanh-s.github.io/gesture-spell-api/"><b>Live Browser Demo ↗</b></a>
      </p>
    </td>
    <td width="44%" align="center" valign="middle">
      <a href="https://github.com/QuocAnh-s/gesture-spell-api">
        <img src="https://raw.githubusercontent.com/QuocAnh-s/gesture-spell-api/main/docs/confusion-matrix.png" alt="Gesture CNN Confusion Matrix (98.07% Accuracy)" width="100%" />
      </a>
    </td>
  </tr>
  <tr>
    <td width="56%" valign="top">
      <h4 align="left">
        <a href="https://github.com/QuocAnh-s/video-subtitle-summarizer">video-subtitle-summarizer</a>
      </h4>
      <p>
        Hierarchical video transcript &amp; subtitle summarization system fine-tuned on
        <b>VT-SSum</b> (<b>BART-large-cnn</b> <code>41.60%</code> ROUGE-1 / <code>0.8541</code>
        BERTScore-F1 &amp; <b>T5-small</b>). Solves 1024-token truncation via sentence-aligned
        <b>Map-Reduce chunking</b>, generates <b>timestamped chapters</b> from <code>.srt/.vtt</code>
        or YouTube URLs, and ships a Gradio HF Spaces UI + ROUGE evaluator.
      </p>
      <p>
        <code>BART-large &amp; T5-small</code> · <code>Map-Reduce</code> · <code>16 CI Tests</code> ·
        <a href="https://quocanh-s.github.io/video-subtitle-summarizer/"><b>Live Browser Demo ↗</b></a>
      </p>
    </td>
    <td width="44%" align="center" valign="middle">
      <a href="https://github.com/QuocAnh-s/video-subtitle-summarizer">
        <img src="https://raw.githubusercontent.com/QuocAnh-s/video-subtitle-summarizer/main/docs/benchmark_comparison.png" alt="VT-SSum Video Summarization Benchmark" width="100%" />
      </a>
    </td>
  </tr>
  <tr>
    <td width="56%" valign="top">
      <h4 align="left">
        <a href="https://github.com/QuocAnh-s/vietnamese-toxic-comment-detector">vietnamese-toxic-comment-detector</a>
      </h4>
      <p>
        Data-centric upgrade of our 4-class Vietnamese comment moderation project
        (<b>42,689</b> Google Play &amp; YouTube comments). Audits &amp; fixes pre-split
        augmentation leakage, trains a <b>144 KB</b> pure-NumPy block-normalized
        <b>Word+Char TF-IDF + L2 LogReg</b> classifier (<b>59.18%</b> F1-macro — beating PhoBERT
        at <code>0.27 ms</code> CPU latency), adds <b>token-level attribution</b> &amp;
        Guideline v1.1 <code>ALLOW/REVIEW/BLOCK</code> guardrails, and runs 100% client-side.
      </p>
      <p>
        <code>144 KB Pure NumPy</code> · <code>0.27ms CPU</code> · <code>18 CI Tests</code> ·
        <a href="https://quocanh-s.github.io/vietnamese-toxic-comment-detector/"><b>Live Browser Demo ↗</b></a>
      </p>
    </td>
    <td width="44%" align="center" valign="middle">
      <a href="https://github.com/QuocAnh-s/vietnamese-toxic-comment-detector">
        <img src="https://raw.githubusercontent.com/QuocAnh-s/vietnamese-toxic-comment-detector/main/docs/benchmark_and_cm.png" alt="Vietnamese Toxic Comment Detector Benchmark & Confusion Matrix" width="100%" />
      </a>
    </td>
  </tr>
</table>

---

### How I Build

| Edge Computer Vision | Backend & Reliability | Engineering Hygiene |
| :--- | :--- | :--- |
| Export trained models to **ONNX**, rectify real-world distortion, and benchmark latency honestly on CPU. | Expose models via typed **FastAPI / HTTP APIs** supporting multipart uploads, strict input checks & plausibility rules. | Package with **Docker**, deterministic **unit/integration tests**, and automated **GitHub Actions CI**. |
