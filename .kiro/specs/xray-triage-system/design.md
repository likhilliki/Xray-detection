# Design Document: AI-Assisted X-Ray Triage & Interpretation Support System

## Overview

The AI-Assisted X-Ray Triage & Interpretation Support System is a web-based application that provides healthcare professionals with AI-powered visual analysis of X-ray images. The system uses a pre-trained YOLO (You Only Look Once) object detection model to identify regions of interest in radiographic images, supporting clinical triage and workflow efficiency.

The system architecture follows a client-server model with a Python backend for AI inference and a web-based frontend for user interaction. All processing occurs in-session with no data persistence, ensuring privacy and simplicity. The design emphasizes responsible AI principles, with clear disclaimers and limitations prominently displayed.

**Key Design Principles:**
- **Responsible AI**: Never provide diagnosis or treatment; frame all outputs as visual findings requiring clinical review
- **Transparency**: Provide explainable results with confidence scores and bounding box coordinates
- **Clinical Appropriateness**: Professional medical UI design suitable for healthcare environments
- **Privacy-First**: No data storage, session-only processing
- **Efficiency**: Fast inference with optimized image handling

## Architecture

### System Architecture Diagram

```mermaid
graph TB
    subgraph "Frontend (Web Browser)"
        UI[User Interface]
        Upload[Upload Component]
        Display[Results Display]
        Findings[Findings Panel]
    end
    
    subgraph "Backend (Python Server)"
        API[REST API Layer]
        ImageProc[Image Processor]
        ModelMgr[Model Manager]
        YOLO[YOLO Model]
        Priority[Priority Calculator]
    end
    
    UI --> Upload
    Upload -->|HTTP POST| API
    API --> ImageProc
    ImageProc --> ModelMgr
    ModelMgr --> YOLO
    YOLO -->|Detections| ModelMgr
    ModelMgr --> Priority
    Priority -->|Results| API
    API -->|JSON Response| Display
    Display --> Findings
```

### Component Overview

**Frontend Components:**
- **Upload Component**: Handles drag-and-drop file upload, validation, and progress display
- **Results Display**: Shows original and annotated X-ray images side-by-side with toggle controls
- **Findings Panel**: Lists detected findings with confidence bars and priority indicators
- **Disclaimer Panel**: Displays limitations and responsible AI messaging

**Backend Components:**
- **REST API Layer**: Exposes endpoints for image upload and inference requests
- **Image Processor**: Handles image validation, preprocessing, and annotation rendering
- **Model Manager**: Loads YOLO model at startup and manages inference execution
- **Priority Calculator**: Computes triage priority based on findings and confidence scores

### Technology Stack

**Backend:**
- Python 3.9+
- PyTorch (for YOLO model inference)
- Ultralytics YOLO library (for model loading and inference)
- Flask or FastAPI (REST API framework)
- Pillow (image processing)
- NumPy (numerical operations)

**Frontend:**
- HTML5/CSS3/JavaScript
- Modern framework (React, Vue, or vanilla JS with modular structure)
- Responsive CSS framework (Tailwind CSS or custom medical theme)
- Canvas API or SVG for bounding box overlays

**Deployment:**
- Docker containerization
- Environment-based configuration
- Health check endpoints for monitoring

## Components and Interfaces

### Backend Components

#### 1. Model Manager

**Responsibility**: Load and manage the YOLO model, execute inference on images.

**Interface:**
```python
class ModelManager:
    def __init__(self, model_path: str):
        """Initialize and load YOLO model from file path."""
        pass
    
    def predict(self, image: np.ndarray) -> List[Detection]:
        """
        Run inference on preprocessed image.
        
        Args:
            image: Preprocessed image as numpy array
            
        Returns:
            List of Detection objects with bounding boxes, labels, and confidence scores
        """
        pass
    
    def is_loaded(self) -> bool:
        """Check if model is successfully loaded."""
        pass
```

