<img src="assets/hero.svg" width="100%" alt="Yacine Boudjabout, AI engineering student at UMMTO, Tizi Ouzou, Algeria" />

I'm a fourth-year engineering student in computer science, specialising in artificial intelligence, at [UMMTO](https://www.ummto.dz/). I like building AI systems all the way down, from a matrix multiply in C to the dashboard on top, and then measuring how well they really work.

## Selected work

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/yacineboudjabout-ummto/pitwall-sim"><img src="assets/pitwall.jpg" width="100%" alt="3D replay of the 2025 Spanish Grand Prix, with every car on the circuit" /></a>
<h3><a href="https://github.com/yacineboudjabout-ummto/pitwall-sim">Pit-Wall</a></h3>
<p>An F1 strategy simulator that learns from earlier races, runs the next one thousands of times and shows when each car should have stopped.</p>
<p><b>Backtested on 60 real races</b>: about as good as the teams, not better.</p>
<p><code>Python</code> <code>TypeScript</code> <code>Docker</code></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/yacineboudjabout-ummto/visionflow-analytics"><img src="assets/visionflow.gif" width="100%" alt="People and cars being detected, tracked and counted on a synthetic street" /></a>
<h3><a href="https://github.com/yacineboudjabout-ummto/visionflow-analytics">VisionFlow Analytics</a></h3>
<p>Real-time video analytics: YOLO detection, ByteTrack tracking, line counting, zones, heatmaps and a live dashboard.</p>
<p><b>30 FPS on a laptop CPU</b>, with no GPU.</p>
<p><code>PyTorch</code> <code>ONNX Runtime</code> <code>FastAPI</code></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/yacineboudjabout-ummto/c-neural-engine"><img src="assets/c-engine.png" width="100%" alt="Matrix multiply throughput: the C engine stays close to NumPy with OpenBLAS" /></a>
<h3><a href="https://github.com/yacineboudjabout-ummto/c-neural-engine">C Neural Engine</a></h3>
<p>A neural network engine written from scratch in C11, from tensors to backpropagation, with zero-copy Python bindings.</p>
<p><b>97.52% on MNIST</b>, and matrix kernels at 88% to 95% of OpenBLAS speed for sizes 256 to 2048.</p>
<p><code>C11</code> <code>AVX2</code> <code>OpenMP</code></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/yacineboudjabout-ummto/local-rag-engine"><img src="assets/rag.jpg" width="100%" alt="Retrieval playground showing how each passage moves through fusion and reranking" /></a>
<h3><a href="https://github.com/yacineboudjabout-ummto/local-rag-engine">Local RAG Engine</a></h3>
<p>Question answering over your own documents, entirely on your machine, with every citation checked in code.</p>
<p><b>MRR@10 of 0.848</b> with hybrid search and reranking, against 0.802 for vector search alone.</p>
<p><code>Python</code> <code>FAISS</code> <code>BM25</code></p>
</td>
</tr>
</table>

## 3D for the web

<a href="https://times-square-winter.vercel.app"><img src="assets/times-square.jpg" width="100%" alt="Times Square on a snowy Christmas Eve, rendered in the browser" /></a>

**[Times Square, Winter](https://github.com/yacineboudjabout-ummto/times-square-winter)** is Christmas Eve in New York, with every texture, model, billboard and sound generated in code. **[Walk around it in your browser](https://times-square-winter.vercel.app)**.

- **[Winter Snow Globe](https://github.com/yacineboudjabout-ummto/winter-snow-globe)**: a cabin under the northern lights, in a globe you can shake
- **[Field Sanctuary](https://github.com/yacineboudjabout-ummto/field-sanctuary)**: a 3D farmstead that doubles as a field vet's journal

## Data and BI

**[Urban transport performance](https://github.com/yacineboudjabout-ummto/bi04-transport-urbain)** is a university project by a team of four: a SQL Server data warehouse, an SSAS cube and a web dashboard that ask whether crowding explains late buses. We found almost no correlation (r = 0.02 over 92 trips, with simulated ridership). [See the slides, in French](https://presentation-bi.vercel.app/).

## Tools I work with

![Python](https://img.shields.io/badge/Python-0b1118?style=for-the-badge&logo=python&logoColor=4cc9e0)
![C](https://img.shields.io/badge/C-0b1118?style=for-the-badge&logo=c&logoColor=4cc9e0)
![TypeScript](https://img.shields.io/badge/TypeScript-0b1118?style=for-the-badge&logo=typescript&logoColor=4cc9e0)
![T-SQL](https://img.shields.io/badge/T--SQL-0b1118?style=for-the-badge)
![PyTorch](https://img.shields.io/badge/PyTorch-0b1118?style=for-the-badge&logo=pytorch&logoColor=f5a83b)
![ONNX](https://img.shields.io/badge/ONNX-0b1118?style=for-the-badge&logo=onnx&logoColor=f5a83b)
![NumPy](https://img.shields.io/badge/NumPy-0b1118?style=for-the-badge&logo=numpy&logoColor=f5a83b)
![FastAPI](https://img.shields.io/badge/FastAPI-0b1118?style=for-the-badge&logo=fastapi&logoColor=3ddc97)
![SQLite](https://img.shields.io/badge/SQLite-0b1118?style=for-the-badge&logo=sqlite&logoColor=3ddc97)
![Docker](https://img.shields.io/badge/Docker-0b1118?style=for-the-badge&logo=docker&logoColor=3ddc97)
![Linux](https://img.shields.io/badge/Linux-0b1118?style=for-the-badge&logo=linux&logoColor=3ddc97)
![React](https://img.shields.io/badge/React-0b1118?style=for-the-badge&logo=react&logoColor=b9a2ff)
![Three.js](https://img.shields.io/badge/Three.js-0b1118?style=for-the-badge&logo=threedotjs&logoColor=b9a2ff)
![Vite](https://img.shields.io/badge/Vite-0b1118?style=for-the-badge&logo=vite&logoColor=b9a2ff)

## Let's collaborate

I'm open to contributions and collaborations, especially in computer vision, retrieval and simulation. The easiest way to start is an issue on any of these repositories.
