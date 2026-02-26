# recommendation-amazon2023-digital-music-coldstart-metadata.ipynb
Cold-start aware digital music recommendation system built on Amazon Reviews'23 using collaborative filtering and metadata-based content modeling with temporal evaluation

# Digital Music Cold-Start Recommendation System  
*(Amazon Reviews'23 — Digital_Music)*

## Project Overview
This project simulates a **digital music discovery feed** and explores hybrid recommendation strategies for addressing the **item cold-start problem**.

In large-scale content platforms, newly released or long-tail items often lack sufficient interaction history, making collaborative filtering ineffective. To tackle this challenge, this project combines **collaborative filtering** and **metadata-based content modeling** to improve recommendation coverage and diversity.

The system is built using the **Amazon Reviews'23 Digital_Music dataset**, which provides anonymized user-item interaction logs and rich item metadata.

---

## Key Objectives
- Build a recommendation pipeline reflecting real-world product scenarios
- Evaluate collaborative filtering under temporal constraints
- Simulate item cold-start by removing interaction history
- Demonstrate how content-based modeling can recover cold-start recall
- Provide offline evaluation aligned with industry practices

---

## Dataset
Source: Amazon Reviews'23 (McAuley Lab)

### Interaction Data
- user_id
- parent_asin (item ID)
- rating
- timestamp

### Item Metadata
- title
- description
- categories
- features
- brand / store / main_category (when available)

Ratings are converted into **implicit feedback** where `rating ≥ 4` is treated as positive engagement.

---

## Methodology

### 1. Temporal Evaluation
A **leave-last-out** strategy is applied:
- Train on each user's historical interactions
- Test on their most recent positive interaction  
This avoids information leakage and better simulates online serving.

---

### 2. Cold-Start Simulation
To reproduce real-world challenges:
- 10% of items are randomly designated as **cold items**
- Their interaction history is removed from training
- Collaborative filtering cannot recommend them
- Content-based modeling is evaluated on these cold items

---

### 3. Collaborative Filtering (Warm Items)
- Item-based CF using cosine similarity
- Top-N ranking from similarity-weighted user history
- Popularity baseline for comparison

---

### 4. Content-Based Recommendation (Cold Items)
- Item text features constructed from metadata
- TF-IDF vectorization
- User profile = mean vector of interacted items
- Cosine similarity retrieval enables recommendation of unseen items

---

## Evaluation Metrics
Offline evaluation focuses on ranking quality:

- HitRate@K
- Precision@K
- Recall@K

Evaluation slices:
- Warm items → CF vs Popularity
- Cold items → Content-based retrieval

---

## Results (Expected Observations)
- CF outperforms popularity on warm items
- CF fails on cold items due to missing interaction signals
- Content-based modeling restores recall for cold-start items
- Hybrid modeling provides broader coverage and better discovery

---

## Tech Stack
- Python
- Pandas / NumPy
- Scikit-learn
- Hugging Face datasets
- TF-IDF (content modeling)
- Cosine similarity retrieval
- Matplotlib

---

## Project Structure




---

## How to Run
1. Install dependencies


2. Launch notebook



3. Adjust dataset sampling size for memory constraints

---

## Skills Demonstrated
- Recommendation system design
- Temporal offline evaluation
- Cold-start simulation and mitigation
- Collaborative filtering and content-based retrieval
- Hybrid recommendation thinking
- Reproducible ML pipeline development

---

## Future Improvements
- Hybrid ranking (CF score + content score)
- Approximate nearest neighbor retrieval (Faiss / HNSW)
- Deep learning embeddings for content modeling
- Diversity and novelty metrics
- Multi-stage recommendation architecture (recall → rank)

---

## Motivation
My research background involves applying statistical learning and pattern recognition to complex real-world datasets. This project demonstrates how similar methodologies can be translated into modern recommendation systems, particularly in handling cold-start challenges and integrating heterogeneous data sources.

---

## License
MIT
