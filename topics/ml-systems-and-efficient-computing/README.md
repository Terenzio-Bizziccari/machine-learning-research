# ML Systems and Efficient Computing

Training and inference efficiency, distributed execution, compilers, hardware acceleration, and performance engineering.

[All topics](../../README.md)

## Subtopics

- [Performance Analysis and Numerical Kernels](performance-analysis-and-numerical-kernels/README.md)

## Resources

### [High-Performance Computing for Artificial Intelligence (HPC4AI)](https://virgilio.mib.infn.it/~marcoce/teaching/hpc4ai/content/preface/intro.html)

Marco Cè · 2026 · University of Milano-Bicocca

- **Type:** Course notes
- **Tags:** `high-performance-computing`, `parallel-programming`, `ai-infrastructure`

Course notes that connect computer architecture, parallel and distributed computing, and performance measurement to the computational demands of model training and inference.

### [Introduction to Machine Learning Systems](https://mitpress.mit.edu/9780262058889/introduction-to-machine-learning-systems/)

Vijay Janapa Reddi · 2026 · The MIT Press

- **Type:** Book
- **Access:** [Open copy](https://mlsysbook.ai/vol1/)
- **Tags:** `ml-systems`, `deployment`, `resource-efficiency`

Presents foundations for building and evaluating ML systems, including the interplay of model design, hardware, software, and deployment constraints.

### [BranchyNet: Fast Inference via Early Exiting from Deep Neural Networks](https://doi.org/10.1109/ICPR.2016.7900006)

Surat Teerapittayanon, Bradley McDanel, H. T. Kung · 2016 · 23rd International Conference on Pattern Recognition (ICPR)

- **Type:** Conference paper
- **Access:** [PDF](https://www.eecs.harvard.edu/~htk/publication/2016-icpr-teerapittayanon-mcdanel-kung.pdf)
- **Versions:** [arXiv:1709.01686](https://arxiv.org/abs/1709.01686)
- **Code:** [Repository](https://github.com/kunglab/branchynet)
- **Tags:** `early-exit`, `inference-efficiency`, `conditional-computation`

Adds intermediate classifiers to deep networks so that confident predictions can exit before the final layer. Experiments explore the trade-off between inference time and accuracy.

### [Classifier Cascades and Trees for Minimizing Feature Evaluation Cost](https://www.jmlr.org/papers/v15/xu14a.html)

Zhixiang (Eddie) Xu, Matt J. Kusner, Kilian Q. Weinberger, Minmin Chen, Olivier Chapelle · 2014 · Journal of Machine Learning Research

- **Type:** Journal article
- **Access:** [PDF · version of record](https://jmlr.org/papers/volume15/xu14a/xu14a.pdf)
- **Tags:** `classifier-cascades`, `feature-evaluation`, `conditional-computation`

Trains trees and cascades that compute expensive features selectively at test time. The models balance prediction quality against feature extraction and classifier evaluation costs.
