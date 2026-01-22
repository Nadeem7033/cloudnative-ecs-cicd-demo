# Stage 1: Build
FROM python:3.11-slim

WORKDIR /app

# Copy requirements and install
COPY app/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY app/ ./app

# Expose port
EXPOSE 3000

# Start app
CMD ["python", "app/app.py"]
