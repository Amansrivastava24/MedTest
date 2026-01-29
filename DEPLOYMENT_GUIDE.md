# DDI Predictor - Deployment Guide

This guide covers multiple deployment options for the Drug-Drug Interaction (DDI) Predictor application.

---

## 📋 Table of Contents

1. [Local Development Deployment](#local-development-deployment)
2. [Production Deployment Options](#production-deployment-options)
   - [Render (Free Tier)](#option-1-render-free-tier)
   - [Heroku](#option-2-heroku)
   - [Railway](#option-3-railway)
   - [PythonAnywhere](#option-4-pythonanywhere)
   - [AWS EC2](#option-5-aws-ec2)
3. [Docker Deployment](#docker-deployment)
4. [Troubleshooting](#troubleshooting)

---

## Local Development Deployment

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)
- Git (optional)

### Steps

1. **Navigate to Project Directory**
   ```powershell
   cd c:\Users\Welcome\Desktop\Learnings\DDi
   ```

2. **Activate Virtual Environment**
   ```powershell
   .\venv\Scripts\Activate.ps1
   ```

3. **Install Dependencies** (if not already installed)
   ```powershell
   pip install flask flask-cors numpy scipy scikit-learn
   ```

4. **Start the Backend Server**
   ```powershell
   python app.py
   ```
   The API will be available at `http://localhost:5000`

5. **Open the Frontend**
   - Simply open `index.html` in your web browser
   - Or use a local server:
     ```powershell
     python -m http.server 8080
     ```
   - Then navigate to `http://localhost:8080`

6. **Test the Application**
   - Enter two drug names (e.g., "Bivalirudin" and "Apixaban")
   - Click "Analyze Interaction"
   - View the results

---

## Production Deployment Options

### Option 1: Render (Free Tier) ⭐ **RECOMMENDED**

Render offers free hosting for web services with automatic HTTPS.

#### Steps:

1. **Create Required Files**

   Create `requirements.txt`:
   ```txt
   flask==3.0.0
   flask-cors==4.0.0
   numpy==1.24.3
   scipy==1.11.4
   scikit-learn==1.3.2
   gunicorn==21.2.0
   ```

   Create `render.yaml`:
   ```yaml
   services:
     - type: web
       name: ddi-predictor
       env: python
       buildCommand: pip install -r requirements.txt
       startCommand: gunicorn app:app --bind 0.0.0.0:$PORT
       envVars:
         - key: PYTHON_VERSION
           value: 3.11.0
   ```

2. **Push to GitHub**
   ```powershell
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin <your-github-repo-url>
   git push -u origin main
   ```

3. **Deploy on Render**
   - Go to [render.com](https://render.com)
   - Sign up/Login with GitHub
   - Click "New +" → "Web Service"
   - Connect your repository
   - Render will auto-detect settings from `render.yaml`
   - Click "Create Web Service"

4. **Update Frontend**
   - Once deployed, you'll get a URL like `https://ddi-predictor.onrender.com`
   - Update `index.html` line 200:
     ```html
     value="https://ddi-predictor.onrender.com/api/predict"
     ```

5. **Host Frontend**
   - Option A: Use Render Static Site (free)
   - Option B: Use GitHub Pages
   - Option C: Use Netlify/Vercel

---

### Option 2: Heroku

#### Steps:

1. **Create Required Files**

   Create `Procfile`:
   ```
   web: gunicorn app:app
   ```

   Create `runtime.txt`:
   ```
   python-3.11.0
   ```

2. **Install Heroku CLI**
   ```powershell
   # Download from https://devcenter.heroku.com/articles/heroku-cli
   ```

3. **Deploy**
   ```powershell
   heroku login
   heroku create ddi-predictor
   git push heroku main
   heroku open
   ```

---

### Option 3: Railway

Railway offers simple deployment with generous free tier.

#### Steps:

1. **Create `requirements.txt`** (same as Render)

2. **Deploy**
   - Go to [railway.app](https://railway.app)
   - Click "Start a New Project"
   - Select "Deploy from GitHub repo"
   - Connect your repository
   - Railway auto-detects Python and deploys
   - Get your deployment URL

---

### Option 4: PythonAnywhere

Good for Python-specific hosting.

#### Steps:

1. **Sign up** at [pythonanywhere.com](https://www.pythonanywhere.com)

2. **Upload Files**
   - Use the Files tab to upload your project
   - Or clone from GitHub

3. **Create Virtual Environment**
   ```bash
   mkvirtualenv --python=/usr/bin/python3.10 ddi-env
   pip install flask flask-cors numpy scipy scikit-learn
   ```

4. **Configure Web App**
   - Go to Web tab → Add a new web app
   - Choose Flask
   - Set source code path to your `app.py`
   - Set working directory
   - Reload the web app

---

### Option 5: AWS EC2

For more control and scalability.

#### Steps:

1. **Launch EC2 Instance**
   - Choose Ubuntu Server 22.04 LTS
   - t2.micro (free tier eligible)
   - Configure security group (allow ports 22, 80, 443, 5000)

2. **Connect and Setup**
   ```bash
   ssh -i your-key.pem ubuntu@your-ec2-ip
   
   # Update system
   sudo apt update && sudo apt upgrade -y
   
   # Install Python and dependencies
   sudo apt install python3-pip python3-venv nginx -y
   
   # Clone your repository
   git clone <your-repo-url>
   cd DDi
   
   # Setup virtual environment
   python3 -m venv venv
   source venv/bin/activate
   pip install flask flask-cors numpy scipy scikit-learn gunicorn
   ```

3. **Configure Gunicorn**
   ```bash
   gunicorn --bind 0.0.0.0:5000 app:app
   ```

4. **Setup Nginx (Optional)**
   Create `/etc/nginx/sites-available/ddi`:
   ```nginx
   server {
       listen 80;
       server_name your-domain.com;

       location / {
           proxy_pass http://127.0.0.1:5000;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
       }
   }
   ```

5. **Create Systemd Service**
   Create `/etc/systemd/system/ddi.service`:
   ```ini
   [Unit]
   Description=DDI Predictor
   After=network.target

   [Service]
   User=ubuntu
   WorkingDirectory=/home/ubuntu/DDi
   Environment="PATH=/home/ubuntu/DDi/venv/bin"
   ExecStart=/home/ubuntu/DDi/venv/bin/gunicorn --bind 0.0.0.0:5000 app:app

   [Install]
   WantedBy=multi-user.target
   ```

   Enable and start:
   ```bash
   sudo systemctl enable ddi
   sudo systemctl start ddi
   ```

---

## Docker Deployment

### Create Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]
```

### Create docker-compose.yml

```yaml
version: '3.8'

services:
  backend:
    build: .
    ports:
      - "5000:5000"
    environment:
      - MODEL_DIR=/app/models
    volumes:
      - ./models:/app/models
```

### Deploy

```powershell
# Build and run
docker-compose up -d

# View logs
docker-compose logs -f

# Stop
docker-compose down
```

---

## Environment Variables

For production, set these environment variables:

```bash
# Flask settings
FLASK_ENV=production
FLASK_DEBUG=0

# Model directory (if different)
MODEL_DIR=/path/to/models

# Port (if needed)
PORT=5000
```

---

## Frontend Deployment

### GitHub Pages

1. **Create a new repository** for frontend only
2. **Copy `index.html`** to repository
3. **Update API URL** in `index.html` to your backend URL
4. **Enable GitHub Pages** in repository settings
5. **Access** at `https://yourusername.github.io/repo-name`

### Netlify

1. **Drag and drop** `index.html` to [netlify.com](https://netlify.com)
2. **Update API URL** in the file
3. **Get instant URL**

### Vercel

```powershell
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel --prod
```

---

## Security Considerations

### For Production:

1. **Disable Debug Mode**
   ```python
   # In app.py, change:
   app.run(host='0.0.0.0', port=5000, debug=False)
   ```

2. **Add Rate Limiting**
   ```python
   from flask_limiter import Limiter
   limiter = Limiter(app, default_limits=["100 per hour"])
   ```

3. **Enable HTTPS**
   - Use Nginx with Let's Encrypt
   - Or use platform's built-in SSL (Render, Heroku, etc.)

4. **Add Authentication** (if needed)
   ```python
   from flask_httpauth import HTTPBasicAuth
   ```

5. **Environment Variables**
   - Never commit sensitive data
   - Use `.env` files (add to `.gitignore`)

---

## Performance Optimization

1. **Model Loading**
   - Models are loaded once at startup (already implemented)
   - Consider caching predictions for common drug pairs

2. **Gunicorn Workers**
   ```bash
   gunicorn --workers 4 --bind 0.0.0.0:5000 app:app
   ```

3. **CDN for Frontend**
   - Use Cloudflare or similar for static files

---

## Monitoring

### Add Health Check Endpoint

```python
@app.route('/health', methods=['GET'])
def health():
    return jsonify({'status': 'healthy'}), 200
```

### Logging

```python
import logging
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

@app.route('/api/predict', methods=['POST'])
def predict():
    logger.info(f"Prediction request: {request.json}")
    # ... rest of code
```

---

## Troubleshooting

### Issue: Models not loading

**Solution:**
```python
# Check if model files exist
import os
print(os.path.exists(INTERACTION_MODEL_PATH))
print(os.path.exists(SEVERITY_MODEL_PATH))
```

### Issue: CORS errors

**Solution:**
```python
# Update CORS settings
CORS(app, resources={r"/api/*": {"origins": "*"}})
```

### Issue: Large model files

**Solution:**
- Use Git LFS for large files
- Or upload models separately to cloud storage (S3, Google Cloud Storage)

### Issue: Memory errors on free tier

**Solution:**
- Use smaller model files
- Optimize model loading
- Upgrade to paid tier

---

## Cost Comparison

| Platform | Free Tier | Paid Tier | Best For |
|----------|-----------|-----------|----------|
| **Render** | 750 hrs/month | $7/month | Best overall |
| **Heroku** | Limited | $7/month | Easy deployment |
| **Railway** | $5 credit | $5/month | Modern UI |
| **PythonAnywhere** | Limited | $5/month | Python-specific |
| **AWS EC2** | 750 hrs/month (1 year) | Variable | Full control |

---

## Next Steps

1. ✅ Choose a deployment platform
2. ✅ Create required configuration files
3. ✅ Test locally before deploying
4. ✅ Deploy backend
5. ✅ Deploy frontend
6. ✅ Test production deployment
7. ✅ Set up monitoring
8. ✅ Configure custom domain (optional)

---

## Support

For issues or questions:
- Check the [Troubleshooting](#troubleshooting) section
- Review platform-specific documentation
- Check application logs

---

**Last Updated:** January 2026
