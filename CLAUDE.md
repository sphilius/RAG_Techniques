# CLAUDE.md - AI Assistant Guide for RAG_Techniques Repository

**Version:** 1.0
**Last Updated:** November 17, 2025
**Purpose:** Comprehensive guide for AI assistants (like Claude, GPT, etc.) working with the RAG_Techniques codebase

---

## 📋 Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Architecture](#codebase-architecture)
3. [Development Workflows](#development-workflows)
4. [Key Conventions & Standards](#key-conventions--standards)
5. [Common Tasks & Patterns](#common-tasks--patterns)
6. [Testing Guidelines](#testing-guidelines)
7. [Contributing New Techniques](#contributing-new-techniques)
8. [Troubleshooting](#troubleshooting)
9. [AI Assistant Best Practices](#ai-assistant-best-practices)

---

## Repository Overview

### Mission
This is the **world's most comprehensive RAG techniques repository**, providing tutorials and production-ready implementations of 33 Retrieval-Augmented Generation techniques.

### Key Statistics
- **33 RAG Techniques** across 6 categories
- **33 Jupyter Notebooks** for interactive learning
- **18 Python Scripts** for production use
- **30+ SVG Diagrams** for visual explanations
- **363 lines** of shared utility functions
- **20,000+ community members**

### Target Users
- Researchers benchmarking RAG techniques
- ML Engineers building production systems
- Students learning RAG fundamentals
- Organizations evaluating RAG approaches

---

## Codebase Architecture

### Directory Structure

```
RAG_Techniques/
│
├── all_rag_techniques/                    # 33 Jupyter notebooks
│   ├── simple_rag.ipynb                   # Basic RAG implementation
│   ├── simple_rag_with_llamaindex.ipynb   # LlamaIndex version
│   ├── HyDe_Hypothetical_Document_Embedding.ipynb
│   ├── graph_rag.ipynb
│   └── ... (30 more notebooks)
│
├── all_rag_techniques_runnable_scripts/   # 18 production Python scripts
│   ├── simple_rag.py
│   ├── query_transformations.py
│   ├── graph_rag.py
│   └── ... (15 more scripts)
│
├── evaluation/                            # Evaluation frameworks
│   ├── evalute_rag.py                     # DeepEval integration
│   ├── evaluation_deep_eval.ipynb         # DeepEval notebook
│   ├── evaluation_grouse.ipynb            # GroUSE notebook
│   └── define_evaluation_metrics.ipynb
│
├── data/                                  # Sample datasets
│   ├── nike_2023_annual_report.txt        # 367 KB text
│   ├── Understanding_Climate_Change.pdf   # 202 KB PDF
│   ├── customers-100.csv                  # 17 KB CSV
│   └── q_a.json                          # 177 Q&A pairs
│
├── images/                                # SVG diagrams (Mermaid-generated)
│   ├── crag.svg
│   ├── context_enrichment_window.svg
│   └── ... (30+ more diagrams)
│
├── tests/                                 # pytest test suite
│   ├── conftest.py                        # Fixtures and configuration
│   └── test_imports.py                    # Import validation tests
│
├── .github/workflows/                     # CI/CD pipelines
│   ├── github-test.yml                    # PR testing
│   └── local-test.yml                     # Local testing
│
├── helper_functions.py                    # Shared utilities (363 lines)
├── README.md                              # Main documentation (516 lines)
├── CONTRIBUTING.md                        # Contribution guide (156 lines)
├── UPDATES.md                             # Status report
├── CLAUDE.md                              # This file
└── LICENSE                                # Non-commercial license
```

### Core Files Explained

#### `helper_functions.py` (363 lines)
**Purpose:** Centralized utility functions used across multiple techniques

**Key Functions:**
```python
# Document Processing
- encode_pdf(path, chunk_size, chunk_overlap) -> FAISS vectorstore
- encode_from_string(content, chunk_size, chunk_overlap) -> FAISS vectorstore
- read_pdf_to_string(path) -> str
- replace_t_with_space(list_of_documents) -> list

# Retrieval Operations
- retrieve_context_per_question(question, retriever) -> context
- bm25_retrieval(bm25, cleaned_texts, query, k) -> List[str]

# Question Answering
- create_question_answer_from_context_chain(llm) -> chain
- answer_question_from_context(question, context, chain) -> dict

# Utilities
- text_wrap(text, width) -> str
- show_context(context) -> None
- exponential_backoff(attempt) -> awaitable
- retry_with_exponential_backoff(coroutine, max_retries) -> result

# Provider Abstraction
- get_langchain_embedding_provider(provider, model_id) -> embeddings
```

**Supported Embedding Providers:**
- OpenAI (`EmbeddingProvider.OPENAI`)
- Cohere (`EmbeddingProvider.COHERE`)
- Amazon Bedrock (`EmbeddingProvider.AMAZON_BEDROCK`)

**When to Use:**
- ✅ Always import and reuse these functions
- ✅ Extend with new utilities as needed
- ❌ Don't duplicate functionality already present

---

## Development Workflows

### Workflow 1: Adding a New Jupyter Notebook

**Step-by-Step Process:**

1. **Create Notebook Structure**
   ```
   all_rag_techniques/your_technique_name.ipynb
   ```

2. **Follow Standard Notebook Structure:**
   ```markdown
   # 1. Title and Overview
   - Clear title with emoji
   - Brief overview of technique

   # 2. Detailed Explanation
   - Motivation
   - Key components
   - Method details
   - Benefits

   # 3. Visual Representation
   - Mermaid diagram (create at mermaid.live)
   - Export as SVG to images/
   - Display: ![Technique Name](../images/technique-name.svg)

   # 4. Implementation
   - Step-by-step Python code
   - Clear comments and explanations
   - Use helper_functions.py where applicable

   # 5. Usage Example
   - Practical demonstration
   - Real data from data/ folder

   # 6. Comparison
   - Compare with basic RAG
   - Qualitative and quantitative analysis

   # 7. Additional Considerations
   - Limitations
   - Potential improvements
   - Specific use cases

   # 8. References
   - Citations
   - Related resources
   ```

3. **Code Cell Best Practices:**
   - Precede each code cell with markdown describing its purpose
   - Clear all outputs before committing
   - Use consistent formatting
   - Add helpful comments

4. **Update Documentation:**
   - Add to README.md technique table
   - Add to README.md technique list
   - Update numbers for subsequent techniques
   - Choose appropriate category and emoji

5. **Create Visual Diagram:**
   - Use Mermaid syntax (graph TD)
   - Export SVG from [Mermaid Live Editor](https://mermaid.live/)
   - Save to `images/` with descriptive name
   - Reference in notebook

### Workflow 2: Creating a Runnable Python Script

**Script Template Structure:**
```python
#!/usr/bin/env python3
"""
Technique Name - Production-Ready Implementation

Description: Brief description of what this script does

Usage:
    python technique_name.py

Requirements:
    - OpenAI API key in .env file
    - Required packages: langchain, openai, faiss-cpu, etc.
"""

from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain.vectorstores import FAISS
# ... other imports
from helper_functions import encode_pdf, answer_question_from_context
from dotenv import load_dotenv
import os

# Load environment variables
load_dotenv()


class TechniqueName:
    """
    Class implementing [Technique Name] RAG technique.

    This technique [brief description of approach and benefits].

    Attributes:
        path (str): Path to the document to process
        chunk_size (int): Size of text chunks
        chunk_overlap (int): Overlap between chunks
        llm: Language model instance
        embeddings: Embedding model instance
        vectorstore: FAISS vector store
        retriever: Document retriever
    """

    def __init__(self, path, chunk_size=1000, chunk_overlap=200):
        """
        Initialize the Technique Name RAG system.

        Args:
            path (str): Path to PDF document
            chunk_size (int): Size of text chunks (default: 1000)
            chunk_overlap (int): Overlap between chunks (default: 200)
        """
        self.path = path
        self.chunk_size = chunk_size
        self.chunk_overlap = chunk_overlap

        # Initialize LLM and embeddings
        self.llm = ChatOpenAI(temperature=0, model_name="gpt-4")
        self.embeddings = OpenAIEmbeddings()

        # Create vector store and retriever
        self._setup_vectorstore()

    def _setup_vectorstore(self):
        """Create and configure the vector store."""
        self.vectorstore = encode_pdf(
            self.path,
            chunk_size=self.chunk_size,
            chunk_overlap=self.chunk_overlap
        )
        self.retriever = self.vectorstore.as_retriever(
            search_kwargs={"k": 5}
        )

    def run(self, query):
        """
        Execute the RAG technique on a query.

        Args:
            query (str): User question

        Returns:
            dict: Answer, context, and metadata
        """
        # Implementation here
        pass


def main():
    """Main execution function."""
    # Example usage
    pdf_path = "data/Understanding_Climate_Change.pdf"

    # Initialize the technique
    rag = TechniqueName(pdf_path)

    # Run a query
    query = "What are the main causes of climate change?"
    result = rag.run(query)

    print(f"Query: {result['question']}")
    print(f"Answer: {result['answer']}")


if __name__ == "__main__":
    main()
```

**Script Conventions:**
- ✅ Use class-based design
- ✅ Include comprehensive docstrings
- ✅ Provide `main()` function with example
- ✅ Import from `helper_functions.py`
- ✅ Use `.env` for API keys
- ✅ Add type hints where helpful
- ✅ Handle errors gracefully

### Workflow 3: Creating Visual Diagrams

1. **Design with Mermaid:**
   ```mermaid
   graph TD
       A[User Query] --> B[Query Processing]
       B --> C[Retrieval]
       C --> D[Reranking]
       D --> E[Generation]
       E --> F[Response]
   ```

2. **Export Process:**
   - Go to [Mermaid Live Editor](https://mermaid.live/)
   - Paste your Mermaid code
   - Click "Actions" → "Export SVG"
   - Save to `images/your-technique-name.svg`

3. **Reference in Notebook:**
   ```markdown
   ![Your Technique Name](../images/your-technique-name.svg)
   ```

### Workflow 4: Testing Changes

**Local Testing:**
```bash
# Run import validation tests
pytest tests/test_imports.py

# Exclude specific notebooks/scripts
pytest tests/ --exclude="notebook.ipynb,script.py"

# Run all tests
pytest tests/
```

**CI/CD Testing:**
- Tests run automatically on PR to main branch
- Uses Python 3.12.6
- Validates all imports in notebooks and scripts

---

## Key Conventions & Standards

### Naming Conventions

**Files:**
- Notebooks: `snake_case.ipynb` (e.g., `simple_rag.ipynb`)
- Scripts: `snake_case.py` (e.g., `simple_rag.py`)
- LlamaIndex variants: `technique_name_with_llamaindex.ipynb`
- Images: `kebab-case.svg` (e.g., `graph-rag.svg`)

**Classes:**
- PascalCase (e.g., `SimpleRAG`, `GraphRAG`, `ContextualCompression`)

**Functions:**
- snake_case (e.g., `encode_pdf`, `answer_question_from_context`)

**Variables:**
- snake_case (e.g., `chunk_size`, `vector_store`, `llm`)

### Code Style

**Imports:**
```python
# Standard library
import os
import sys
from typing import List, Dict, Optional

# Third-party
import numpy as np
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain.vectorstores import FAISS

# Local
from helper_functions import encode_pdf, answer_question_from_context
```

**Docstrings:**
```python
def function_name(param1: str, param2: int = 10) -> Dict:
    """
    Brief description of function.

    More detailed explanation if needed. Explain the approach,
    benefits, and any important considerations.

    Args:
        param1 (str): Description of param1
        param2 (int): Description of param2 (default: 10)

    Returns:
        Dict: Description of return value with structure

    Raises:
        ValueError: When invalid input is provided

    Example:
        >>> result = function_name("test", 5)
        >>> print(result)
        {'key': 'value'}
    """
    pass
```

**Comments:**
```python
# Good: Explain WHY, not WHAT
# Use exponential backoff to handle rate limiting from OpenAI API
await exponential_backoff(attempt)

# Bad: Stating the obvious
# Call the exponential backoff function
await exponential_backoff(attempt)
```

### Configuration Standards

**Environment Variables:**
```python
# Always use .env files for API keys
from dotenv import load_dotenv
load_dotenv()

# Access via os.environ
api_key = os.environ.get("OPENAI_API_KEY")
```

**Common Parameters:**
- `chunk_size`: Default 1000
- `chunk_overlap`: Default 200
- `temperature`: Default 0 (for reproducibility)
- `model_name`: Use `gpt-4` or `gpt-4-turbo-preview`
- `k` (retrieval): Default 5 documents

### Technique Categorization

Use these categories with corresponding emojis:

| Category | Emoji | Description |
|----------|-------|-------------|
| Foundational | 🌱 | Basic RAG concepts and implementations |
| Query Enhancement | 🔍 | Query rewriting, expansion, transformation |
| Context Enrichment | 📚 | Enhancing retrieved context |
| Advanced Retrieval | 🚀 | Sophisticated retrieval methods |
| Iterative Techniques | 🔁 | Multi-round retrieval/refinement |
| Evaluation | 📊 | Metrics and assessment frameworks |
| Explainability | 🔬 | Transparency and interpretability |
| Advanced Architecture | 🏗️ | Complex RAG architectures |
| Special Technique | 🌟 | Unique or comprehensive approaches |

---

## Common Tasks & Patterns

### Pattern 1: Basic RAG Pipeline

```python
from helper_functions import (
    encode_pdf,
    retrieve_context_per_question,
    create_question_answer_from_context_chain,
    answer_question_from_context
)
from langchain_openai import ChatOpenAI

# 1. Encode document
vectorstore = encode_pdf("data/document.pdf")

# 2. Create retriever
retriever = vectorstore.as_retriever(search_kwargs={"k": 5})

# 3. Setup LLM and QA chain
llm = ChatOpenAI(temperature=0, model_name="gpt-4")
qa_chain = create_question_answer_from_context_chain(llm)

# 4. Retrieve and answer
question = "What is the main topic?"
context = retrieve_context_per_question(question, retriever)
result = answer_question_from_context(question, context, qa_chain)

print(result['answer'])
```

### Pattern 2: Custom Embedding Provider

```python
from helper_functions import (
    get_langchain_embedding_provider,
    EmbeddingProvider
)

# OpenAI (default)
embeddings = get_langchain_embedding_provider(
    EmbeddingProvider.OPENAI
)

# Cohere
embeddings = get_langchain_embedding_provider(
    EmbeddingProvider.COHERE
)

# AWS Bedrock
embeddings = get_langchain_embedding_provider(
    EmbeddingProvider.AMAZON_BEDROCK,
    model_id="amazon.titan-embed-text-v2:0"
)
```

### Pattern 3: Fusion Retrieval (Vector + BM25)

```python
from helper_functions import bm25_retrieval
from rank_bm25 import BM25Okapi
import numpy as np

# 1. Vector retrieval
vector_docs = vectorstore.similarity_search(query, k=10)

# 2. BM25 keyword retrieval
tokenized_texts = [doc.page_content.split() for doc in all_docs]
bm25 = BM25Okapi(tokenized_texts)
bm25_docs = bm25_retrieval(bm25, cleaned_texts, query, k=10)

# 3. Combine and rerank
# Use reciprocal rank fusion or other combination method
combined_docs = fuse_results(vector_docs, bm25_docs)
```

### Pattern 4: Error Handling with Exponential Backoff

```python
from helper_functions import retry_with_exponential_backoff
import asyncio

async def call_llm_with_retry():
    async def llm_call():
        return await llm.ainvoke(prompt)

    return await retry_with_exponential_backoff(llm_call, max_retries=5)

# Usage
result = asyncio.run(call_llm_with_retry())
```

### Pattern 5: Structured Output with Pydantic

```python
from langchain_core.pydantic_v1 import BaseModel, Field

class QuestionAnswer(BaseModel):
    """Structured output for question answering."""
    answer: str = Field(description="The answer to the question")
    confidence: float = Field(description="Confidence score 0-1")
    sources: List[str] = Field(description="Source documents used")

# Use with LLM
structured_llm = llm.with_structured_output(QuestionAnswer)
result = structured_llm.invoke(prompt)
print(result.answer)  # Access as attributes
```

---

## Testing Guidelines

### Current Test Coverage

**What's Tested:**
- ✅ Import validation for all notebooks
- ✅ Import validation for all scripts
- ✅ File existence and non-empty checks

**What's NOT Tested:**
- ❌ Functional correctness of techniques
- ❌ Integration between components
- ❌ Performance benchmarks
- ❌ Comparison between techniques

### Writing Import Tests

**Location:** `tests/test_imports.py`

**How It Works:**
1. Reads all notebooks/scripts
2. Extracts import statements via regex
3. Attempts to execute each import
4. Reports failures with file and line number

**Excluding Files from Tests:**
```bash
pytest tests/ --exclude="problematic_notebook.ipynb,script.py"
```

### Test Fixtures (tests/conftest.py)

**Available Fixtures:**
```python
@pytest.fixture
def llm():
    """ChatOpenAI model (gpt-4-turbo-preview)"""

@pytest.fixture
def embeddings():
    """OpenAI embeddings"""

@pytest.fixture
def text_splitter():
    """CharacterTextSplitter (1000/200)"""

@pytest.fixture
def sample_texts():
    """List of sample text strings"""

@pytest.fixture
def vector_store(embeddings, sample_texts):
    """FAISS vector store with sample data"""

@pytest.fixture
def retriever(vector_store):
    """Retriever with k=2"""

@pytest.fixture
def basic_prompt():
    """Basic QA prompt template"""
```

**Using Fixtures in Tests:**
```python
def test_retrieval(retriever):
    """Test that retriever returns documents."""
    docs = retriever.get_relevant_documents("climate change")
    assert len(docs) > 0
    assert all(hasattr(doc, 'page_content') for doc in docs)
```

### Future Testing Roadmap

**Phase 1: Functional Tests**
```python
# tests/test_functional.py
def test_simple_rag_end_to_end():
    """Test complete RAG pipeline."""
    # Setup
    rag = SimpleRAG("data/Understanding_Climate_Change.pdf")

    # Execute
    result = rag.run("What causes climate change?")

    # Assert
    assert 'answer' in result
    assert len(result['answer']) > 0
    assert 'context' in result
```

**Phase 2: Integration Tests**
```python
# tests/test_integration.py
def test_multiple_retrievers():
    """Test combining vector and BM25 retrieval."""
    # Test fusion retrieval integration
    pass
```

**Phase 3: Performance Tests**
```python
# tests/test_performance.py
def test_retrieval_speed():
    """Benchmark retrieval latency."""
    # Measure time for various retrieval methods
    pass
```

---

## Contributing New Techniques

### Pre-Contribution Checklist

Before starting work on a new technique:

- [ ] Check if technique already exists
- [ ] Discuss in Discord community
- [ ] Search academic papers for implementation details
- [ ] Identify similar existing techniques to use as templates
- [ ] Determine technique category
- [ ] Choose appropriate technique number

### Complete Contribution Process

**1. Implementation Phase**

Create three deliverables:
- [ ] Jupyter notebook (`all_rag_techniques/technique_name.ipynb`)
- [ ] Runnable script (`all_rag_techniques_runnable_scripts/technique_name.py`)
- [ ] Visual diagram (`images/technique-name.svg`)

**2. Documentation Phase**

Update documentation:
- [ ] Add to README.md technique table (with proper numbering)
- [ ] Add to README.md technique list (with proper numbering)
- [ ] Update subsequent technique numbers
- [ ] Create detailed technique section with:
  - Overview
  - Implementation details
  - Benefits
  - Use cases

**3. Testing Phase**

- [ ] Test notebook in Google Colab
- [ ] Run script locally
- [ ] Verify imports with pytest
- [ ] Clear all notebook outputs
- [ ] Test with real data from `data/` folder

**4. Code Review Phase**

- [ ] Format code (consider using Black)
- [ ] Add comprehensive docstrings
- [ ] Verify error handling
- [ ] Check for code duplication
- [ ] Ensure helper function usage

**5. Visual Design Phase**

- [ ] Create Mermaid diagram
- [ ] Export high-quality SVG
- [ ] Use consistent color scheme
- [ ] Include clear labels
- [ ] Test image display in notebook

**6. Submission Phase**

- [ ] Fork repository
- [ ] Create feature branch: `feature/technique-name`
- [ ] Commit with clear messages
- [ ] Push to fork
- [ ] Open pull request with:
  - Clear title
  - Detailed description
  - Link to related papers/resources
  - Screenshots of diagram

### Technique Number Assignment

When adding a new technique:

1. **Determine Complexity Level:**
   - Foundational: 1-10
   - Intermediate: 11-20
   - Advanced: 21-30
   - Cutting-edge: 31+

2. **Find Appropriate Position:**
   - Within category, order by complexity
   - Consider dependencies on other techniques

3. **Update ALL Numbers:**
   ```markdown
   OLD:
   | 15 | Advanced Retrieval | Fusion Retrieval | ... |
   | 16 | Advanced Retrieval | Reranking | ... |

   NEW (inserting between 15 and 16):
   | 15 | Advanced Retrieval | Fusion Retrieval | ... |
   | 16 | Advanced Retrieval | Your New Technique | ... |
   | 17 | Advanced Retrieval | Reranking | ... |
   ```

4. **Update in TWO Places:**
   - Technique table (top of README)
   - Technique detailed list (body of README)

---

## Troubleshooting

### Common Issues and Solutions

#### Issue 1: Import Errors in Notebooks

**Symptom:** `ModuleNotFoundError` when running notebook

**Solutions:**
```python
# Solution 1: Install missing package
!pip install package-name

# Solution 2: Check package name spelling
# LangChain packages have specific naming:
# ✅ langchain-openai
# ✅ langchain-community
# ❌ langchain_openai (use dash, not underscore)

# Solution 3: Verify Python environment
import sys
print(sys.executable)
print(sys.path)
```

#### Issue 2: API Rate Limiting

**Symptom:** `RateLimitError` from OpenAI

**Solutions:**
```python
# Solution 1: Use exponential backoff (already in helper_functions.py)
from helper_functions import retry_with_exponential_backoff

async def safe_llm_call():
    return await retry_with_exponential_backoff(
        llm.ainvoke(prompt),
        max_retries=5
    )

# Solution 2: Reduce concurrent requests
# Process sequentially instead of in parallel

# Solution 3: Use different model tier
# Switch to gpt-3.5-turbo if rate limited on gpt-4
llm = ChatOpenAI(model_name="gpt-3.5-turbo")
```

#### Issue 3: Vector Store Memory Issues

**Symptom:** `MemoryError` when creating large vector stores

**Solutions:**
```python
# Solution 1: Reduce chunk size
vectorstore = encode_pdf(path, chunk_size=500, chunk_overlap=50)

# Solution 2: Process in batches
def create_vectorstore_batched(docs, batch_size=100):
    vectorstore = None
    for i in range(0, len(docs), batch_size):
        batch = docs[i:i+batch_size]
        if vectorstore is None:
            vectorstore = FAISS.from_documents(batch, embeddings)
        else:
            vectorstore.add_documents(batch)
    return vectorstore

# Solution 3: Use disk-based storage
# Save and load FAISS index from disk
vectorstore.save_local("index_folder")
vectorstore = FAISS.load_local("index_folder", embeddings)
```

#### Issue 4: Broken Links in README

**Symptom:** 404 errors when clicking notebook links

**Solution:**
```markdown
# ✅ Correct format (use full GitHub URL):
[Notebook](https://github.com/NirDiamant/RAG_Techniques/blob/main/all_rag_techniques/simple_rag.ipynb)

# ✅ Correct Colab format:
[Colab](https://colab.research.google.com/github/NirDiamant/RAG_Techniques/blob/main/all_rag_techniques/simple_rag.ipynb)

# ❌ Incorrect (broken double URL):
[Notebook](https://github.com/.../https://colab.research.google.com/...)
```

#### Issue 5: Notebook Output Bloat

**Symptom:** Notebook file size is very large

**Solution:**
```bash
# Clear all outputs before committing
# In Jupyter: Cell → All Output → Clear

# Or use nbconvert:
jupyter nbconvert --clear-output --inplace notebook.ipynb

# Or programmatically:
python -c "
import nbformat
nb = nbformat.read('notebook.ipynb', as_version=4)
for cell in nb.cells:
    if hasattr(cell, 'outputs'):
        cell.outputs = []
    if hasattr(cell, 'execution_count'):
        cell.execution_count = None
nbformat.write(nb, 'notebook.ipynb')
"
```

---

## AI Assistant Best Practices

### When Working with This Codebase

#### DO ✅

1. **Read Existing Code First**
   - Check `helper_functions.py` for existing utilities
   - Review similar techniques for patterns
   - Study the README and CONTRIBUTING guides

2. **Reuse and Extend**
   - Import from `helper_functions.py`
   - Follow established patterns
   - Extend existing classes where appropriate

3. **Maintain Consistency**
   - Match existing code style
   - Use same naming conventions
   - Follow the established structure

4. **Document Thoroughly**
   - Add comprehensive docstrings
   - Explain complex logic with comments
   - Update README when adding features

5. **Test Before Committing**
   - Run pytest to validate imports
   - Test notebooks in Colab
   - Verify scripts run standalone

6. **Think About Users**
   - Provide clear examples
   - Add helpful error messages
   - Include usage documentation

7. **Respect the License**
   - This is a non-commercial repository
   - Contributions should align with educational goals

#### DON'T ❌

1. **Don't Duplicate Code**
   - Check `helper_functions.py` first
   - Refactor common code into utilities
   - Don't copy-paste between techniques

2. **Don't Break Existing Code**
   - Test imports after changes
   - Maintain backward compatibility
   - Update dependencies carefully

3. **Don't Commit Outputs**
   - Clear notebook outputs
   - Remove API keys or secrets
   - Clean up temporary files

4. **Don't Skip Documentation**
   - Every function needs docstrings
   - Update README for new techniques
   - Explain complex algorithms

5. **Don't Hardcode Paths**
   - Use relative paths
   - Make paths configurable
   - Support different environments

6. **Don't Ignore Conventions**
   - Follow naming standards
   - Use established patterns
   - Respect the file structure

### Code Review Checklist for AI Assistants

When reviewing or generating code, check:

**Structure:**
- [ ] Files in correct directories
- [ ] Naming follows conventions
- [ ] Imports organized properly
- [ ] Class/function structure matches patterns

**Documentation:**
- [ ] Comprehensive docstrings
- [ ] README updated
- [ ] Inline comments for complex logic
- [ ] Examples provided

**Code Quality:**
- [ ] No code duplication
- [ ] Helper functions used
- [ ] Error handling present
- [ ] Type hints where helpful

**Testing:**
- [ ] Imports validate
- [ ] Examples run successfully
- [ ] No hardcoded values
- [ ] Works with sample data

**Visual:**
- [ ] Diagram created (if applicable)
- [ ] SVG exported properly
- [ ] Image displays correctly
- [ ] Clear and informative

### Generating New Techniques

**Step-by-Step AI Assistant Process:**

1. **Research Phase:**
   ```
   Query: "Research [technique name] RAG approach"
   - Find academic papers
   - Identify key components
   - Understand benefits/limitations
   ```

2. **Design Phase:**
   ```
   - Create Mermaid diagram
   - Plan implementation steps
   - Identify required dependencies
   - Design class structure
   ```

3. **Implementation Phase:**
   ```python
   # Start with template
   # Use helper functions
   # Add technique-specific logic
   # Include error handling
   ```

4. **Documentation Phase:**
   ```markdown
   # Write comprehensive docstrings
   # Create usage examples
   # Explain algorithm
   # Add to README
   ```

5. **Testing Phase:**
   ```bash
   # Test locally
   # Verify in Colab
   # Run pytest
   # Check with real data
   ```

6. **Refinement Phase:**
   ```
   - Optimize performance
   - Improve error messages
   - Enhance documentation
   - Gather feedback
   ```

### Recommended Prompts for AI Assistants

**When Asked to Add a Technique:**
```
I'll help you add [technique name] to the RAG_Techniques repository.

Let me start by:
1. Checking if similar techniques exist
2. Reviewing the CLAUDE.md and CONTRIBUTING.md guidelines
3. Examining helper_functions.py for reusable utilities
4. Planning the implementation structure

[Proceed with structured approach]
```

**When Asked to Fix a Bug:**
```
I'll help fix this issue. Let me:
1. Identify the root cause
2. Check if similar issues exist in other techniques
3. Verify the fix doesn't break existing functionality
4. Test with the provided data files

[Implement fix following conventions]
```

**When Asked to Improve Documentation:**
```
I'll enhance the documentation. Let me:
1. Review existing documentation style
2. Identify gaps or unclear sections
3. Add examples where helpful
4. Ensure consistency with other techniques

[Update documentation following standards]
```

---

## Quick Reference

### File Locations

| Type | Location | Purpose |
|------|----------|---------|
| Jupyter Notebooks | `all_rag_techniques/*.ipynb` | Interactive tutorials |
| Python Scripts | `all_rag_techniques_runnable_scripts/*.py` | Production code |
| Utilities | `helper_functions.py` | Shared functions |
| Test Data | `data/*` | Sample files for testing |
| Diagrams | `images/*.svg` | Visual explanations |
| Tests | `tests/*.py` | Test suite |
| Evaluation | `evaluation/*` | Metrics and frameworks |

### Key Commands

```bash
# Run tests
pytest tests/

# Run specific test
pytest tests/test_imports.py

# Exclude files from testing
pytest tests/ --exclude="file1.ipynb,file2.py"

# Clear notebook outputs
jupyter nbconvert --clear-output --inplace notebook.ipynb

# Start Jupyter
jupyter notebook

# Install dependencies
pip install -r requirements.txt  # (if exists)
pip install langchain langchain-openai faiss-cpu openai python-dotenv
```

### Important Links

- **Repository:** https://github.com/NirDiamant/RAG_Techniques
- **Discord:** https://discord.gg/cA6Aa4uyDX
- **Newsletter:** https://diamantai.substack.com/
- **Mermaid Editor:** https://mermaid.live/
- **Colab:** https://colab.research.google.com/

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2025-11-17 | Initial CLAUDE.md creation |

---

## Contributing to This Guide

This guide should evolve with the repository. When updating:

1. Maintain the structure and formatting
2. Add new patterns as they emerge
3. Update examples to reflect best practices
4. Keep links current
5. Version significant changes

**Last Updated:** November 17, 2025
**Next Review:** December 17, 2025

---

*This guide was created to help AI assistants effectively contribute to the RAG_Techniques repository. For questions or suggestions, reach out via Discord or GitHub Issues.*
