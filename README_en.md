# Intelligent CNC Plotter Machine

[繁體中文](README.md) · [English demo](https://youtu.be/cs5pjETlvW4) · [中文示範](https://youtu.be/Qn8gQQk7WbQ) · [Drawing gallery](Result_Images/) · [Project report](%28成果報告%29鄭智湧%2B智慧型二維線性運動平台設計、控制與應用.pdf) · [Poster](%28海報%29鄭智湧%2B智慧型二維線性運動平台設計、控制與應用.pdf)

**National Taiwan Ocean University · Department of Electrical Engineering**  
Summer Practical Learning Program · July–August 2025  
**Team** — Hsin-Wei Lin and Rou-Yin Chen · **Advisor** — Prof. Chih-Yung Cheng

## 1. Project overview

We built a two-axis CNC plotter that turns a photograph into a drawing on paper. The operator can capture a photo or load an image, choose how to represent it in ink, and preview the pen movements before starting the machine.

A pen can follow a line or leave the page, but it cannot directly reproduce a pixel’s brightness. We explored two ways to bridge that gap. Contour and vector tracing preserve outlines, while hatching and layered strokes use the spacing between lines to convey tone.

![Camera capture, optional stylization and contour drawing](Result_Images/PhotoCap_Ghibli_ShapeDraw.jpg)

*Figure 1. A camera image processed with the optional style transformation and plotted using the contour mode.*

## 2. System architecture

The computer plans the drawing. The Arduino executes the motion. G-code connects the two, so the operator can review or save a drawing before running it on the plotter.

```mermaid
flowchart TD
    A[Camera or image file] --> B[Python desktop application]
    B --> C[Image preparation]
    C --> D[Generate pen strokes]
    D --> E[Optimize and preview paths]
    E --> F[Export G-code]
    F -->|Serial connection| G[Arduino Uno running GRBL]
    G --> H[X-axis A4988 driver]
    G --> I[Y-axis A4988 driver]
    G --> J[SG90 pen lift]
    H --> K[X stepper and lead screw]
    I --> L[Y stepper and lead screw]
```

*Figure 2. The two stepper channels position the pen in the plane. The servo determines whether a move leaves a mark.*

## 3. Mechanical design

### A lead-screw support that can be taken apart

The gantry travels along V-slot rails on an aluminum frame. Each stepper motor turns a metal lead screw to translate rotation into linear motion. The screw supports hold the screws in position as the axes move.

During assembly, we needed to adjust the mechanism repeatedly. Hsin-Wei Lin redesigned the lead-screw support in SolidWorks as **two pieces joined by bolts**. Removing the bolts lets us separate the support, adjust the assembly, and reuse the printed parts without damaging them.

| X-axis support | X–Y support assembly |
| :---: | :---: |
| ![Custom X-axis screw support](images/X_axis_holder.jpg) | ![Support arrangement for the two axes](images/XY_axes_holder.jpg) |

*Figure 3. Custom screw supports. The [SolidWorks folder](Solidworks/) contains the design files.*

### Interchangeable pens and pen lift

The 3D-printed holder accepts different drawing pens. An SG90 servo raises the pen for travel between disconnected strokes and lowers it to draw. We adapted the holder and lift mechanism from the [Drawing Robot design on Thingiverse](https://www.thingiverse.com/thing:2349232).

| Pen holder | Pen-up and pen-down mechanism |
| :---: | :---: |
| ![Printed pen holder](images/Pen_Holder.jpg) | ![How the servo changes pen height](images/Pen_up%26down.jpg) |

*Figure 4. The lift mechanism separates drawing moves from travel moves without requiring a third lead-screw axis.*

## 4. Electronics and motion control

Hsin-Wei Lin integrated the two stepper motors and their A4988 driver circuits with the Arduino-based GRBL controller. For each axis, GRBL generates step and direction signals. The corresponding A4988 drives the motor windings, and the lead screw moves the carriage. Coordinating both axes lets the machine draw diagonal lines and follow curves.

| Component | Specification | Function |
| --- | --- | --- |
| Controller | Arduino Uno with GRBL | Interprets G-code and coordinates axis motion |
| Motor drivers | 2 × A4988 | Drive one stepper per axis |
| Stepper motors | 2 × NEMA 17, 1.7 A each | Turn the X and Y lead screws |
| Pen actuator | SG90 servo | Raises and lowers the pen |
| Frame and transmission | Aluminum profiles, V-slot rails, metal lead screws | Guide the carriage and transmit motion |
| Custom parts | 3D-printed supports and holder | Locate the screws and secure the pen |
| Machine power supply | 17 V DC | Supplies the machine’s power system |

The 17 V rating describes the machine supply. Individual components require their own appropriate supply voltages. Reproducing the pen lift also requires firmware that supports the servo commands used by the plotter. See the [GRBL servo reference](https://github.com/robottini/grbl-servo).

## 5. Image processing and toolpath planning

### Preparing a photograph

Our [Python application](CNC_Plotter_Machine_App.py) combines a Tkinter interface with OpenCV image processing. The operator can remove the background with rembg to keep scenery out of the drawing or apply an optional style transformation before tracing.

For the style transformation, Hsin-Wei Lin and Rou-Yin Chen compared several open-source image-to-anime models. We considered both the appearance of the output and the time needed to process each photo. We selected the Gemini API for this step. Users can also send the original image directly to a drawing mode.

![Stylized contour drawing from an existing image file](Result_Images/SelFile_Ghibli_ShapeDraw.jpg)

*Figure 5. The file-input workflow with stylization enabled. Figure 1 shows the camera-input workflow.*

### Choosing a drawing mode

| Mode | How the software builds strokes | Useful for |
| --- | --- | --- |
| Contour | Detects edges and follows their outlines | Line drawings with distinct boundaries |
| Hatch fill | Draws parallel strokes through selected regions | Filling silhouettes and dark areas |
| Layered shading | Applies multiple brightness thresholds and line spacings | Separating light, midtone, and shadow regions |
| Potrace | Traces a thresholded bitmap into vector paths | Clean, continuous outlines |
| Sketch shading | Uses local image blocks to generate shading strokes | Textured pencil-like effects |

### Reducing travel between strokes

After tracing, the application has a collection of disconnected paths. Drawing them in the order they were found can send the carriage back and forth across the page. The greedy optimizer chooses a nearby path from the current pen position, then repeats the choice until all paths have been ordered.

```mermaid
flowchart LR
    A[Finish a stroke] --> B[Lift pen]
    B --> C[Travel to the next path]
    C --> D[Lower pen]
    D --> E[Draw the path]
    E --> F{Paths left?}
    F -->|Yes| B
    F -->|No| G[Lift pen and finish]
```

*Figure 6. The optimizer targets the travel step. It changes the order of strokes to reduce movement while the pen is up.*

The GUI lets the operator compare the original and optimized paths, restore the original order, export G-code, and send the job over a serial connection. The greedy method makes a local choice at each step, so it does not guarantee the shortest possible route.

## 6. Drawing results

The examples below show how stroke generation affects the appearance of a plot. Compare the boundaries in the first pair with the distribution of ink in the shading examples.

| Contour tracing | Potrace vectorization |
| :---: | :---: |
| ![Contour drawing from an image file](Result_Images/SelFile_ShapeDraw.jpg) | ![Potrace vector drawing](Result_Images/SelFile_Potrace.jpg) |

*Figure 7. Two approaches to outlines. Contour mode follows detected edges, while Potrace traces the boundaries of a binary image.*

| Hatch fill | Layered shading |
| :---: | :---: |
| ![Parallel fill strokes](Result_Images/SelFile_Fill.jpg) | ![Multiple layers of shading](Result_Images/SelFile_Layer.jpg) |

*Figure 8. Fill mode covers selected areas with repeated strokes. Layered shading varies the stroke density across tonal regions.*

![Sketch shading result](Result_Images/SelFile_Sketch.jpg)

*Figure 9. Sketch mode constructs the drawing from local shading strokes.*

The prototype demonstrated the complete sequence from image input to a physical plot. The examples document drawing quality visually. They do not establish positioning accuracy, repeatability, or a measured reduction in plotting time.

## 7. Demonstrations and project files

| English demonstration | 中文示範 |
| :---: | :---: |
| [![Watch the English demonstration](https://img.youtube.com/vi/cs5pjETlvW4/hqdefault.jpg)](https://youtu.be/cs5pjETlvW4) | [![Watch the Chinese demonstration](https://img.youtube.com/vi/Qn8gQQk7WbQ/hqdefault.jpg)](https://youtu.be/Qn8gQQk7WbQ) |

[Full video playlist](https://youtube.com/playlist?list=PLaIR_ZBq24bLc04j9EN7dDOz_OjDmvVbR) · [Windows application](https://drive.google.com/drive/folders/1rkEolvtHetP7o12V0WMiVoSxgUWzMbsR?usp=drive_link) · [Python source](CNC_Plotter_Machine_App.py) · [CAD files](Solidworks/) · [All results](Result_Images/)

To explore the software, start with a saved image and preview the contours. Compare the path order before and after optimization, then export the G-code. Before sending a job to hardware, verify the drawing bounds, pen clearance, serial port, and baud rate. The sender defaults to `COM5` at 115200 baud.

## 8. References

<details>
<summary>View the 25 references from the original README</summary>

1. Arduino. 2025. Download and install Arduino IDE [Internet]. [cited 2025 Sep 2]. Available from: https://support.arduino.cc/hc/en-us/articles/360019833020-Download-and-install-Arduino-IDE

2. Bolt Taiwan. 2023. 機械螺桿規格表 (Thread data chart) [Internet]. [cited 2025 Sep 2]. Available from: https://bolt-tw.com/technical-information/thread-data-chart/machine-screw/

3. Chen Fuguo. 2017. A4988步進電機驅動模組使用教學 [Internet]. [cited 2025 Sep 2]. Available from: https://chenfuguo.gitbooks.io/arduino/content/Shields/a4988Controller.html

4. Cheung Xiongwei. 2024. GRBL的源碼解析 [Internet]. CSDN. [cited 2025 Sep 2]. Available from: https://blog.csdn.net/cheungxiongwei/article/details/135983786

5. Chris Lee. 2024. 如何使用 Gemini API [Internet]. Medium. [cited 2025 Sep 2]. Available from: https://chrislee0728.medium.com/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8-gemini-api-4458fecbd50f

6. Data Science Collective. 2025. Turning real photos into Ghibli-style art with Google’s Gemini API for free [Internet]. Medium. [cited 2025 Sep 2]. Available from: https://medium.com/data-science-collective/turning-real-photos-into-ghibli-style-art-with-googles-gemini-api-for-free-e5ddf5949d0e

7. Digi-Key Forum. 2022. Stepper motor and lead screw discussion [Internet]. [cited 2025 Sep 2]. Available from: https://forum.digikey.com/t/topic/22819

8. DIY 3D Print. 2013. Adjusting current limit on A4988 stepper driver [Internet]. [cited 2025 Sep 2]. Available from: https://diy3dprint.blogspot.com/2013/11/4988.html

9. Gnea. 2024. Grbl v1.1 commands [Internet]. GitHub. [cited 2025 Sep 2]. Available from: https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands

10. Gnea. 2018. Compiling Grbl via the Arduino IDE [Internet]. GitHub. [cited 2025 Sep 2]. Available from: https://github.com/gnea/grbl/wiki/Compiling-Grbl#via-the-arduino-ide-all-platforms-recommended-for-all-users

11. Google AI. 2025. Gemini API Quickstart (Python) [Internet]. [cited 2025 Sep 2]. Available from: https://ai.google.dev/gemini-api/docs/quickstart?lang=python&hl=zh-tw

12. Google AI Studio. 2025. Gemini API Key 管理 [Internet]. [cited 2025 Sep 2]. Available from: https://aistudio.google.com/apikey

13. Instructables. 2020. GRBL losing steps: 5 simple tips to fix it fast [Internet]. [cited 2025 Sep 2]. Available from: https://www.instructables.com/GRBL-Losing-Steps-5-Simple-Tips-to-Fix-It-Fast--1/

14. Manuals+. 2021. GRBL CNC Arduino Uno manual (wiring guide) [Internet]. [cited 2025 Sep 2]. Available from: https://manuals.plus/cndy-shield/grbl-cnc-arduino-uno-manual

15. OctoPrint. 2025. OctoPrint: Open source 3D printer controller [Internet]. GitHub. [cited 2025 Sep 2]. Available from: https://github.com/OctoPrint/OctoPrint

16. Pololu Forum. 2017. CNC shield and A4988 stepper driver discussion [Internet]. [cited 2025 Sep 2]. Available from: https://forum.pololu.com/t/cnc-shield-and-a-4988-stepper-driver/12686

17. Pololu Forum. 2011. A4988 heating problem discussion [Internet]. [cited 2025 Sep 2]. Available from: https://forum.pololu.com/t/a4988-stepper-motor-driver-carrier-heating-problem/3474

18. Potrace. 2019. Potrace: Transforming bitmaps into vector graphics [Internet]. [cited 2025 Sep 2]. Available from: https://potrace.sourceforge.net/

19. Robottini. 2015. GRBL-servo [Internet]. GitHub. [cited 2025 Sep 2]. Available from: https://github.com/robottini/grbl-servo

20. Taichi Maker. 2017. Arduino驅動A4988步進電機教學 [Internet]. [cited 2025 Sep 2]. Available from: http://www.taichi-maker.com/homepage/reference-index/motor-reference-index/arduino-a4988-nema-stepper-motor/

21. Thingiverse. 2017. Drawing Robot project [Internet]. [cited 2025 Sep 2]. Available from: https://www.thingiverse.com/thing:2349232

22. 維度科技. 2025. Klipper 與 Marlin 差異比較 [Internet]. [cited 2025 Sep 2]. Available from: https://diman.tw/news-Detail/klipper-vs-marlin-difference

23. Arduino Forum. 2023. Drivers on CNC shield heating up fast [Internet]. [cited 2025 Sep 2]. Available from: https://forum.arduino.cc/t/drivers-on-cnc-shield-heating-up-fast/1182255/4

24. Arduino Forum. 2022. Overheating stepper motor controllers [Internet]. [cited 2025 Sep 2]. Available from: https://forum.arduino.cc/t/overheating-stepper-motor-controllers/963394

25. A4988的工作原理，引腳和功能 [Internet]. [Cited 2025 Sep 8]. Available from: https://www.ariat-tech.tw/blog/a4988-working-principle,pinout-and-features.html

</details>
