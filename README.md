Builds a content-based recommendation system using machine learning
Uses a custom dataset with titles and genre-based feature descriptions
Applies TF-IDF Vectorizer to convert text features into numerical vectors
Calculates similarity between items using Cosine Similarity
Creates a similarity matrix to compare all items against each other
Ranks items based on similarity scores in descending order
Filters out the input item itself from the recommendation results
Returns top N most similar items as recommendations
Demonstrates the concept using smartphone brands as sample data
Built with Python, Pandas, Scikit-learn, and Jupyter Notebook
