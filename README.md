# Ali,David,Taha,Usama-physics-informed-3d-unet-micromixing
Physics-informed 3D U-Net surrogate for turbulent micromixing. Trained on OpenFOAM DNS data to predict Schmidt-number-dependent scalar transport with orders-of-magnitude speedup over CFD.

This repository contains a physics-informed deep learning surrogate for turbulent micromixing. The model is a 3D U-Net CNN trained on high-fidelity OpenFOAM DNS scalar fields to predict Schmidt-number-dependent scalar transport in homogeneous isotropic turbulence. By embedding physical priors—non-negativity, smoothness penalties, and Schmidt-number conditioning—the network reproduces fine-scale Batchelor-regime mixing at a fraction of the computational cost of CFD, offering a fast surrogate for digital twins, process design, and sustainable pharmaceutical manufacturing.

Developed by Ali Nasir, Usama Khalid, Taha Javed and David Thompson-Ajayi.
