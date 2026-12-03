# Face-Controlled Mouse Cursor

[English](#english) | [فارسی](#فارسی)

## English
A Python computer vision prototype that uses a webcam and pretrained Haar cascades to detect a face and control the mouse through relative head movement. Eye detection is used only for visual feedback, not gaze estimation.

### Features and design
- OpenCV captures, mirrors and converts frames to grayscale.
- Haar cascades provide lightweight CPU-based detection without custom training.
- Eye detection is restricted to the face ROI to reduce the search area.
- A dead zone prevents cursor movement when the face is fully inside the reference rectangle. Outside it, displacement depends on boundary overflow.
- PyAutoGUI translates displacement into OS cursor movement.
- The revised notebook includes camera checks, no-face handling, bounded movement, preview mode and resource cleanup.

### Pipeline
```mermaid
flowchart TD
 A[Webcam] --> B[Mirror and grayscale]
 B --> C[Face detection]
 C --> D[Eye detection in ROI]
 C --> E[Dead zone and displacement]
 E --> F[PyAutoGUI cursor control]
 D --> G[Visual feedback]
 E --> G
```

### Run locally
Use a desktop Python environment with webcam and GUI permissions (Python 3.10 or 3.11 suggested).
```bash
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
python -m notebook
```
Open `face_tracking_mouse.ipynb` from the repository root. Run the setup cell and then the loop cell. Change `CAMERA_INDEX` if necessary. Preview with `ENABLE_MOUSE = False`; enable it only after confirming detection. Press `q` in the OpenCV window to stop. Keep PyAutoGUI fail-safe enabled. Desktop permissions and platform support may vary; Colab is not the intended environment.

### Demo
![Real-time mouse control](assets/demo.gif)

## Detection Results

### Face and Eye Detection

![Detection](assets/detection.png)

### Cursor Movement

![Movement](assets/cursor_movement.png)

### No Face Handling

![No Face](assets/no_face_detected.png)

### Limitations
Frontal Haar detection is sensitive to lighting and head pose. The largest detected face is selected independently per frame; there is no identity tracking, gaze estimation, click gesture or temporal smoothing. Cursor speed depends on loop rate. Accuracy and FPS have not been benchmarked. Revised notebook has been syntax-checked, not webcam-tested.

### Third-party models
The XML files retain their original embedded copyright and license notices. No license for the author's own code has been selected yet.

---

## فارسی
<div dir="rtl">

این پروژه نمونه اولیه کنترل نشانگر ماوس با حرکت چهره و استفاده از وب‌کم است. مدل‌های آماده Haar Cascade برای تشخیص چهره و چشم استفاده شده‌اند. تشخیص چشم فقط برای بازخورد تصویری است و جهت نگاه را تخمین نمی‌زند.

### تکنولوژی و منطق اجرا
OpenCV تصویر را دریافت، آینه‌ای و خاکستری می‌کند. تشخیص چشم در ناحیه چهره (ROI) انجام می‌شود تا فضای جست‌وجو محدود شود. تا وقتی چهره داخل محدوده خنثی باشد ماوس ثابت می‌ماند؛ میزان خروج از مرز، جابه‌جایی نسبی نشانگر را تعیین می‌کند. PyAutoGUI حرکت را به سیستم‌عامل منتقل می‌کند. نسخه بازبینی‌شده کنترل خطای دوربین، توقف حرکت در نبود چهره، محدودیت جابه‌جایی و آزادسازی منابع را اضافه می‌کند.

### اجرا
در محیط محلی دسکتاپ، دستورات بخش انگلیسی را اجرا کنید. فایل Notebook را از پوشه اصلی باز کنید. ابتدا با ENABLE_MOUSE=False پیش‌نمایش را بررسی کنید؛ سپس در صورت نیاز آن را True کنید. برای خروج کلید q را در پنجره OpenCV فشار دهید. در صورت نیاز CAMERA_INDEX را تغییر دهید. قابلیت توقف اضطراری PyAutoGUI فعال بماند.

### محدودیت‌ها و نتیجه
تشخیص به نور و زاویه چهره حساس است. ردیابی هویت، تخمین نگاه، کلیک با پلک و هموارسازی زمانی پیاده‌سازی نشده‌اند. سرعت حرکت به نرخ حلقه وابسته است. دقت و FPS اندازه‌گیری نشده‌اند و نسخه بازبینی‌شده فقط از نظر نحو بررسی شده است. تصویر و ویدیوی واقعی پس از آزمایش محلی اضافه می‌شوند. مجوزهای اصلی مدل‌های XML حفظ شده‌اند.

</div>
