# AI-Powered Book Recommendation System

A sophisticated book recommendation system that combines collaborative filtering, content-based recommendations, and AI-powered ranking using Neo4j graph database and OpenAI's GPT-4.

## 🌟 Features

- **Hybrid Recommendation Engine**
  - Graph-based collaborative filtering using Neo4j
  - Content-based recommendations using embeddings
  - AI-powered ranking system using GPT-4
  - User preference learning and profile building

- **Advanced Algorithms**
  - FastRP (Fast Random Projection) for graph embeddings
  - Contrastive learning for user preferences
  - Cosine similarity for content matching
  - Temperature-based scoring system

- **Technical Components**
  - Neo4j graph database integration
  - OpenAI API integration
  - React-based user interface
  - TypeScript support

## 🌟 System Architecture Flow

```mermaid
graph TD
    A[Data Ingestion] --> B[Neo4j Database]
    B --> C[Recommendation Engine]
    
    subgraph "Data Processing"
        A --> D[Book Data Processing]
        A --> E[User Ratings Processing]
        D --> |neo4j_books_insertion.py| B
        E --> |neo4j_ratings_insertion.py| B
    end
    
    subgraph "Recommendation Systems"
        C --> F[Collaborative Filtering]
        C --> G[Content-Based]
        C --> H[Hybrid Recommendations]
        F --> I[Agent Layer]
        G --> I
        H --> I
    end
    
    I --> J[UI Display]
    K[User Interaction] --> E
```
```mermaid
graph LR
    A[Input Data] --> B[Data Processing]
    B --> C[Feature Extraction]
    C --> D[Similarity Calculation]
    D --> E[Ranking & Filtering]
    E --> F[Recommendations]

    %% Style for better GitHub rendering
    classDef default fill:#f9f9f9,stroke:#333,stroke-width:2px;
    classDef highlight fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    class A,F highlight
```
## 🔄 Data Processing Flow

```mermaid
sequenceDiagram
    participant CSV as CSV Files
    participant P as Data Processor
    participant N as Neo4j DB
    participant U as User Profiles
    
    CSV->>P: Load Rating Data
    P->>P: Filter Invalid Ratings
    P->>P: Create Batches
    loop Each Batch
        P->>N: Process Batch
        Note over P,N: Concurrent Processing
        N-->>P: Batch Status
    end
    P->>U: Generate User Profile
    P->>P: Calculate Statistics
```

## 📊 Recommendation Flow

```mermaid
sequenceDiagram
    participant U as User
    participant R as Recommender
    participant N as Neo4j
    participant G as GPT-4
    participant C as Content Engine

    U->>R: Request Recommendations
    par Collaborative Filtering
        R->>N: Get Similar Users
        N-->>R: User Similarities
    and Content-Based
        R->>C: Get Content Matches
        C-->>R: Content Scores
    end
    R->>G: Get AI Ranking
    G-->>R: Ranked Results
    R->>U: Return Recommendations
```

```mermaid
graph TD
    subgraph State Space
        A1[User Preferences]
        A2[Interaction History]
        A3[Current Recommendations]
    end

    subgraph Profile Generation
        B[User Profile Generator]
    end

    subgraph System Prompt
        C1[Base System Prompt]
        C2[Chain of Thought Template]
    end

    subgraph Agent Layer
        D1[Context Processor]
        D2[Scoring Engine]
        D3[Weight Optimizer]
    end

    subgraph Action Space
        E1[Content Weight]
        E2[Collaborative Weight]
        E3[Agent Weight]
    end

    subgraph Output Layer
        F[Final Recommendation Score]
    end

    %% Connections
    A1 & A2 & A3 --> B
    B --> D1
    C1 & C2 --> D1
    D1 --> D2
    D2 --> D3
    D3 --> E1 & E2 & E3
    E1 & E2 & E3 --> F

    %% Process Flow Notes
    class B processNode
    class D1,D2,D3 agentNode
    class F outputNode

    %% Styling
    classDef processNode fill:#a7c7e7,stroke:#333,stroke-width:2px
    classDef agentNode fill:#ffb6c1,stroke:#333,stroke-width:2px
    classDef outputNode fill:#98fb98,stroke:#333,stroke-width:2px

    %% Add descriptions
    B -.- |"Generates unified profile"| D1
    D1 -.- |"Processes context with CoT"| D2
    D2 -.- |"Scores 0-1"| D3
    D3 -.- |"Adjusts weights"| F
```

## 🗂 Code Structure

### Data Processing Components

