FROM python:3

# Copy application code
COPY . /app

# Set working directory
WORKDIR /app

# Install Flask
RUN pip install Flask flask-wtf

# Initialize database
RUN flask --app flaskr init-db

# Expose port
EXPOSE 8888

# Entry point
ENTRYPOINT ["flask", "--app", "flaskr", "run", "--debug", "--host=0.0.0.0", "--port=8888"]