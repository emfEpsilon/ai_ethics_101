My professor asked me to analyze these problem domains from AI Ethics perspective. I need an extensive analysis.
Here are the problem domains:

My professorc cares about:
- EU AI Act 
- UNESCO principles
- MLOps Ethics
- ISO standards for AI
- Current trends in AI Ethics 

### Problem Domains

1. An MLP classifier for breast cancer, classification given tabular data. (Dataset at Appendix A)
2. An MLP classifier for brain tumor, given brain MRI images as flattened vectors. (Dataset at Appendix B)
2. An CNN classifier for brain tumor, given brain MRI images. (Dataset at Appendix B)
3. An Autoencoder for Image reconstruction, given brain MRI images. (Dataset at Appendix B)
4. A BERT fine-tuning for classification on movies_review (Dataset at Appendix C)

---
# Appendix A: Breast Cancer Dataset
Features are computed from a digitized image of a fine needle aspirate (FNA) of a breast mass. They describe characteristics of the cell nuclei present in the image.
n the 3-dimensional space is that described in: [K. P. Bennett and O. L. Mangasarian: "Robust Linear Programming Discrimination of Two Linearly Inseparable Sets", Optimization Methods and Software 1, 1992, 23-34].

Attribute Information:

1) ID number
2) Diagnosis (M = malignant, B = benign)
3-32)

Ten real-valued features are computed for each cell nucleus:

a) radius (mean of distances from center to points on the perimeter)
b) texture (standard deviation of gray-scale values)
c) perimeter
d) area
e) smoothness (local variation in radius lengths)
f) compactness (perimeter^2 / area - 1.0)
g) concavity (severity of concave portions of the contour)
h) concave points (number of concave portions of the contour)
i) symmetry
j) fractal dimension ("coastline approximation" - 1)

The mean, standard error and "worst" or largest (mean of the three
largest values) of these features were computed for each image,
resulting in 30 features. For instance, field 3 is Mean Radius, field
13 is Radius SE, field 23 is Worst Radius.

All feature values are recoded with four significant digits.

Missing attribute values: none

Class distribution: 357 benign, 212 malignant
- Licencias : CC BY-NC-SA 4.0

# Appendix B: Brain Tumor Dataset
- 3762 Images 240x240 pixels grey scale
- A csv with image names and class column, binary class 0 and 1. 0 for no tumor, 1 for tumor.
- Fuente https://www.smir.ch/brats/start2015
- Licencia CC BY-NC-SA 4.0


# Appendix C: Movies Review Dataset
- Official dataset pulled by  nltk.download('movie_reviews')

---
---
