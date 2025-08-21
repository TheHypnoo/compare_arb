# Setup Guide

## Quick Setup for GitHub

### 1. Configure Your DeepL API Key

**IMPORTANT**: Before running the application, you need to set up your DeepL API key:

1. Copy the example configuration:
   ```bash
   cp config.example.py config.py
   ```

2. Edit `config.py` and replace `your_deepl_api_key_here` with your actual API key:
   ```python
   DEEPL_API_KEY = "your_actual_deepl_api_key_here"
   ```

3. **Never commit `config.py`** - it's already in `.gitignore`

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Test the Application

```bash
python main.py
```

## For GitHub Repository

### 1. Initialize Git (if not already done)

```bash
git init
git add .
git commit -m "Initial commit: Internationalization file comparison tool"
```

### 2. Add Remote and Push

```bash
git remote add origin https://github.com/yourusername/compare_arb.git
git branch -M main
git push -u origin main
```

### 3. Verify Security

- ✅ `config.py` is in `.gitignore`
- ✅ `config.example.py` is committed (template for others)
- ✅ No API keys are exposed in the code
- ✅ Original `intl_*.arb` files are preserved
- ✅ Example files are provided for demonstration

## File Structure Explanation

- **`main.py`** - Main application (converted to English)
- **`config.py`** - Your configuration (not committed to Git)
- **`config.example.py`** - Template for other developers
- **`intl_*_example.arb`** - Basic example files for each language
- **`intl_*.arb`** - Your original language files (preserved)
- **`.gitignore`** - Protects sensitive files
- **`README.md`** - Project documentation in English

## Security Checklist

- [ ] `config.py` is not committed to Git
- [ ] `.gitignore` excludes `config.py`
- [ ] `config.example.py` is committed as a template
- [ ] No hardcoded API keys in the source code
- [ ] Example files contain only sample data

## Next Steps

1. **Test locally** with your API key
2. **Push to GitHub** - your repository is now public-ready
3. **Share** the repository with other developers
4. **Update** the README with your actual GitHub username

## Troubleshooting

### Common Issues

1. **Import Error**: Make sure `config.py` exists and has the correct API key
2. **API Error**: Verify your DeepL API key is valid and has credits
3. **File Not Found**: Ensure all `intl_*.arb` files are in the same directory

### Getting Help

- Check the main `README.md` for detailed documentation
- Review the example files to understand the expected format
- Ensure your Python environment has the `requests` library installed
