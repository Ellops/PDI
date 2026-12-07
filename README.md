# Digital Image Processing (PDI) — C++ & OpenCV Implementations

Practical computer vision and digital image processing implementations developed in **C++** with **OpenCV** for the *Processamento Digital de Imagens* (DCA0445 — UFRN) course.

---

## Topics & Examples

- **Tilt-Shift & Depth-of-Field Simulation (`exemplos/tiltshift.cpp`):** Interactive OpenCV GUI using hyperbolic tangent (`tanh`) spatial blending masks, affine offset translation (`cv::warpAffine`), and Gaussian blur (`cv::GaussianBlur`).
- **Additional Course Outputs (`images/`, `videos/`, `index.asc`):** Spatial/frequency filtering (`laplace`, `laplacegauss`, Fourier magnitude spectrum `magsen`), histogram equalization, connected-component labeling, steganography, and homomorphic filtering demos.

---

## Compile & Run Example (`tiltshift.cpp`)

Requires **OpenCV** (`pkg-config --cflags --libs opencv4`):

```bash
g++ -std=c++17 exemplos/tiltshift.cpp -o tiltshift $(pkg-config --cflags --libs opencv4)
./tiltshift
```

---

**Author:** Ewerton Vasconcelos Lopes
