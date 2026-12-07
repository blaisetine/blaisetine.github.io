---
title: "CS 259: Architecture and Systems for Neural Rendering"
permalink: /teaching/cs259/
---

<img class="course-banner" src="{{ '/images/teaching/cs259/neural-rendering.jpg' | relative_url }}" alt="A 3D scene is encoded as a neural representation (an MLP neural field or 3D Gaussians), rendered on the GPU by ray marching or splatting on streaming multiprocessors, tensor cores, and HBM, and produces the final image.">
<p class="course-caption">Labs and projects use <a href="https://github.com/vortexgpgpu/vortex">Vortex</a>, a full-stack open-source GPU you can read, modify, and measure end to end.</p>

How does a GPU turn a scene into pixels, and what changes when part of the renderer is a neural network? This graduate course studies how GPUs are specialized and extended for rendering, along three pillars. **Rasterization:** geometry processing, texture sampling, fragment shading, and graphics memory systems. **Ray tracing:** acceleration structures and the traversal and intersection hardware that runs them. **Neural rendering:** neural image reconstruction and scene representations such as NeRF and Gaussian splatting, and the tensor units, sparsity, and compression that make them fast. The course ends with hybrid architectures that run graphics and neural workloads together.

CS 254A teaches how to architect GPUs; this course teaches how to architect rendering systems on GPUs.

You will build these ideas hands-on with Vortex, which includes synthesizable RTL, a cycle-level simulator, a kernel compiler, and a runtime.

## Logistics

<dl class="course-facts">
  <dt>Instructor</dt>
  <dd><a href="{{ '/' | relative_url }}">Blaise-Pascal Tine</a> · blaisetine [at] cs.ucla.edu</dd>
  <dt>Current offering</dt>
  <dd>Lecture times, office hours, exam dates, and the discussion forum are posted in BruinLearn each term.</dd>
  <dt>Syllabus</dt>
  <dd><a href="{{ '/teaching/cs259/syllabus/' | relative_url }}">On this site</a> and in BruinLearn</dd>
</dl>

## What you will learn

- **Programming models and software stack:** Vulkan and OpenGL for graphics, compute shaders, CUDA, and OpenCL, and how shaders are compiled to hardware.
- **Rasterization architectures:** geometry processing, rasterization, texture sampling, fragment shading, and graphics memory systems.
- **Ray-tracing architectures:** acceleration structures, traversal and intersection hardware, and ray scheduling.
- **Neural rendering:** neural image reconstruction and super sampling, neural radiance fields, and Gaussian splatting.
- **Neural rendering acceleration:** tensor units, mixed precision, sparsity, and compression.
- **Hybrid graphics–AI architectures:** sharing one GPU between graphics and neural workloads.

## Prerequisites

CS 254A (GPU Microarchitecture) is recommended but not required; the first week reviews the GPU microarchitecture this course builds on. Background in computer architecture and hardware design is strongly recommended. If you need a PTE number to enroll, email the instructor; priority goes to students with hardware design and computer architecture background.

## Textbooks

- Tor M. Aamodt, Wilson Wai Lun Fung, and Timothy G. Rogers, *General-Purpose Graphics Processor Architecture*, Morgan & Claypool.
- David B. Kirk and Wen-mei W. Hwu, *Programming Massively Parallel Processors: A Hands-on Approach*, Morgan Kaufmann.
- Tomas Akenine-Möller, Eric Haines, Naty Hoffman, et al., *Real-Time Rendering*, CRC Press.
- Eric Haines and Tomas Akenine-Möller (editors), *Ray Tracing Gems*, Apress.

Readings also include conference papers and patents. Class notes are provided.
