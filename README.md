# ⚡ GPU Image Edge Detection using CUDA

A GPU-accelerated image edge detection system developed using **CUDA**, **C++**, **OpenCV**, and **Google Colab**. This project compares the execution of the Sobel edge detection algorithm on both the CPU and GPU to demonstrate parallel image processing.

---

# 📌 Project Overview

This project implements the Sobel Edge Detection algorithm using NVIDIA CUDA to perform image processing on the GPU. The application loads a grayscale image, executes Sobel filtering on both CPU and GPU, compares execution times, and visualizes the detected edges.

The project was implemented and tested in **Google Colab** using a **Tesla T4 GPU**.

---

# ✨ Features

- GPU-based Sobel Edge Detection using CUDA
- CPU implementation for comparison
- Performance comparison between CPU and GPU
- OpenCV image processing
- CUDA kernel implementation
- Google Colab GPU execution
- Image visualization and result comparison

---

# 🛠 Technologies Used

- CUDA
- C++
- OpenCV
- Google Colab
- NVIDIA Tesla T4 GPU

---

# ⚙️ Workflow

1. Load grayscale image.
2. Transfer image to GPU memory.
3. Execute CUDA Sobel kernel.
4. Generate edge-detected image.
5. Execute CPU Sobel implementation.
6. Compare execution times.
7. Display CPU and GPU outputs.

---

# 📊 Results

The project successfully generated edge-detected images using both CPU and GPU implementations.

Execution time was measured for comparison, demonstrating GPU-based parallel image processing using CUDA.

<p align="center">
    <img src="images/edge-detection-comparison.png" width="95%">
</p>

---

# 📂 Project Structure

```text
GPU-Image-Edge-Detection/
│
├── GPU_Image_Edge_Detection.ipynb
├── README.md
└── images/
    └── edge-detection-comparison.png
```

---

# 🚀 Future Improvements

- Process high-resolution images
- Support real-time webcam edge detection
- Implement Canny Edge Detection on GPU
- Benchmark different CUDA block sizes
- Optimize shared memory usage

---

# 👩‍💻 Author

**Sushmitha N**

Computer Science Engineer

GitHub: https://github.com/sushmitha4863

---

⭐ If you found this project useful, consider giving it a star!