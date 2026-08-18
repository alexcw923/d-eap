# D-EAP: A Differentiable Energy-Aware Regularization Term
 
**[Read the paper (PDF)](./D-EAP.pdf)**
 
Submission to [ProjectX 2023](https://www.uoft.ai/projectx-2023), an undergraduate
ML research competition hosted by the University of Toronto on computational
efficiency in machine learning. Five-person team from UC Irvine.
 
We propose a differentiable approximation of the L0 norm that adapts its
regularization curve to the parameter distribution of each node, aiming to fuse
energy-aware and dynamic pruning into a single training phase with no separate
pruning step. Evaluated against L1, L2, and unregularized baselines on
ResNet/CIFAR-10 across sparsity, accuracy, and inference latency.
 
Source code: [ProjectX-UCI/D-EAP](https://github.com/ProjectX-UCI/D-EAP)
