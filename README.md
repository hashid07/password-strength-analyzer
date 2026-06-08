# Password Strength Analyzer 🔐

A web-based Password Strength Analyzer built with Python and Flask that evaluates password security based on length, complexity, entropy, and password reuse detection.

## Features

* Password length validation
* Uppercase letter detection
* Lowercase letter detection
* Numeric character detection
* Special character detection
* Password strength scoring
* Password entropy calculation
* Common password detection
* SHA-256 password hashing
* Password history checking to prevent password reuse
* User-friendly web interface built with Flask

## Technologies Used

* Python 3
* Flask
* HTML5
* CSS3
* Jinja2 Templates
* Hashlib
* Math Module

## Project Structure

```text
Password-Strength-Analyzer/
│
├── app.py
├── password_history.txt
├── requirements.txt
├── README.md
│
├── templates/
│   └── index.html
│
└── static/
    └── style.css
```

## Installation

### Clone the Repository

```bash
git clone https://github.com/fasal2363/password-strength-analyzer.git
cd password-strength-analyzer
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Application

```bash
python app.py
```

Open your browser and navigate to:

```text
http://127.0.0.1:5000
```

## How It Works

The application evaluates passwords using multiple security criteria:

* Minimum length requirements
* Character diversity analysis
* Entropy estimation
* Password strength scoring
* SHA-256 hashing
* Password reuse detection

Based on the analysis, the application classifies passwords as:

* Weak
* Moderate
* Strong

## Example Output

* Password Strength Score
* Entropy Value
* SHA-256 Hash
* Security Recommendations

## Future Improvements

* bcrypt password hashing
* Password breach detection using Have I Been Pwned API
* Password strength meter with progress bar
* Dark mode UI
* PDF security report generation
* Docker deployment
* User authentication system
* Database integration

## Learning Outcomes

This project demonstrates:

* Secure password handling concepts
* Cryptographic hashing fundamentals
* Flask web development
* Python backend programming
* Web application architecture
* Cybersecurity best practices

## Author

**Fasal Souban**

* GitHub: https://github.com/fasal2363
* LinkedIn: Add your LinkedIn profile link here

## License

This project is licensed under the MIT License.