**Detection Data Structure:**
```python
@dataclass
class Detection:
    label: str              # Detection class label
    confidence: float       # Confidence score (0.0 to 1.0)
    bbox: BoundingBox      # Bounding box coordinates
    
@dataclass
class BoundingBox:
    x_min: int             # Top-left x coordinate
    y_min: int             # Top-left y coordinate
    x_max: int             # Bottom-right x coordinate
    y_max: int             # Bottom-right y coordinate
```

#### 2. Image Processor

**Responsibility**: Validate, preprocess, and annotate X-ray images.

**Interface:**
```python
class ImageProcessor:
    def validate_image(self, file_data: bytes, filename: str) -> bool:
        """
        Validate uploaded file is a supported image format.
        
        Args:
            file_data: Raw file bytes
            filename: Original filename
            
        Returns:
            True if valid, False otherwise
        """
        pass
    
    def preprocess(self, image_data: bytes) -> np.ndarray:
        """
        Preprocess image for YOLO inference.
        
        Args:
            image_data: Raw image bytes
            
        Returns:
            Preprocessed image as numpy array
        """
        pass
    
    def annotate_image(self, image: np.ndarray, detections: List[Detection]) -> bytes:
        """
        Draw bounding boxes and labels on image.
        
        Args:
            image: Original image as numpy array
            detections: List of detections to visualize
            
        Returns:
            Annotated image as PNG bytes
        """
        pass
    
    def encode_image_base64(self, image_data: bytes) -> str:
        """Encode image bytes to base64 for JSON transmission."""
        pass
```

#### 3. Priority Calculator

**Responsibility**: Calculate triage priority based on detection results.

**Interface:**
```python
class PriorityCalculator:
    def calculate_priority(self, detections: List[Detection]) -> PriorityLevel:
        """
        Calculate case priority based on findings.
        
        Args:
            detections: List of detections from inference
            
        Returns:
            PriorityLevel enum value
        """
        pass

@dataclass
class PriorityLevel:
    level: str              # "Low Priority", "Medium Priority", "Needs Urgent Review"
    reasoning: str          # Brief explanation of priority assignment
```

**Priority Logic:**
- **Low Priority**: 0 detections OR all detections have confidence < 0.5
- **Medium Priority**: 1-2 detections with confidence >= 0.5
- **Needs Urgent Review**: 3+ detections with confidence >= 0.5 OR any detection with confidence >= 0.85

#### 4. REST API Layer

**Responsibility**: Expose HTTP endpoints for frontend communication.

**Endpoints:**

```
POST /api/analyze
Content-Type: multipart/form-data

Request Body:
- image: File (PNG, JPG, JPEG)

Response (200 OK):
{
  "success": true,
  "original_image": "base64_encoded_string",
  "annotated_image": "base64_encoded_string",
  "detections": [
    {
      "label": "Foreign Body",
      "confidence": 0.87,
      "bbox": {
        "x_min": 120,
        "y_min": 340,
        "x_max": 180,
        "y_max": 400
      }
    }
  ],
  "priority": {
    "level": "Needs Urgent Review",
    "reasoning": "3 findings detected with high confidence"
  }
}

Response (400 Bad Request):
{
  "success": false,
  "error": "Invalid file format. Supported formats: PNG, JPG, JPEG"
}

Response (500 Internal Server Error):
{
  "success": false,
  "error": "Model inference failed"
}
```

```
GET /api/health

Response (200 OK):
{
  "status": "healthy",
  "model_loaded": true,
  "version": "1.0.0"
}
```

### Frontend Components

#### 1. Upload Component

**Responsibility**: Handle file selection and upload to backend.

**Features:**
- Drag-and-drop zone with visual feedback
- File format validation (client-side)
- Upload progress indicator
- Error message display

**State:**
```javascript
{
  selectedFile: File | null,
  uploading: boolean,
  uploadProgress: number,
  error: string | null
}
```

#### 2. Results Display Component

