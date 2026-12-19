# Reconstructing partially obscured faces

**Python · NumPy · Team project**

How well can a low-dimensional representation recover a face when blocks of pixels are hidden?

With four blocks obscuring each face, robust non-negative matrix factorisation (NMF) reduced mean relative reconstruction error on both datasets.

| Dataset | Error reduction versus standard NMF |
| --- | ---: |
| Extended Yale B | **54.8%** |
| ORL | **36.8%** |

## Method

NMF represents each face as a weighted combination of learned image components. Both the components and their weights are non-negative. An obscured region can dominate the reconstruction error, which makes it a useful test of how the standard and robust methods differ.

## My contribution

I implemented standard and robust NMF in NumPy with two teammates. We compared **140 model fits across seven test conditions**.

## Interpreting the comparison

Each percentage measures the reduction relative to standard NMF on the same dataset under the four-block condition. The larger reduction on Extended Yale B does not establish which dataset had the lower absolute error. The evaluation concerns image reconstruction, not identity recognition.

---

[More projects by Vedang Goyal](https://github.com/weydoo)
