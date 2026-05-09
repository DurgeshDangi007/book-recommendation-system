
📚 Book Recommender System


Project Overview

This project implements a personalized book recommendation system using machine learning clustering techniques. The goal is to help users discover new books based on their reading preferences by grouping similar books and recommending from clusters that align with a user’s past interactions or expressed interests. The front-end is built with Streamlit, offering an interactive and intuitive user interface.

Features

User-friendly Interface: A clean and interactive web interface built with Streamlit for selecting books and viewing recommendations.

Clustering-based Recommendations: Uses a pre-trained clustering model (e.g. via model.pkl) to cluster books.

Personalized Suggestions: For a given book or user history, recommends items from the same cluster or similar clusters.

Efficient Data Loading: Uses Python’s pickle module to quickly load pre-processed data and the trained model.

Interactive Controls: Leverages Streamlit widgets (select boxes, buttons, etc.) for user input and interaction.

Technologies Used

Python

Streamlit (for building the web application)

pickle (for serializing / deserializing models & data)

numpy (numerical operations)

pandas (data handling; pivot tables etc.)

scikit-learn (for clustering model and other ML utilities)

Installation & Setup

Follow these steps to run the project locally:

1. Clone the Repository
git clone https://github.com/satheeshyadav/book_recommender_system.git  
cd book_recommender_system

2. Run Setup Script (Optional)

If there is a setup.sh, it may handle environment setup and dependencies:

bash setup.sh


If not, or the script fails, follow the manual setup:

3. Manual Setup

Create a virtual environment:

python -m venv venv
# On Linux / macOS:
source venv/bin/activate
# On Windows:
.\venv\Scripts\activate


Install dependencies:

pip install -r requirements.txt


Make sure requirements.txt includes all necessary packages (streamlit, numpy, pandas, scikit-learn, etc.).

4. Ensure Data & Artifacts Are Present

Place the raw data files (BX-Book-Ratings.csv, BX-Books.csv, BX-Users.csv, etc.) in the correct directory (often root).
Also ensure your processed data & model artifacts (e.g. book_names.pkl, final_rating.pkl, model.pkl, book_pivot.pkl) are present in the artifacts/ folder (or appropriate location), as app.py will load them directly.

If they are missing, you may need to run the preprocessing and training scripts (e.g. scripts/preprocess_data.py, models/train_model.py) to generate them.

5. Run the Streamlit Application

From the project root:

streamlit run app.py


Streamlit will open the app in your browser, usually at http://localhost:8501.

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/70614c86-d347-4b99-8f5c-7d0cbda36db6" />

Usage

Select a Book: Use the UI to choose a book from the dropdown or input field.

Get Recommendations: The model loads the relevant cluster and suggests books from that cluster.

Explore: Browse through the recommended books and discover new ones based on your interest.

Screenshots / Visuals

Include screenshots of your application (e.g. main interface, recommendation results).
Add descriptive captions like:

“Main application interface showing book selection and suggested books.”

You can host them in an assets/ or screenshots/ folder and refer to them in your README or post.

Future Enhancements

Here are ideas to extend the project:

Integrate external APIs (e.g. Google Books API, Goodreads API) for richer metadata (cover images, descriptions).

Build user profiles & reading histories to improve personalization.

Introduce hybrid recommendation approaches (e.g. combine clustering with collaborative filtering).

Enhance the UI with custom styling, better layout, or advanced Streamlit components.

Deploy the app to a cloud platform (e.g. Streamlit Cloud, Heroku, Hugging Face Spaces).

Contributing

Contributions are welcome! If you find bugs, have feature ideas, or want to improve the project, feel free to open an issue or submit a pull request.

License

This project is open-sourced under the MIT License. See the LICENSE file for detail.

Note for You:

Replace the GitHub URL with your own username (if needed).

Add real screenshots to your repository and update image links.

Double-check that setup.sh, requirements.txt, and the artifact paths align with your project structure.







