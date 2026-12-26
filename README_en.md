# Intelligent CNC Plotter Machine

[繁體中文](README.md) · [Watch the plotter in action](https://youtube.com/playlist?list=PLaIR_ZBq24bLc04j9EN7dDOz_OjDmvVbR) · [Drawing gallery](Result_Images/) · [SolidWorks files](Solidworks/)

A two-axis pen plotter turns photographs and image files into physical drawings. A Python desktop app converts the image into pen strokes, previews the toolpath, and sends G-code to an Arduino Uno running GRBL.

| Outline drawing | Filled drawing |
| --- | --- |
| ![Contour plot](Result_Images/SelFile_ShapeDraw.jpg) | ![Filled plot](Result_Images/SelFile_Fill.jpg) |

## From pixels to pen strokes

1. **Prepare the image.** Capture a photo or open a file in the Tkinter interface. Optional preprocessing includes background removal with rembg and image stylization through the Gemini API.
2. **Choose a drawing method.** Contour tracing follows edges. Hatching fills regions with parallel lines. Layered shading varies line density to represent changes in tone. A Potrace option converts a thresholded image into vector paths.
3. **Plan the stroke order.** The pen must travel between disconnected strokes. A greedy path optimizer selects nearby paths to reduce pen-up travel. The preview lets the operator compare the original and reordered paths before plotting.
4. **Draw.** Save the G-code or send it over a serial connection. GRBL coordinates the X and Y axes, while an SG90 servo lifts the pen between strokes.

[Explore the Python application](CNC_Plotter_Machine_App.py) · [Demo 1](https://youtu.be/cs5pjETlvW4) · [Demo 2](https://youtu.be/Qn8gQQk7WbQ)

## Mechanical design and motion control

The gantry rides on V-slot rails. Two 1.7 A stepper motors turn lead screws to move the carriage along the X and Y axes. Each axis uses an A4988 driver. A 3D-printed holder accommodates different pens.

| X-axis support | X–Y assembly | Pen holder |
| --- | --- | --- |
| ![X-axis support](images/X_axis_holder.jpg) | ![XY support](images/XY_axes_holder.jpg) | ![Pen holder](images/Pen_Holder.jpg) |

### My contributions — Hsin-Wei Lin

- **Serviceable lead-screw support.** Mechanical adjustments required repeated disassembly. I redesigned the support in SolidWorks as two pieces joined by bolts so we could remove and refit it without damaging the part.
- **Motor integration.** I connected the stepper motors and A4988 driver circuits to the Arduino-based GRBL controller so the gantry could follow the generated toolpaths.
- **Image transformation.** My teammate and I compared open-source image-to-anime models on output quality and processing time. We selected the Gemini API for the optional stylization step.

## Trying the application

The [desktop build](https://drive.google.com/drive/folders/1rkEolvtHetP7o12V0WMiVoSxgUWzMbsR?usp=drive_link) and [Python source](CNC_Plotter_Machine_App.py) are available separately. For a first run, load an image, generate contours, and inspect the preview before connecting hardware.

The source reads `GEMINI_API_KEY` for stylization and looks for `potrace/potrace.exe` for Potrace tracing. Check the serial port and baud rate against your controller before sending G-code. The sender defaults to `COM5` at 115200 baud.

## Project background

**National Taiwan Ocean University** · Department of Electrical Engineering  
Summer Practical Learning Program · July–August 2025  
**Team** — Hsin-Wei Lin and Rou-Yin Chen · **Advisor** — Prof. Chih-Yung Cheng
