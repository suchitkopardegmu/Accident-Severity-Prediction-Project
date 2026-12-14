# Accident-Severity-Prediction-Project
Predictive project comparing SVM and NN MLP on learning how factors contribute to accident severity.

Project Abstract


Suchit Koparde, CDS 303 Project

Road safety is one of the major concerns as more people around the world gain access to
cars and automobiles. Traffic accidents can cause not only injuries and financial losses,
but also, fatalities. Identifying factors related to how accidents happen, when they happen,
and their severity is therefore important for professionals in many industries, including
urban planning, law enforcement, and transportation construction. Accident outcomes
can vary based on factors such as road conditions, weather, and time of occurrence,
meaning there are many variables to consider when trying to predict accidents and their
severity. This project will explore how data mining techniques and principles can be used in
road traffic analysis by specifically examining these underlying characteristics.

The primary objective of this research is to investigate how effectively machine learning
models can classify and predict traffic accident severity based on recorded accident
characteristics. Specifically, it aims to identify which factors are most strongly associated
with different accident severity levels and determine whether relationships exist between
variables that could help explain differences in accident outcomes. In essence, this
research will answer the question: How effectively can machine learning models predict
traffic accident severity, and what patterns can be identified among the characteristics
associated with more severe incidents?

The dataset used for this study is titled Accident Analysis Dataset, published by
DeepLumiere and obtained from Kaggle. It contains approximately 670,000 instances of
traffic accidents, primarily sampled from England, alongside other associated
characteristics. The dataset is structured, with individual accident records organized into
rows and columns. Besides accident severity, examples of associated characteristics
include accident dates, lighting conditions, districts, number of vehicles, road conditions,
road types, and whether incidents occurred in rural or urban areas. This data was selected
because of its extensive size and variety of features, providing an opportunity to investigate
multiple factors associated with accident severity.
For methodology, the dataset will first need to be cleaned by handling missing values,
encoding categorical variables and scaling numerical variables where necessary. To
answer the two-part research question mentioned earlier, implementations of an SVM and
an MLP neural network will be used. The SVM will use classification boundaries to
distinguish between accident severity levels based on differences in relevant features,
while the MLP will attempt to identify complex, nonlinear relationships between accident
characteristics and severity. These methods were selected to compare two distinct
classification approaches and evaluate their effectiveness on the accident data. Both
models will be evaluated against a meaningful baseline using accuracy, precision, recall,
F1-score, and confusion matrices.

The findings may provide insight into which accident characteristics are associated with
more severe outcomes and whether machine learning can effectively identify these
patterns. From this, a better understanding of the circumstances surrounding the most
serious accidents may be developed. The SVM and MLP models may also demonstrate
how different modeling approaches can produce similar or different predictive results.
Despite being unable to establish causation rather than correlation, these findings could
be useful to professionals in their respective fields, particularly in accident risk
assessment, transportation planning, and preventative safety measures.

A notable conference coming up is the NSC (National Safety Council) Labor Division Spring Meeting in February in San Francisco. There, they will discuss advancements in public safety technologies and studies, so this project could apply there.