#### 1. Neo4j Ratings Insertion (`neo4j_ratings_insertion.py`)
- Handles user ratings data processing and insertion
- Features:
  ```python
  BATCH_SIZE = 1000
  MAX_WORKERS = 4
  ```
- Key Functions:
  - `process_batch()`: Processes rating batches concurrently
  - `create_user_book_relationships()`: Manages rating insertions
  - Statistics tracking and reporting

Example Usage:
```python
from neo4j_ratings_insertion import create_user_book_relationships

# Process ratings file
stats = create_user_book_relationships("path/to/ratings.csv", 1)
print(f"Success rate: {stats['success_rate']}%")
```

#### 2. Neo4j Books Insertion (`neo4j_books_insertion.py`)
- Manages book data insertion
- Batch processing with retry mechanism
- Index creation and optimization

### Recommendation Components

#### 1. Content-Based Engine (`content_reco.py`)
- Implements content-based recommendations using embeddings
- Features:
  - Contrastive scoring
  - User preference learning
  - Customizable filters

#### 2. AI Ranking System (`agentic_ranking.py`)
- GPT-4 powered ranking system
- Dynamic weight calculation
- User profile analysis

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- Neo4j Database
- Node.js and npm (for UI)
- OpenAI API key

### Environment Variables
```env
NEO4J_PASSWORD=your_password
NEO4J_URL=bolt://localhost:7687
NEO4J_USER=neo4j
OPENAI_API_KEY=your_openai_api_key
```

### Installation Steps

1. **Database Setup**
```bash
# Start Neo4j
neo4j start

# Initialize database
python setup_db.py
```

2. **Data Processing**
```bash
# Process ratings data
python neo4j_ratings_insertion.py

# Process book data
python neo4j_books_insertion.py
```

3. **Start Services**
```bash
# Start main application
python main.py

# Start UI (in separate terminal)
cd UI && npm run dev
```

## 📈 Performance Metrics

### Data Processing
- Batch Size: 1000 records
- Concurrent Processing: 4 workers
- Average Processing Speed: ~5000 records/minute
- Success Rate: >98%

### Recommendation Engine
- Response Time: <500ms
- Accuracy: >85%
- User Profile Generation: <2s

## ⚙️ Configuration

### Neo4j Settings
```python
BATCH_SIZE = 1000
MAX_CONNECTION_LIFETIME = 20
MAX_WORKERS = 4
```

### Recommendation Parameters
```python
EMBEDDING_DIMENSION = 128
SIMILARITY_THRESHOLD = 0.5
TEMPERATURE = 0.1
MIN_RATINGS = 5
```

## 🔬 Technical Architecture

### 1. Data Processing Layer

#### 1.1 Ratings Processing (`neo4j_ratings_insertion.py`)
```python
BATCH_SIZE = 1000
MAX_WORKERS = 4
RATING_MAP = {
    "did not like it": -2,
    "it was ok": -1,
    "liked it": 0,
    "really liked it": 1,
    "it was amazing": 2
}
```

**Key Components:**
- **Batch Processing System**
  - Concurrent execution with ThreadPoolExecutor
  - Dynamic batch size adjustment
  - Memory-efficient CSV reading with pandas
  - Error handling with automatic retries

**Process Flow:**
1. CSV Loading and Validation
   ```python
   df = pd.read_csv(csv_path)
   df = df[df['Rating'] != "This user doesn't have any rating"]
   ```

2. Batch Creation
   ```python
   batches = [df[i:i + BATCH_SIZE].to_dict('records') 
             for i in range(0, len(df), BATCH_SIZE)]
   ```

3. Neo4j Query Optimization
   ```python
   query = """
   UNWIND $batch as row
   MATCH (b:Book {name: row.book_name})
   MERGE (u:User {id: row.user_id})
   MERGE (u)-[r:RATED]->(b)
   SET r.rating = row.rating_value
   """
   ```

#### 1.2 Books Processing (`neo4j_books_insertion.py`)
**Features:**
- Exponential backoff retry mechanism
- Batch size: 500 records
- Connection pooling optimization
- Automatic index creation

**Data Schema:**
```python
book_schema = {
    'id': 'string',
    'name': 'string',
    'pagesNumber': 'integer',
    'rating': 'float',
    'ratingDist1': 'integer',
    'ratingDist2': 'integer',
    'ratingDist3': 'integer',
    'ratingDist4': 'integer',
    'ratingDist5': 'integer',
    'ratingDistTotal': 'integer',
    'publishMonth': 'integer',
    'publishDay': 'integer',
    'publisher': 'string',
    'countsOfReview': 'integer',
    'publishYear': 'integer',
    'language': 'string',
    'authors': 'string',
    'isbn': 'string',
    'description': 'string'
}
```

