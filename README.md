# ICF Compliance Checker

**AI-Powered Informed Consent Form Compliance Analysis**

An intelligent web application that analyzes clinical trial Informed Consent Forms (ICFs) against FDA 21 CFR 50.25 requirements using advanced AI technology.


Upload a PDF consent form and get instant AI-powered compliance analysis!

Features

- 📄 **PDF Upload & Processing** - Drag-and-drop interface with automatic text extraction
- 🤖 **AI-Powered Analysis** - Uses Amazon Bedrock (Claude) for intelligent compliance checking
- 📊 **Detailed Scoring** - Comprehensive compliance scores and color-coded status indicators
- 🎯 **Specific Recommendations** - Actionable feedback for improving compliance
- ☁️ **Cloud-Native** - Fully deployed on AWS with auto-scaling infrastructure
- 📱 **Responsive Design** - Beautiful, professional interface that works on all devices

## Technology Stack

### Backend
- **Python 3.9** - Core application language
- **Flask** - Web framework
- **PyPDF2** - PDF text extraction
- **Boto3** - AWS SDK for Python

### AI & Cloud Services
- **Amazon Bedrock** - AI/ML service for document analysis
- **Amazon S3** - Document storage and regulatory knowledge base
- **AWS Elastic Beanstalk** - Application hosting and deployment
- **AWS IAM** - Security and access management

### Frontend
- **HTML5/CSS3** - Modern responsive design
- **JavaScript** - Interactive user interface
- **Drag & Drop API** - File upload functionality

## Screenshots

### Main Interface
![Main Interface](screenshots/ICF-Compliance-Checker.png)

### Upload Interface
![Upload Interface](screenshots/ICF-Compliance-Checker-file-uploaded.png)

### AI Analysis Results
![Analysis Results](screenshots/ICF-Compliance-Report-Card.png)

