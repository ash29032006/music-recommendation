# Music Recommendation System

A content-based music recommendation system that leverages **Cosine Similarity** to suggest songs based on a user's listening history.

## 🚀 Overview

This project implements a simple yet effective recommendation engine. It creates a user profile by averaging the feature vectors of songs in a "seed queue" and then recommends new songs that are mathematically similar to that profile.

## 🛠 Tech Stack

- **Python**: Core programming language.
- **NumPy**: For vector operations and similarity calculations.
- **Pandas**: For data manipulation and CSV handling.
- **Jupyter Notebook**: Interactive development environment.

## 📂 Project Structure

- `Music_recommendation.ipynb`: The primary notebook containing the logic for profile generation and recommendation.
- `music_DATA.csv`: A dataset consisting of songs with one-hot encoded features for Artists and Genres.
- `Music-Recommendation-System.pptx`: A presentation deck explaining the project's architecture and performance.

## ⚙️ How It Works

1. **Feature Vectorization**: Songs are represented as high-dimensional vectors based on their artist and genre.
2. **User Profiling**: When a user selects a set of songs, the system calculates the *mean vector* (User Profile) of these selections.
3. **Similarity Scoring**: The system computes the **Cosine Similarity** between the User Profile and all other songs in the dataset:
   $$ \text{similarity} = \frac{A \cdot B}{\|A\| \|B\|} $$
4. **Ranking**: Songs are ranked by their similarity scores, and the top-k results are returned as recommendations.

## 📊 Dataset

The dataset includes features such as:
- **Artists**: The Weeknd, Eagles, Queen, Britney Spears, Nirvana, etc.
- **Genres**: Pop, Rock, Metal, EDM, RnB.

## 📧 Author

**Ashwin Harish**
[GitHub Profile](https://github.com/ash29032006)