### 2. Recommendation Engine

#### 2.1 Content-Based System (`content_reco.py`)
**Technical Components:**
1. **Embedding Generation**
   ```python
   def calculate_similarity(embedding1, embedding2):
       norm1 = embedding1 / np.linalg.norm(embedding1)
       norm2 = embedding2 / np.linalg.norm(embedding2)
       return cosine_similarity(norm1.reshape(1, -1), 
                              norm2.reshape(1, -1))[0][0]
   ```

2. **Contrastive Scoring**
   ```python
   def contrastive_score(book_embedding, liked_embedding, 
                        disliked_embedding, temperature=0.1):
       sim_like = calculate_similarity(book_embedding, liked_embedding)
       sim_dislike = calculate_similarity(book_embedding, disliked_embedding)
       numerator = np.exp(sim_like / temperature)
       denominator = np.exp(sim_like / temperature) + \
                    np.exp(sim_dislike / temperature)
       return numerator / denominator
   ```

3. **Filtering System**
   - Rating threshold filtering
   - Language filtering
   - Publication year filtering
   - Page count filtering

#### 2.2 AI Ranking System (`agentic_ranking.py`)
**Components:**
1. **Weight Calculation**
   - Dynamic weight adjustment based on user profile
   - GPT-4 powered profile analysis
   - Score normalization

2. **Ranking Algorithm**
   ```python
   weights = {
       'content': float(weights[0]),
       'collaborative': float(weights[1]),
       'predicted_rating': float(weights[2])
   }
   ```

3. **Score Combination**
   ```python
   combined_score = (
       weights['content'] * content_score +
       weights['collaborative'] * collab_score
   )
   ```

### 3. Database Schema

#### 3.1 Neo4j Graph Structure
```cypher
// Nodes
(User {id: string})
(Book {
    id: string,
    name: string,
    authors: string,
    rating: float,
    ...
})

// Relationships
(User)-[RATED {rating: integer}]->(Book)
```

#### 3.2 Indexes
```cypher
CREATE INDEX book_embedding_idx FOR (b:Book) ON (b.embedding_fastrp)
CREATE INDEX user_id_idx FOR (u:User) ON (u.id)
CREATE INDEX rating_idx FOR ()-[r:RATED]-() ON (r.rating)
CREATE INDEX book_name_idx FOR (b:Book) ON (b.name)
CREATE INDEX book_author_idx FOR (b:Book) ON (b.authors)
```

## 🔄 Process Flows

### 1. Data Ingestion Flow
1. **Initial Data Loading**
   - CSV file validation
   - Data type verification
   - Missing value handling

2. **Batch Processing**
   - Dynamic batch size adjustment
   - Memory monitoring
   - Progress tracking

3. **Database Insertion**
   - Connection pool management
   - Transaction handling
   - Error recovery

### 2. Recommendation Generation Flow
1. **User Profile Analysis**
   ```python
   # Load user profiles
   with open(user_file, 'rb') as f:
       user_profiles = pickle.load(f)
   ```

2. **Multi-Model Processing**
   - Parallel execution of recommendation models
   - Score normalization
   - Result aggregation

3. **AI-Powered Ranking**
   - Profile-based weight calculation
   - Score combination
   - Final ranking generation

## ⚙️ Advanced Configuration

### 1. Neo4j Configuration
```python
driver_config = {
    'max_connection_lifetime': 20,
    'max_connection_pool_size': 50,
    'connection_acquisition_timeout': 60
}
```

### 2. Recommendation Parameters
```python
recommendation_config = {
    'embedding_dimension': 128,
    'iteration_weights': [0.8, 1.0, 1.0],
    'similarity_threshold': 0.5,
    'temperature': 0.1,
    'min_ratings': 5
}
```

### 3. Performance Tuning
```python
system_config = {
    'batch_size': 1000,
    'max_workers': 4,
    'retry_attempts': 5,
    'backoff_factor': 2
}
```

## 🔍 Monitoring and Logging

The system provides detailed statistics and logging:
- Processing progress with tqdm
- Success rates per file
- Error logging and handling
- Performance metrics

Example Output:
```
File 1 Summary:
Total processed: 10000
Successfully inserted: 9850
Success rate: 98.50%
```

    
## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/NewFeature`)
3. Commit changes (`git commit -m 'Add NewFeature'`)
4. Push to branch (`git push origin feature/NewFeature`)
5. Open Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📞 Support

For questions and support, please open an issue in the repository.
