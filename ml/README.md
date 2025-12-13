# Machine Learning & Data Processing 🧠

This folder contains the raw data, exploratory notebooks, and the logic used to train the recommendation models for **BookSense AI**.

## 📂 Directory Structure

- **`Books.csv`**: Dataset containing book details (ISBN, Title, Author, Year, Publisher, Image URLs).
- **`Ratings.csv`**: Dataset containing user ratings for books.
- **`Users.csv`**: Dataset containing user demographic info.
- **`book-recommender-system.ipynb`**: Jupyter Notebook used for initial Data Analysis (EDA), cleaning, and experimenting with algorithms.
- **`*.png`**: Visualizations and taxonomy diagrams used during research.

## 🤖 Recommendation Systems

We implemented two types of recommendation engines to provide a comprehensive experience:

### 1. Popularity-Based Recommender
**Goal**: Solve the "Cold Start" problem for new users by showing universally liked books.

**Logic**:
1.  **Filter**: We consider only books with at least **250 ratings** to ensure statistical significance.
2.  **Sort**: Books are sorted by their **Average Rating** in descending order.
3.  **Output**: The top 50 books are selected.

**Artifact**: `popular.pkl` (DataFrame containing Top 50 books).

### 2. Collaborative Filtering Recommender
**Goal**: Provide personalized recommendations based on similarity to books a user likes.

**Technique**: Item-Based Collaborative Filtering using **Cosine Similarity**.

**Logic**:
1.  **User Filtering**: We only consider users who have rated more than **200 books** ("active readers"). This reduces noise from casual users.
2.  **Book Filtering**: We only consider books that have received at least **50 ratings**. This ensures we have enough data points for vectorization.
3.  **Pivot Table**: Created a matrix where:
    -   **Rows** = Book Titles
    -   **Columns** = User IDs
    -   **Values** = Ratings
4.  **Similarity**: Calculated the Euclidean distance (Cosine Similarity) between all book vectors in the 2D space.

**Artifacts**:
-   `pt.pkl`: The pivot table.
-   `similarity_scores.pkl`: The 2D similarity matrix.
-   `books.pkl`: The original books dataframe for metadata lookup.

## ⚙️ How to Generate Backend Models

The production models are generated using the script located in `../backend/generate_models.py`. This script reads the CSV files from this `ml/` directory, processes them, and saves the serialized `.pkl` files to `../backend/models/`.

### Steps to Regenerate Models:

1.  Ensure you have the CSV datasets (`Books.csv`, `Ratings.csv`, `Users.csv`) in this `ml/` folder.
2.  Navigate to the `backend` directory:
    ```bash
    cd ../backend
    ```
3.  Run the generation script:
    ```bash
    python generate_models.py
    ```
4.  The script will:
    -   Load the CSVs.
    -   Perform the filtering and merging logic described above.
    -   Calculate similarity scores (this may take a few seconds).
    -   Save `popular.pkl`, `books.pkl`, `pt.pkl`, and `similarity_scores.pkl` into `backend/models/`.

## 📦 Dependencies
To run the analysis or generation script, you need:
-   `pandas`
-   `numpy`
-   `scikit-learn`
