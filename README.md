# Docling PDF Processor

Convert PDF documents to structured Markdown for GraphRAG pipelines, with:
- **Table extraction** (inline Markdown + JSON export)
- **Image extraction** with automatic classification and VLM-generated descriptions
- **Proper document structure** preserved for chunking by headings, paragraphs, lists
- **Cross-reference linking** (Figure X.Y references become clickable links)

## Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/docling-processor.git
cd docling-processor

# Install with pip
pip install -e .

# Or install with Gemini VLM support (recommended)
pip install -e ".[gemini]"

# Or install all VLM providers
pip install -e ".[all-vlm]"
```

### Dependencies

- **docling** >= 2.0.0 (document parsing)
- **Pillow** >= 10.0.0 (image processing)
- **google-generativeai** (optional, for Gemini VLM)
- **openai** (optional, for GPT-4o VLM)
- **anthropic** (optional, for Claude VLM)

## Quick Start

### Process a Single PDF

```python
from docling_processor import DoclingProcessor, ProcessorConfig

# Create config (with Gemini for image descriptions)
config = ProcessorConfig.for_mobility_books(
    output_dir="./output",
    api_key="your-gemini-api-key"  # Or set GEMINI_API_KEY env var
)

# Process document
processor = DoclingProcessor(config)
result = processor.process_document("my_book.pdf")

print(f"Processed: {result.markdown_file}")
print(f"Images: {result.images_extracted}")
print(f"Tables: {result.tables_extracted}")
```

### Process Multiple Books (Batch)

```python
from docling_processor import process_books

# Simple one-liner for a directory of PDFs
result = process_books(
    input_path="./books/",
    output_dir="./output",
    api_key="your-gemini-api-key",
    domain="mobility and rehabilitation"
)

print(f"Processed {result.successful}/{result.total_documents} documents")
```

### Process Without VLM (Faster, No API Costs)

```python
from docling_processor import DoclingProcessor, ProcessorConfig

# Minimal config without VLM - uses placeholder descriptions
config = ProcessorConfig.minimal(output_dir="./output")
processor = DoclingProcessor(config)
result = processor.process_document("my_book.pdf")
```

## Output Structure

For each processed book, the following structure is created:

```
output/
└── my_book/
    ├── my_book.md              # Main Markdown file
    ├── processing_result.json  # Processing metadata
    ├── images/
    │   ├── my_book_fig_001.png
    │   ├── my_book_fig_002.png
    │   └── images_metadata.json
    └── tables/
        ├── my_book_tab_001.json
        ├── my_book_tab_002.json
        └── tables_metadata.json
```

### Markdown Output Example

```markdown
# Rehabilitation Fundamentals

*Book ID: rehab_fundamentals*
*Processed: 2024-12-07T10:30:00*

---

## Chapter 1: Knee Anatomy

The anterior cruciate ligament (ACL) is a key stabilizer of the knee joint...

### ACL Injury Mechanisms

Common mechanisms of ACL injury include:

- Sudden deceleration combined with direction change
- Landing from a jump with poor mechanics
- Direct contact to the knee

**Table: my_book_tab_001** - Common ACL Injury Mechanisms

| Mechanism | Frequency | Risk Factors |
| --- | --- | --- |
| Non-contact pivot | 70% | Female sex, fatigue |
| Landing | 20% | Poor hip control |
| Contact | 10% | Team sports |

*[Table data: tables/my_book_tab_001.json]*

> **[Figure 1.1: ACL Anatomy](./images/my_book_fig_001.png)**
> *Anatomical diagram showing the anterior cruciate ligament connecting the femur to the tibia, with key structures labeled including the PCL, menisci, and collateral ligaments.*
> 
> `[diagram]` | Page 12 | [my_book_fig_001](./images/my_book_fig_001.png)

The [Figure 1.1](./images/my_book_fig_001.png) shows the relationship...
```

### Image Metadata JSON

```json
{
  "images_count": 45,
  "images": [
    {
      "image_id": "my_book_fig_001",
      "book_id": "my_book",
      "file_path": "images/my_book_fig_001.png",
      "page": 12,
      "caption": "Figure 1.1: ACL Anatomy",
      "image_type": "diagram",
      "description": "TYPE: diagram\nDESCRIPTION: Anatomical diagram showing...",
      "bounding_box": {"x": 100, "y": 200, "width": 400, "height": 300},
      "surrounding_text_before": "The ACL is crucial for...",
      "surrounding_text_after": "As shown in the figure...",
      "width_px": 800,
      "height_px": 600,
      "file_size_bytes": 125000,
      "format": "png"
    }
  ]
}
```

### Table JSON Export

```json
{
  "metadata": {
    "table_id": "my_book_tab_001",
    "book_id": "my_book",
    "file_path": "tables/my_book_tab_001.json",
    "page": 15,
    "title": "Common ACL Injury Mechanisms",
    "headers": ["Mechanism", "Frequency", "Risk Factors"],
    "num_rows": 3,
    "num_cols": 3
  },
  "headers": ["Mechanism", "Frequency", "Risk Factors"],
  "rows": [
    ["Non-contact pivot", "70%", "Female sex, fatigue"],
    ["Landing", "20%", "Poor hip control"],
    ["Contact", "10%", "Team sports"]
  ],
  "markdown": "| Mechanism | Frequency | Risk Factors |..."
}
```

## Configuration Options

### Full Configuration Example

```python
from docling_processor import (
    ProcessorConfig,
    VLMConfig,
    DoclingConfig,
    OutputConfig
)

