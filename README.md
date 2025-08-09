# 🔍 Windows Reverse Engineering Analyzer

A comprehensive, Windows-compatible reverse engineering tool with real-time threat detection and professional reporting capabilities.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/python-3.8+-green.svg)
![Platform](https://img.shields.io/badge/platform-Windows-blue.svg)
![Status](https://img.shields.io/badge/status-Production%20Ready-brightgreen.svg)

## 🚀 Features

### ⚡ Real-Time Analysis
- **Live threat detection** with color-coded severity levels
- **Real-time terminal feedback** with progress indicators
- **Instant risk assessment** as threats are discovered
- **Professional visual presentation** with icons and formatting

### 🔧 Comprehensive Analysis Tools
- **String Analysis**: Extracts and analyzes suspicious strings
- **Pattern Recognition**: Detects IPs, URLs, registry keys, API functions
- **Hexdump Analysis**: Binary content examination
- **Entropy Analysis**: Detects encryption/compression
- **Security Risk Assessment**: Automated threat classification

### 📊 Professional Reporting
- **JSON Reports**: Detailed technical data for automation
- **HTML Reports**: Executive-friendly visual reports with Gemini AI
- **Risk Scoring**: Quantitative threat assessment
- **Actionable Recommendations**: Prioritized security guidance

### 🎯 Detection Capabilities
- **Process Injection APIs**: CreateRemoteThread, WriteProcessMemory, VirtualAlloc
- **Network Indicators**: Malicious URLs, suspicious IPs, C2 servers
- **Registry Persistence**: Startup keys, service installations
- **Sensitive Data**: Hardcoded credentials, API keys, secrets
- **Cryptographic Indicators**: Encryption algorithms, hash functions
- **File System Artifacts**: Suspicious paths, malware signatures

## 🛠️ Installation

### Prerequisites
- Python 3.8 or higher
- Windows operating system
- Internet connection (for Gemini AI reports)

### Quick Setup
```bash
# Clone the repository
git clone https://github.com/sanjayrithik/reverseengineering.git
cd reverseengineering

# Install dependencies
pip install -r requirements.txt

# Run setup (optional)
python setup_analyzer.py
```

## 🚀 Usage

### Basic Analysis
```bash
python windows_reverse_analyzer.py /path/to/file
```

### With AI-Powered HTML Reports
```bash
python windows_reverse_analyzer.py /path/to/file --gemini-key YOUR_API_KEY
```

### Custom Output Directory
```bash
python windows_reverse_analyzer.py /path/to/file --output-dir custom_reports
```

## 📋 Example Output

```
================================================================================
🔍 WINDOWS REVERSE ENGINEERING ANALYZER
================================================================================
⚡ Real-time Security Analysis with Live Findings
================================================================================

📄 ANALYZING FILE: suspicious_file.exe
────────────────────────────────────────
📏 Size: 5448 bytes
🔍 Type: executable file
🔐 MD5: 66b7aab7c8e6f640...
🔐 SHA256: c6d3cfc76fdbb8b2...

🔤 STRING ANALYSIS
───────────────────
🚨 [HIGH] Suspicious String: CreateRemoteThread
   Found suspicious keyword 'CreateRemoteThread' in string
   └─ String: CreateRemoteThread - Process injection technique

⚠️ [MEDIUM] Network Indicators Detected
   Found 5 urls in file
   └─ Examples: http://malicious-c2-server.com/payload

================================================================================
🔍 COMPREHENSIVE ANALYSIS COMPLETE
================================================================================
⚠️  Overall Risk Level: HIGH
📊 Risk Score: 265
🔴 High Severity: 21
🟡 Medium Severity: 11
💡 Recommendations: 7
================================================================================
```

## 📊 Detection Statistics

Our analyzer has been tested with comprehensive vulnerable samples and achieves:

- **Detection Rate**: ~100% for included threat indicators
- **Risk Assessment Accuracy**: Precise severity classification
- **False Positive Rate**: Minimal with intelligent filtering
- **Analysis Speed**: Fast processing of complex files

## 🔍 Supported File Types

- **Executable Files**: .exe, .dll, .sys
- **Script Files**: .bat, .ps1, .vbs, .js
- **Text Files**: .txt, .log, .conf
- **Archive Files**: .zip, .rar, .7z
- **Binary Files**: Any binary format

## 📈 Risk Assessment

The analyzer provides quantitative risk scoring:

- **HIGH Risk (Score ≥20)**: Immediate attention required
- **MEDIUM Risk (Score 10-19)**: Investigation recommended  
- **LOW Risk (Score <10)**: Monitor for changes

## 🎨 Visual Features

### Color-Coded Severity Levels
- 🚨 **RED**: High severity threats (immediate action)
- ⚠️ **YELLOW**: Medium severity findings (investigation)
- ℹ️ **GREEN**: Low severity or informational
- 📋 **CYAN**: System information and progress

### Real-Time Progress Indicators
- ⏳ **Running**: Analysis in progress
- ✅ **Success**: Operation completed successfully
- ❌ **Failed**: Operation encountered errors
- 📊 **Summary**: Live findings overview

## 🔧 Configuration

### Gemini AI Integration
To enable AI-powered HTML reports, obtain a Gemini API key:
1. Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Create a new API key
3. Use with `--gemini-key` parameter

### Custom Analysis Rules
Modify detection patterns in `windows_reverse_analyzer.py`:
- Add new suspicious keywords
- Adjust risk assessment criteria
- Customize pattern matching rules

## 📁 Project Structure

```
reverseengineering/
├── windows_reverse_analyzer.py    # Main analyzer (Windows-compatible)
├── complete_reverse_analyzer.py   # Cross-platform version
├── setup_analyzer.py             # Setup and dependency checker
├── requirements.txt               # Python dependencies
├── USAGE_GUIDE.md                # Detailed usage instructions
├── test_sample.txt               # Basic test file
├── vulnerable_test_sample.txt    # Comprehensive test file
├── reports/                      # Generated analysis reports
├── test_analysis/               # Temporary analysis files
└── reversegod/                  # Legacy framework components
```

## 🧪 Testing

### Test Files Included
- `test_sample.txt`: Basic suspicious content
- `vulnerable_test_sample.txt`: Comprehensive threat indicators
- `eicar_com.zip`: Standard antivirus test file

### Run Tests
```bash
# Test with basic sample
python windows_reverse_analyzer.py test_sample.txt

# Test with comprehensive sample
python windows_reverse_analyzer.py vulnerable_test_sample.txt --gemini-key YOUR_KEY
```

## 🤝 Contributing

We welcome contributions! Please:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔒 Security Notice

This tool is designed for legitimate security research and analysis. Users are responsible for:
- Obtaining proper authorization before analyzing files
- Complying with applicable laws and regulations
- Using the tool ethically and responsibly

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/sanjayrithik/reverseengineering/issues)
- **Documentation**: See `USAGE_GUIDE.md` for detailed instructions
- **Examples**: Check the `reports/` directory for sample outputs

## 🏆 Acknowledgments

- Built with Python and modern security analysis techniques
- Powered by Google Gemini AI for intelligent reporting
- Inspired by the need for Windows-compatible reverse engineering tools

---

**⚡ Ready to analyze? Get started with your first scan!**

```bash
python windows_reverse_analyzer.py your_file.exe --gemini-key YOUR_API_KEY
```