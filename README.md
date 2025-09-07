Course Recommendation System
This project implements a machine learning-based course recommendation system that suggests educational courses based on a student's age, academic stream, and interest level.

Features:-
Data Generation: Creates a synthetic dataset of 1000 students with attributes including age, academic stream, and interest level

Data Preprocessing: Handles missing values and encodes categorical features

Machine Learning Model: Uses K-Nearest Neighbors (KNN) classifier with hyperparameter tuning

Course Recommendations: Recommends courses from 8 different options across Science, Commerce, and Arts streams

How It Works
The system uses the following logic for recommendations:

Science Stream
High Interest: AI or Data Science (randomly selected)

Medium Interest: Python or AI (randomly selected)

Low Interest: Python

Commerce Stream
High Interest: Economics

Medium Interest: Accounting

Low Interest: Management

Arts Stream
High Interest: Sociology

Medium Interest: History

Low Interest: History

Model Performance
The KNN model achieves 93% accuracy in predicting the appropriate course recommendations based on the synthetic dataset.

Usage
To get a course recommendation for a new student:

python
# Create a new student profile
new_student = pd.DataFrame([[19, 'Science', 'Low']], 
                          columns=['Age', 'Stream', 'Interest_Level'])

# Get recommendation
recommended_course = knn_best.predict(new_student_preprocessed)
Requirements
Python 3.x

pandas

numpy

scikit-learn

Files
Course_Recommendation_System.ipynb: Jupyter notebook containing the complete implementation

README.md: This documentation file

Future Enhancements
Integration with real student data

Additional features like academic performance

More sophisticated recommendation algorithms

Web interface for user interaction
