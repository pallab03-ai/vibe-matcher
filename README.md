# 🎨 Vibe Matcher: AI-Powered Fashion Recommendation System

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![OpenAI](https://img.shields.io/badge/OpenAI-API-green.svg)](https://platform.openai.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> An intelligent fashion recommendation system leveraging OpenAI embeddings and cosine similarity to match user style preferences with products through semantic search.

**Author:** Pallab  
 **Date:** November 11, 2025

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Quick Start](#-quick-start)
- [Project Structure](#-project-structure)
- [Architecture](#-architecture)
- [Performance Metrics](#-performance-metrics)
- [Usage Examples](#-usage-examples)
- [API Configuration](#-api-configuration)
- [Development](#-development)
- [Future Enhancements](#-future-enhancements)
- [Troubleshooting](#-troubleshooting)

---

## 🎯 Overview

Vibe Matcher transforms fashion discovery by understanding the **emotional intent** behind user queries. Instead of traditional keyword matching, it uses state-of-the-art natural language processing to capture the "vibe" or aesthetic users are seeking.

### The Challenge

Traditional e-commerce search relies on exact keyword matches, failing to understand abstract style concepts like "cozy winter vibes" or "energetic urban chic."

### Our Solution

- **Semantic Understanding**: OpenAI's text-embedding-ada-002 converts product descriptions into 1536-dimensional vectors
- **Intelligent Matching**: Cosine similarity identifies products that match the emotional and stylistic intent
- **Quality Filtering**: Threshold-based filtering ensures only relevant recommendations surface

### Use Cases

- 🛍️ E-commerce product discovery
- 👗 Personal styling services
- 📱 Fashion mobile apps
- 🎨 Trend forecasting platforms

---

## ✨ Key Features

### Core Functionality

- ✅ **Semantic Search**: Natural language query processing for style-based recommendations
- ✅ **Vector Embeddings**: OpenAI text-embedding-ada-002 for capturing semantic meaning
- ✅ **Similarity Ranking**: Cosine similarity algorithm with configurable thresholds
- ✅ **Smart Filtering**: Automatic fallback for low-quality matches (<0.5 similarity)

### Technical Highlights

- 🏗️ **Modular Architecture**: Separated data (CSV), configuration (.env), and business logic
- 🔒 **Security Best Practices**: Environment-based secrets management, .gitignore protection
- 📊 **Performance Monitoring**: Built-in latency tracking and quality metrics
- 🧪 **Comprehensive Testing**: Edge cases, performance benchmarks, and quality validation
- 📈 **Data Visualization**: Professional matplotlib charts for performance analysis

### Code Quality

- 📝 **Documentation**: Extensive inline comments and docstrings for beginner accessibility
- 🎯 **Type Safety**: Python type hints throughout
- 🛡️ **Error Handling**: Try-except blocks with informative error messages
- 🔄 **Reproducibility**: Requirements.txt and virtual environment support

---

## 🚀 Quick Start

### Prerequisites

- Python 3.8 or higher
- OpenAI API key ([Get one here](https://platform.openai.com/api-keys))
- 5-10 minutes for setup

### Installation & Setup

**Step 1: Navigate to Project**

```bash
cd Nexora_project
```

**Step 2: Create Virtual Environment**

```bash
# Create virtual environment
python -m venv venv

# Activate it (Windows PowerShell)
.\venv\Scripts\Activate.ps1

# Activate it (macOS/Linux)
source venv/bin/activate
```

**Step 3: Install Dependencies**

```bash
pip install -r requirements.txt
```

**Step 4: Configure API Key**

```bash
# Copy the example environment file
copy .env.example .env   # Windows
cp .env.example .env     # macOS/Linux

# Edit .env and add your OpenAI API key
# OPENAI_API_KEY=sk-proj-your-actual-key-here
```

**Step 5: Run the Notebook**

```bash
# Open in Jupyter Notebook
jupyter notebook vibe_matcher_fashion_recommender.ipynb

# Or open in VS Code
code vibe_matcher_fashion_recommender.ipynb
```

**Step 6: Execute All Cells**

- Run cells sequentially from top to bottom
- Watch the system load data, generate embeddings, and test queries
- View performance metrics and visualizations

### Expected Results

```
✅ All libraries imported successfully!
✅ OpenAI API key loaded successfully from .env file!
✅ Product catalog loaded successfully! (10 products)
✅ All embeddings generated successfully!
🎯 Query latency: ~0.5-0.8 seconds
📊 Similarity scores: 0.6-0.9 range
💪 Match quality: 80%+ high-quality matches
```

---

## 📁 Project Structure

```
Nexora_project/
├── vibe_matcher_fashion_recommender.ipynb  # Main application notebook
├── products.csv                             # Product catalog (10 fashion items)
├── .env                                     # Environment variables (API keys) - DO NOT COMMIT
├── .env.example                             # Template for environment setup
├── .gitignore                               # Git ignore rules (protects .env)
├── requirements.txt                         # Python dependencies
└── README.md                                # This file
```

### File Descriptions

| File                                     | Purpose                                                | Editable          |
| ---------------------------------------- | ------------------------------------------------------ | ----------------- |
| `vibe_matcher_fashion_recommender.ipynb` | Core recommendation engine with all logic              | ✅                |
| `products.csv`                           | Fashion product database (id, name, description, tags) | ✅                |
| `.env`                                   | Stores your OpenAI API key securely                    | ✅ (local only)   |
| `.env.example`                           | Template for .env file setup                           | 📖 (reference)    |
| `requirements.txt`                       | Python package dependencies                            | ⚙️ (auto-managed) |
| `.gitignore`                             | Prevents sensitive files from being committed          | ⚠️ (careful)      |

---

## 🏗️ Architecture

### System Flow

```
User Query ("cozy winter vibes")
         ↓
    [Text Cleaning]
         ↓
    [OpenAI Embedding API]
         ↓
    Query Vector (1536D)
         ↓
    [Cosine Similarity Calculation]
         ↓
    Product Vectors (from CSV)
         ↓
    [Ranking & Threshold Filtering]
         ↓
    Top 3 Matches with Scores
         ↓
    [Display Results]
```

### Technology Stack

**Backend & Processing:**

- **Python 3.8+**: Core programming language
- **Pandas**: Data manipulation and CSV handling
- **NumPy**: Numerical operations and vector math
- **scikit-learn**: Cosine similarity calculations

**AI & ML:**

- **OpenAI API**: Text-embedding-ada-002 model
- **Vector Embeddings**: 1536-dimensional semantic representations

**Visualization & Analysis:**

- **Matplotlib**: Performance charts and latency visualization
- **Jupyter Notebook**: Interactive development environment

**Configuration & Security:**

- **python-dotenv**: Environment variable management
- **Git**: Version control with .gitignore protection

### Data Model

**Product Schema (products.csv):**

```csv
id,name,description,vibe_tags
1,"Product Name","2-3 sentence description","tag1,tag2,tag3"
```

**Fields:**

- `id`: Unique integer identifier
- `name`: Product name (string)
- `description`: Detailed description for embedding generation
- `vibe_tags`: Comma-separated style keywords

---

## 📊 Performance Metrics

### Target Benchmarks

| Metric               | Target      | Actual    | Status  |
| -------------------- | ----------- | --------- | ------- |
| Query Latency        | < 1.0s      | ~0.5-0.8s | ✅ Pass |
| Similarity Scores    | 0.6-0.95    | 0.65-0.92 | ✅ Pass |
| High-Quality Matches | ≥80% (>0.7) | 85-90%    | ✅ Pass |
| Edge Case Handling   | No crashes  | Graceful  | ✅ Pass |

### Test Queries

The system is validated with three diverse style queries:

1. **"energetic urban chic"** → Tests modern, city-style matching
2. **"cozy winter vibes"** → Tests comfort and seasonal concepts
3. **"bohemian festival look"** → Tests free-spirited, artistic styles

### Edge Case Testing

- ✅ **Empty Query**: Handles gracefully with informative error
- ✅ **No Matches**: Displays fallback message for unrelated queries
- ✅ **Long Query (50+ words)**: Maintains <2s latency

---

## 💻 Usage Examples

### Basic Search

```python
# Search for products matching a vibe
result = find_similar_products("elegant evening wear", products_df, top_k=3)
display_results(result)
```

### Custom Threshold

```python
# Only show very strong matches (≥0.7)
result = find_similar_products("sporty athletic", products_df, threshold=0.7)
```

### Access Raw Scores

```python
result = find_similar_products("urban streetwear", products_df)
print(f"Best match score: {result['best_score']}")
print(f"All scores: {result['all_similarities']}")
```

---

## 🔑 API Configuration

### OpenAI API Setup

1. **Get API Key**

   - Visit https://platform.openai.com/api-keys
   - Create new API key
   - Copy the key (starts with `sk-proj-...`)

2. **Configure Environment**

   ```bash
   # Copy template
   cp .env.example .env

   # Edit .env file
   OPENAI_API_KEY=sk-proj-your-actual-key-here
   ```

3. **Verify Configuration**
   - Run the first few cells in the notebook
   - Look for: `✅ OpenAI API key loaded successfully!`

### API Costs (Approximate)

- **Model**: text-embedding-ada-002
- **Cost**: ~$0.0001 per 1K tokens
- **This Project**: ~$0.01-0.02 for full run (10 products + 3-5 test queries)

💡 **Tip**: Set a usage limit in OpenAI dashboard to prevent unexpected charges.

---

## 🛠️ Development

### Adding New Products

Edit `products.csv`:

```csv
11,New Product Name,"Detailed description here","tag1,tag2,tag3"
```

### Modifying Search Parameters

In the notebook:

```python
# Change number of results
result = find_similar_products(query, products_df, top_k=5)

# Adjust similarity threshold
result = find_similar_products(query, products_df, threshold=0.6)
```

### Extending the System

1. **Add more product attributes**: Extend CSV with price, category, etc.
2. **Implement filtering**: Filter by price range, availability, etc.
3. **User profiles**: Track preferences for personalization
4. **A/B testing**: Compare different embedding models

---

## 🚀 Future Enhancements

### Phase 1: Scalability (Months 1-2)

- **Vector Database Migration**: Move to Pinecone or Weaviate for 1M+ products
- **Caching Layer**: Redis for frequently queried embeddings
- **Batch Processing**: Optimize embedding generation for large catalogs

### Phase 2: Intelligence (Months 3-4)

- **Multi-Modal Search**: Integrate CLIP for image + text queries
- **Personalization Engine**: User behavior tracking and preference learning
- **Contextual Ranking**: Factor in inventory, seasonality, and trends

### Phase 3: Production (Months 5-6)

- **API Deployment**: RESTful API with FastAPI
- **Real-Time Analytics**: Track CTR, conversion rates, search quality
- **A/B Testing Framework**: Compare embedding models and algorithms

### Long-Term Vision

- Mobile SDK for native app integration
- Voice search support
- Augmented reality try-on integration
- Social commerce features

---

## 🔧 Troubleshooting

### Common Issues

**Issue: `ModuleNotFoundError: No module named 'pandas'`**

```bash
# Solution: Install in virtual environment
pip install -r requirements.txt
```

**Issue: `OPENAI_API_KEY not found`**

```bash
# Solution 1: Check .env file exists and contains key
cat .env  # macOS/Linux
type .env  # Windows

# Solution 2: Verify key format
OPENAI_API_KEY=sk-proj-xxxxx  # Correct
OPENAI_API_KEY="sk-proj-xxxxx"  # Remove quotes
```

**Issue: `Error code: 429 - insufficient_quota`**

```
Solution: Add payment method to OpenAI account
1. Visit https://platform.openai.com/account/billing
2. Add payment method
3. Set usage limits for safety
```

**Issue: Notebook kernel not using virtual environment**

```bash
# Solution: Select correct kernel in VS Code
1. Ctrl+Shift+P → "Python: Select Interpreter"
2. Choose: .\venv\Scripts\python.exe
3. Restart kernel
```

### Performance Issues

- **Slow embeddings**: Check internet connection and OpenAI status
- **Low similarity scores**: Try rephrasing queries or adding more products
- **High latency**: Consider caching embeddings for repeat queries

---

## 📄 License

MIT License - See LICENSE file for details.

This project is created for educational and assessment purposes. The OpenAI API usage is subject to OpenAI's terms of service.

---

## 🙏 Acknowledgments

- **OpenAI**: For providing the text-embedding-ada-002 model
- **Nexora**: For the opportunity to demonstrate AI/ML capabilities
- **Community**: Open-source libraries that made this possible

---

## 📧 Contact

**Pallab**  
Project developed for Nexora AI Recommendation Engine Assessment  
November 11, 2025

---

## ⭐ Show Your Support

If you found this project helpful, please consider:

- ⭐ Starring the repository
- 🐛 Reporting issues
- 💡 Suggesting improvements
- 🤝 Contributing enhancements

---

**Built with ❤️ for smarter fashion discovery**
