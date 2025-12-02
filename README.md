# RAG-Food — 
👤 Author

Ashmin Aryal
Cyber Security Student

🛠️ Project Customisation Overview

This repository is my original RAG-Food System, developed as part of my Week 2 RAG assignment. I customised the RAG pipeline by:

Adding 15 newly crafted food items with rich semantic metadata

Enhancing the system’s dataset quality for better embedding performance

Creating a structured query test suite to validate retrieval accuracy

Writing professional, thorough documentation

Following an industry-standard Git workflow (fork → branch → commit → push)

Adding a detailed reflection demonstrating RAG and vector search understanding

This project not only meets the assignment requirements but also serves as a portfolio-ready example of my ability to work with RAG systems, embeddings, vector databases, and AI-powered applications.

🌟 2. List of 15 New Food Items (Brief Descriptions)
🇳🇵 Nepali / Cultural Dishes
Food	Brief Description
Dal Bhat	Nepal’s national staple made from rice and lentils; rich in plant protein and cultural significance.
Vegetable Momo	Steamed dumplings filled with vegetables, served with spicy tomato-sesame achar.
Gundruk ko Jhol	Fermented leafy-green soup; high in probiotics with a unique sour flavour.
Sel Roti	Ring-shaped sweet rice bread traditionally made during festivals like Dashain and Tihar.
Aloo Tama	Tangy potato and bamboo shoot stew, showcasing traditional fermentation techniques.
🥗 Healthy / Nutrition-Focused Foods
Food	Brief Description
Grilled Salmon with Lemon	High in omega-3 fatty acids; light and heart-healthy.
Quinoa Chickpea Bowl	Protein-packed vegan bowl with quinoa, chickpeas, and tahini dressing.
Greek Yogurt Parfait	High-protein breakfast/snack with fruit, nuts, and probiotics.
Stir-Fried Tofu & Broccoli	Vegan protein dish rich in iron, calcium, and micronutrients.
Lentil & Spinach Soup	One-pot nutritious soup high in iron, folate, and dietary fiber.
🌍 International Dishes
Food	Brief Description
Margherita Pizza	Classic Italian pizza topped with tomato, basil, and fresh mozzarella.
Chicken Tikka	Yogurt-marinated grilled chicken seasoned with aromatic spices.
Avocado & Cucumber Sushi Maki	Vegan Japanese sushi roll with fresh vegetables and seasoned rice.
Shakshuka	North African dish of poached eggs in a spicy tomato-pepper sauce.
Bean Tacos (Tacos de Maíz)	Corn tortillas filled with beans, salsa, and lime—naturally gluten-free.

🌟 3. Installation & Setup Instructions

Follow these steps to run my enhanced RAG-Food system locally:

1. Install Requirements

Python 3.10+

Ollama

Git

VS Code Insiders 

2. Clone Your Fork
git clone https://github.com/<your-username>/ragfood.git
cd ragfood

3. Download Required Models (Ollama)
ollama pull mxbai-embed-large
ollama pull llama3.2

4. Install Python Dependencies
python -m venv .venv

# Windows
.venv\Scripts\activate

pip install --upgrade pip
pip install chromadb requests

5. Run the RAG Application
python rag_run.py

We should now see the system start and be ready to accept user queries.


🌟 4. Sample Queries & Expected Responses
Query	Expected Response
“What is Dal Bhat?”	Provides a detailed cultural and nutritional explanation.
“Which foods are high in plant protein?”	Suggests tofu stir-fry, lentil soup, quinoa bowl, beans, etc.
“What are the vegan options?”	Lists sushi maki, tacos, tofu, gundruk jhol, lentil soup.
“Tell me about Nepali fermented foods.”	Explains gundruk, tama, and Nepali preservation methods.
“Which dishes are gluten-free?”	Includes dal bhat, tacos, lentil soup, salmon.
“What foods can be grilled?”	Shows grilled salmon, chicken tikka, some vegetables.
“Explain the cultural importance of Sel Roti.”	Mentioning Dashain/Tihar traditions and family preparation.
🌟 5. Screenshots

All screenshots demonstrating system functionality are saved in:

ragfood screenshot part 1


This folder includes:

Terminal showing successful system start

10+ query/response examples

Dietary filter demonstrations

Cultural food explanations

These screenshots verify that the RAG system works correctly with my enhanced dataset.


🌟 6. Personal Reflection 

Working on the RAG-Food enhancement project helped me understand the deeper mechanics of Retrieval-Augmented Generation and why high-quality data is essential for meaningful AI results. As I added my 15 food items, I saw clearly how detailed descriptions greatly improved embedding quality and retrieval accuracy. When I included specific elements like cultural context, preparation methods, and nutritional explanations, the model produced richer and more relevant answers. Shorter or less descriptive entries led to weaker results, proving that good RAG systems depend more on data quality than model size.

Throughout the project, I also gained a solid understanding of semantic search. Using the mxbai-embed-large embedding model showed me how text becomes numerical vectors that encode meaning. This allowed the system to correctly answer questions like “high-protein foods” even when those keywords were not explicitly mentioned in the dataset. I also learned the important role of consistent schema, chunking, and metadata in improving retrieval stability.

The Git workflow strengthened my real-world development skills—forking a repo, creating feature branches, writing meaningful commits, pushing updates, and maintaining clean code. These are essential skills for any AI or software engineer.

Overall, this project improved my confidence in RAG architectures, vector databases, embeddings, data engineering, and professional Git practices. It prepared me for more advanced AI development in the future.
© 2025 Ashmin Aryal
