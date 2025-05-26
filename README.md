# Data Analysis Dashboard with AutoGen and Gemini

![Dashboard Screenshot](output_index_page.jpeg)

A Flask-based web application that provides automated data analysis using AutoGen agents and Gemini AI, with customizable visualizations.

## About the Application

This **Data Analysis Dashboard** is an intelligent web application that combines the power of AutoGen's multi-agent systems with Google's Gemini AI to deliver automated data analysis and visualization capabilities. Designed to make data analysis accessible, it enables users to upload CSV files, perform automated analysis, and visualize results without requiring programming expertise.

### Core Components
- **AutoGen Agent System**:
  - **Data Fetcher Agent**: Handles data retrieval and validation.
  - **Data Analyst Agent**: Performs statistical analysis and generates insights.
  - **Round-Robin Group Chat**: Coordinates agent collaboration for comprehensive analysis.
- **Gemini AI Integration**:
  - Provides natural language understanding for data interpretation.
  - Enhances analysis with AI-powered insights.
  - Supports intelligent error handling and data validation.
- **Visualization Engine**:
  - Supports multiple chart types (Histogram, Bar, Line, Box, Scatter).
  - Automatically detects numeric columns for visualization.
  - Ensures thread-safe visualization generation.

### Technical Architecture
The application follows a modern asynchronous Flask architecture:

```mermaid
graph TD
    A[User Browser] -->|Upload CSV| B[Flask Application]
    B --> C[AutoGen Agent System]
    C --> D[Data Processing]
    D --> E[Gemini AI Analysis]
    E --> F[Visualization Generation]
    F --> G[Results Presentation]
```

### Key Features
- **Smart CSV Handling**:
  - Automatic validation of CSV structure.
  - Detection of data types and anomalies.
  - Handling of missing values and outliers.
- **Dynamic Visualization**:
  - User-selectable chart types (Histogram, Bar, Line, Box, Scatter).
  - Responsive image generation.
  - Automatic scaling for different data ranges.
- **AI-Powered Analysis**:
  - Natural language summary generation.
  - Intelligent error detection.
  - Context-aware data interpretation.

### Use Cases
This application is ideal for:
- Business analysts needing quick data insights.
- Researchers exploring new datasets.
- Students learning data analysis concepts.
- Developers prototyping data visualization solutions.

### Performance Characteristics
- Handles files up to 16MB (configurable).
- Processes typical datasets in 2-5 seconds.
- Generates visualizations without blocking the web interface.
- Performs clean, automatic cleanup of temporary files.

### Security Considerations
- Secure file upload handling.
- Environment-based API key management.
- Temporary file sanitization.
- Input validation for all user-provided data.

## Features
- 📊 Upload CSV files for automated analysis.
- 🔍 Multiple chart types (Histogram, Bar, Line, Box, Scatter).
- 🤖 AI-powered analysis with AutoGen agents and Gemini AI.
- 🎨 Clean, modern user interface.
- ⚡ Asynchronous processing for better performance.

## Screenshots
![Analysis Results](output_page_ss.jpeg)

## Prerequisites
- Python 3.8 or higher.
- Gemini API key.
- Basic understanding of data analysis concepts.

## Installation
1. Clone the repository:
   ```bash
   git clone [https://github.com/Shaliinii28/Data-Analyzer-using-AI-agents.git]
   cd data-analysis-dashboard
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Create a `.env` file and add your Gemini API key:
   ```env
   GEMINI_API_KEY=your_api_key_here
   ```

## Usage
1. Run the application:
   ```bash
   python app.py
   ```
2. Open your browser and navigate to:
   ```
   http://localhost:5000
   ```
3. Upload a CSV file and select your preferred chart type.
4. View the analysis results and visualization.

## Project Structure
```
data-analysis-dashboard/
├── app.py                # Main application file
├── requirements.txt      # Python dependencies
├── .env                  # Environment variables
├── uploads/              # Temporary file storage
├── static/               # Generated visualizations
├── templates/            # HTML templates
│   ├── index.html        # Main upload page
│   └── results.html      # Results display page
└── README.md             # This file
```

## Customization
### Chart Types
Modify the available chart types by editing the `generate_visualization` function in `app.py`.

### Styling
Customize the appearance by modifying the CSS in the HTML templates:
- `templates/index.html`
- `templates/results.html`

## Troubleshooting
- **"ModuleNotFoundError: No module named 'pandas'"**:
  - Ensure you've activated your virtual environment and installed all requirements.
- **Matplotlib GUI warnings**:
  - These are normal in a web server context and can be ignored.
- **Analysis errors**:
  - Check that your CSV file is properly formatted.
  - Ensure numeric columns exist for visualization.

## Future Enhancements
- Add support for Excel files.
- Implement user authentication.
- Add more advanced chart types.
- Enable multi-file analysis.

