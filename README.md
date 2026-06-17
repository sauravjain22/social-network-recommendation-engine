# Social Network Recommendation Engine

## About The Project

This project is a simple social network recommendation system built using Python and JSON data.

The goal of the project is to simulate recommendation features commonly found on social media platforms such as Facebook, LinkedIn, and Instagram.

The system can:

* Recommend new people to connect with
* Recommend pages based on user interests
* Clean and prepare raw data before generating recommendations

This project was created to practice Python programming, data structures, data cleaning, and recommendation system concepts.

---

## Features

### 1. Data Cleaning

Before generating recommendations, the data is cleaned by:

* Removing duplicate friends
* Removing duplicate pages
* Removing inactive users
* Removing users with missing names

Clean data helps improve recommendation quality.

---

### 2. People You May Know

This feature suggests potential friends using mutual connections.

Example:

If User A knows User B and User C, and both User B and User C know User D, then User D may be recommended to User A.

---

### 3. Pages You Might Like

This feature recommends pages based on shared interests.

If two users like similar pages, pages liked by one user can be recommended to the other.

---

## Technologies Used

* Python
* JSON
* Dictionaries
* Sets
* List Comprehensions

---

## Project Structure

```text
CWH-DS/

├── Loading_data.ipynb
├── cleaning_structuring.ipynb
├── people_you_may_know.ipynb
├── pages_you_might_like.ipynb

├── codebook_data.json
├── codebook_data2.json
├── cleaned_data2.json
├── massive_social_network.json

├── QandA.txt
└── README.md
```

---

## Concepts Demonstrated

* Data Cleaning
* Recommendation Systems
* Similarity Analysis
* Ranking Algorithms
* Set Operations
* Dictionary Operations
* JSON Processing

---

## Example Output

### People You May Know

```python
[4, 8, 15, 23]
```

### Pages You Might Like

```python
[128, 578, 569, 594, 872]
```

---

## Future Improvements

Some improvements I would like to add in future versions:

* Recommendation scores
* Explainable recommendations
* Machine Learning based recommendations
* Database integration
* Dashboard for visualization

---

## What I Learned

Through this project I improved my understanding of:

* Python programming
* Data structures
* Working with JSON files
* Data cleaning techniques
* Recommendation system fundamentals
* Real-world problem solving