**Responsibility**: Display original and annotated X-ray images.

**Features:**
- Side-by-side image display
- Bounding box toggle control
- Zoom and pan controls
- Synchronized image scaling

**State:**
```javascript
{
  originalImage: string,      // base64 encoded
  annotatedImage: string,      // base64 encoded
  showBoundingBoxes: boolean,
  zoomLevel: number
}
```

#### 3. Findings Panel Component

**Responsibility**: Display detection results and priority indicator.

**Features:**
- List of findings with labels and confidence bars
- Priority badge with color coding
- Expandable details for each finding
- Coordinate display

**State:**
```javascript
{
  detections: Array<{
    label: string,
    confidence: number,
    bbox: {x_min, y_min, x_max, y_max}
  }>,
  priority: {
    level: string,
    reasoning: string
  }
}
```

#### 4. Disclaimer Panel Component

**Responsibility**: Display responsible AI messaging and limitations.

**Features:**
- Prominent disclaimer text
- Collapsible detailed limitations
- Training data notice
- Clinical review emphasis

**Content (Static):**
- "AI-Assisted Visual Findings – For Clinical Review Only"
- Model training data source
- Performance variability notice
- Not diagnostic disclaimer
- Clinician review requirement

## Data Models

### Detection Result

The core data structure representing a single detection from the YOLO model:

```python
@dataclass
class Detection:
    label: str              # Human-readable class label
    confidence: float       # Confidence score (0.0 to 1.0)
    bbox: BoundingBox      # Bounding box coordinates
    
    def to_dict(self) -> dict:
        """Convert to JSON-serializable dictionary."""
        return {
            "label": self.label,
            "confidence": round(self.confidence, 3),
            "bbox": {
                "x_min": self.bbox.x_min,
                "y_min": self.bbox.y_min,
                "x_max": self.bbox.x_max,
                "y_max": self.bbox.y_max
            }
        }
```

### Analysis Response

The complete response structure returned by the API:

```python
@dataclass
class AnalysisResponse:
    success: bool
    original_image: str          # base64 encoded
    annotated_image: str         # base64 encoded
    detections: List[Detection]
    priority: PriorityLevel
    error: Optional[str] = None
    
    def to_dict(self) -> dict:
        """Convert to JSON-serializable dictionary."""
        return {
            "success": self.success,
            "original_image": self.original_image,
            "annotated_image": self.annotated_image,
            "detections": [d.to_dict() for d in self.detections],
            "priority": {
                "level": self.priority.level,
                "reasoning": self.priority.reasoning
            },
            "error": self.error
        }
```

### Configuration

System configuration loaded from environment variables or config file:

```python
@dataclass
class Config:
    model_path: str                    # Path to YOLO .pt model file
    max_upload_size_mb: int = 10      # Maximum upload file size
    confidence_threshold: float = 0.25 # Minimum confidence for detections
    host: str = "0.0.0.0"
    port: int = 5000
    debug: bool = False
```

## Image Processing Pipeline

### Upload to Results Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant API
    participant ImageProc
    participant ModelMgr
    participant PriorityCalc
    
    User->>Frontend: Upload X-ray image
    Frontend->>Frontend: Validate file format
    Frontend->>API: POST /api/analyze
    API->>ImageProc: validate_image()
    ImageProc-->>API: validation result
    
    alt Invalid Image
        API-->>Frontend: 400 Bad Request
        Frontend-->>User: Show error message
    else Valid Image
        API->>ImageProc: preprocess()
        ImageProc-->>API: preprocessed image
        API->>ModelMgr: predict()
        ModelMgr->>ModelMgr: Run YOLO inference
        ModelMgr-->>API: List[Detection]
        API->>PriorityCalc: calculate_priority()
        PriorityCalc-->>API: PriorityLevel
        API->>ImageProc: annotate_image()
        ImageProc-->>API: annotated image
        API->>ImageProc: encode_image_base64()
        ImageProc-->>API: base64 strings
        API-->>Frontend: AnalysisResponse JSON
        Frontend-->>User: Display results
    end
