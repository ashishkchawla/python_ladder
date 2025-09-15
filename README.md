# Python Ladder

A Python learning project to help you climb the ladder of Python programming skills.

## Description

This project serves as a foundation for learning Python programming. It starts with basic concepts and can be expanded to include more advanced Python features and exercises.

## Project Structure

```
python_ladder/
├── main.py                    # Main entry point of the application
├── python_basics.py          # Basic Python exercises (script version)
├── python_intermediate.py    # Intermediate Python exercises (script version)
├── python_basics.ipynb       # Basic Python exercises (Jupyter notebook)
├── python_intermediate.ipynb # Intermediate Python exercises (Jupyter notebook)
├── python_basics_solved.ipynb # Solutions to basic exercises
├── create_notebook.py        # Utility script for creating notebooks
├── README.md                 # This file - project documentation
└── venv/                     # Python virtual environment
```

## Prerequisites

- Python 3.11 or higher
- pip (Python package installer)

## Setup Instructions

1. **Clone or download the project**
   ```bash
   # If using git
   git clone <repository-url>
   cd python_ladder
   ```

2. **Create a virtual environment (recommended)**
   ```bash
   python -m venv venv
   ```

3. **Activate the virtual environment**
   ```bash
   # On macOS/Linux
   source venv/bin/activate
   
   # On Windows
   venv\Scripts\activate
   ```

4. **Install dependencies (if any)**
   ```bash
   pip install -r requirements.txt
   ```

## Usage

### Running Python Scripts

Run the main application:

```bash
python main.py
```

Expected output:
```
Hello Python
```

### Running Jupyter Notebooks

This project includes Jupyter notebook files for interactive Python learning:

- `python_basics.ipynb` - Basic Python concepts and exercises
- `python_intermediate.ipynb` - Intermediate Python topics
- `python_basics_solved.ipynb` - Solutions to basic exercises

#### Option 1: Local Jupyter Installation

1. **Install Jupyter** (if not already installed):
   ```bash
   pip install jupyter
   ```

2. **Start Jupyter Notebook**:
   ```bash
   jupyter notebook
   ```

3. **Open the desired notebook** in your browser

#### Option 2: Google Colab (Recommended for beginners)

Google Colab provides a free, cloud-based Jupyter environment with pre-installed Python packages.

**Steps to use Google Colab:**

1. **Upload notebooks to Google Drive**:
   - Go to [Google Drive](https://drive.google.com)
   - Create a new folder for your Python learning project
   - Upload the `.ipynb` files to this folder

2. **Open in Google Colab**:
   - Right-click on any `.ipynb` file in Google Drive
   - Select "Open with" → "Google Colaboratory"
   - The notebook will open in a new tab

3. **Alternative: Direct upload to Colab**:
   - Go to [Google Colab](https://colab.research.google.com)
   - Click "File" → "Upload notebook"
   - Select the `.ipynb` file from your computer

4. **Start coding**:
   - Click on any cell to edit it
   - Press `Shift + Enter` to run a cell
   - Use `Ctrl + Enter` to run a cell without moving to the next one

## Development

### Current Features
- Basic "Hello Python" output
- Interactive Jupyter notebooks for Python learning
- Basic and intermediate Python exercises
- Both script (.py) and notebook (.ipynb) versions
- Solutions provided for basic exercises

### Planned Features
- Add more Python learning exercises
- Include different difficulty levels
- Add interactive examples
- Include testing framework

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is open source and available under the [MIT License](LICENSE).

## Contact

For questions or suggestions, please open an issue in the repository.

---

**Happy Python Learning! 🐍** 