config = ProcessorConfig(
    # VLM settings for image descriptions
    vlm=VLMConfig(
        provider="gemini",  # "gemini", "openai", "anthropic", "none"
        model_name="gemini-2.0-flash-exp",
        api_key=None,  # Uses GEMINI_API_KEY env var
        max_tokens=600,
        temperature=0.3,
        include_context=True,  # Include surrounding text in prompts
        context_chars=500,
    ),
    
    # Docling parsing settings
    docling=DoclingConfig(
        do_ocr=True,  # Enable OCR for scanned pages
        do_table_structure=True,  # Enable table structure recognition
        ocr_languages=["en"],
        use_gpu=True,
    ),
    
    # Output settings
    output=OutputConfig(
        output_dir="./output",
        image_format="png",  # "png" or "jpg"
        image_quality=95,  # For JPEG
        max_image_dimension=2048,  # Resize large images
        surrounding_text_chars=300,  # Context captured for each element
        generate_table_summaries=True,
    ),
    
    # Domain context for better VLM descriptions
    domain_context="mobility, rehabilitation, physical therapy",
    
    # Custom prompt template (optional)
    image_prompt_template=None,  # Uses default if None
    
    # Processing options
    verbose=True,
    continue_on_error=True,
)
```

### VLM Providers

```python
# Gemini (recommended - best cost/quality ratio)
config = ProcessorConfig(
    vlm=VLMConfig(
        provider="gemini",
        model_name="gemini-2.0-flash-exp",
        api_key="your-key"  # or GEMINI_API_KEY env var
    )
)

# OpenAI GPT-4o
config = ProcessorConfig(
    vlm=VLMConfig(
        provider="openai",
        model_name="gpt-4o",
        api_key="your-key"  # or OPENAI_API_KEY env var
    )
)

# Anthropic Claude
config = ProcessorConfig(
    vlm=VLMConfig(
        provider="anthropic",
        model_name="claude-sonnet-4-20250514",
        api_key="your-key"  # or ANTHROPIC_API_KEY env var
    )
)

# No VLM (placeholder descriptions)
config = ProcessorConfig(
    vlm=VLMConfig(provider="none")
)
```

## Loading Output for GraphRAG

The Markdown output is designed for easy chunking by document structure:

```python
from pathlib import Path
import json

def load_processed_book(book_dir: Path):
    """Load a processed book for GraphRAG indexing."""
    book_dir = Path(book_dir)
    
    # Load markdown
    md_files = list(book_dir.glob("*.md"))
    markdown_content = md_files[0].read_text() if md_files else ""
    
    # Load image metadata
    images_meta_path = book_dir / "images" / "images_metadata.json"
    images = []
    if images_meta_path.exists():
        with open(images_meta_path) as f:
            images = json.load(f)["images"]
    
    # Load table metadata
    tables_meta_path = book_dir / "tables" / "tables_metadata.json"
    tables = []
    if tables_meta_path.exists():
        with open(tables_meta_path) as f:
            tables = json.load(f)["tables"]
    
    return {
        "markdown": markdown_content,
        "images": images,
        "tables": tables
    }


# Example: Chunk by headings for LlamaIndex
from llama_index.core.node_parser import MarkdownNodeParser

book_data = load_processed_book("./output/my_book")
parser = MarkdownNodeParser()
nodes = parser.get_nodes_from_documents([
    Document(text=book_data["markdown"])
])

# Each node corresponds to a heading section
for node in nodes:
    print(f"Section: {node.metadata.get('header_path')}")
    print(f"Content: {node.text[:200]}...")
```

### Creating Multimodal Embeddings

```python
from docling_processor import ImageMetadata
import json

def create_multimodal_index(book_dir: Path):
    """Create embeddings for text and images."""
    
    # Load image metadata
    with open(book_dir / "images" / "images_metadata.json") as f:
        images_data = json.load(f)["images"]
    
    for img in images_data:
        # Text embedding from description
        text_embedding = embed_text(img["description"])
        
        # Image embedding (CLIP or similar)
        img_path = book_dir / img["file_path"]
        image_embedding = embed_image(img_path)
        
        # Store both embeddings with metadata
        store_in_vector_db({
            "id": img["image_id"],
            "book_id": img["book_id"],
            "type": "image",
            "text_embedding": text_embedding,
            "image_embedding": image_embedding,
            "metadata": {
                "page": img["page"],
                "caption": img["caption"],
                "image_type": img["image_type"],
                "file_path": str(img_path)
            }
        })
```

## Cost Estimation

For a typical mobility/rehabilitation book (300 pages, ~50 images):

| Component | Cost |
|-----------|------|
| Docling processing | $0 (local) |
| Gemini Flash (50 images) | ~$0.05 |
| **Total per book** | **~$0.05** |

For 30 books: **~$1.50** total VLM cost

## Troubleshooting

### Docling Installation Issues

```bash
# If you have issues with Docling, try:
pip install docling --no-cache-dir

# Or with specific version:
pip install docling==2.5.0
```

### GPU Acceleration

```python
# Check if GPU is available
import torch
print(f"CUDA available: {torch.cuda.is_available()}")

# Docling will automatically use GPU if available
config = ProcessorConfig(
    docling=DoclingConfig(use_gpu=True)
)
```

### Memory Issues with Large PDFs

```python
# For very large PDFs, process in batches
config = ProcessorConfig(
    docling=DoclingConfig(
        num_workers=2  # Reduce parallelism
    ),
    output=OutputConfig(
        max_image_dimension=1024  # Smaller images
    )
)
```

## License

MIT License - see LICENSE file for details.