```

### Image Preprocessing Steps

1. **Validation**: Check file format (PNG, JPG, JPEG) and file size
2. **Loading**: Load image using Pillow
3. **Grayscale Handling**: Preserve grayscale images, convert RGB if needed
4. **Resizing**: Resize to YOLO model input size (typically 640x640) while maintaining aspect ratio
5. **Normalization**: Normalize pixel values to [0, 1] range
6. **Tensor Conversion**: Convert to PyTorch tensor format

### Image Annotation Steps

1. **Load Original**: Load original image (not resized version)
2. **Scale Coordinates**: Scale bounding box coordinates from model input size to original image size
3. **Draw Boxes**: Draw rectangles with medical-appropriate colors (e.g., red for high confidence, yellow for medium)
4. **Add Labels**: Add text labels with confidence percentages
5. **Encode**: Encode annotated image to PNG format
6. **Base64**: Convert to base64 for JSON transmission

## UI Design Specifications

### Color Palette

**Primary Colors:**
- Background: `#F8F9FA` (Light gray-white)
- Card Background: `#FFFFFF` (Pure white)
- Primary Accent: `#4A90E2` (Soft medical blue)
- Text Primary: `#2C3E50` (Dark gray-blue)
- Text Secondary: `#7F8C8D` (Medium gray)

**Status Colors:**
- Low Priority: `#27AE60` (Green)
- Medium Priority: `#F39C12` (Orange)
- Urgent Priority: `#E74C3C` (Red)
- Success: `#2ECC71` (Bright green)
- Error: `#E74C3C` (Red)

**Bounding Box Colors:**
- High Confidence (>0.7): `#E74C3C` (Red)
- Medium Confidence (0.5-0.7): `#F39C12` (Orange)
- Low Confidence (<0.5): `#F1C40F` (Yellow)

### Typography

- **Headings**: Sans-serif, 24-32px, weight 600
- **Body Text**: Sans-serif, 14-16px, weight 400
- **Labels**: Sans-serif, 12-14px, weight 500
- **Monospace** (coordinates): Monospace, 12px

### Layout Structure

```
┌─────────────────────────────────────────────────────────┐
│  Header: AI-Assisted Radiology Support System           │
│  Subtitle: For Clinical Review Only                     │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  Upload Section (Card)                                   │
│  ┌───────────────────────────────────────────────────┐  │
│  │  Drag & Drop Zone                                 │  │
│  │  or Click to Browse                               │  │
│  │  Supported: PNG, JPG, JPEG                        │  │
│  └───────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘

┌──────────────────────────┬──────────────────────────────┐
│  Original X-Ray (Card)   │  Annotated X-Ray (Card)      │
│                          │  [Toggle Boxes: ON/OFF]      │
│  [Image Display]         │  [Image Display]             │
│                          │                              │
└──────────────────────────┴──────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  Findings Summary (Card)                                 │
│  Priority: [BADGE: Needs Urgent Review]                 │
│                                                          │
│  Finding 1: Foreign Body                                 │
│  Confidence: ████████░░ 87.3%                           │
│  Location: (120, 340) to (180, 400)                     │
│                                                          │
│  Finding 2: Abnormal Region                             │
│  Confidence: ██████░░░░ 65.2%                           │
│  Location: (250, 180) to (310, 240)                     │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  Limitations & Disclaimer (Card)                         │
│  ⚠ This system provides AI-assisted visual findings     │
│  for clinical review only. It does not provide          │
│  diagnostic conclusions or treatment recommendations.    │
│  [Expand for full details]                              │
└─────────────────────────────────────────────────────────┘
```

### Responsive Behavior

- **Desktop (>1024px)**: Side-by-side image display, full findings panel
- **Tablet (768-1024px)**: Stacked images, condensed findings panel
- **Mobile (<768px)**: Single column layout, collapsible sections

