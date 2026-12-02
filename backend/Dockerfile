FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
# no correr como root
USER nobody
EXPOSE 5000
CMD ["gunicorn", "-b", "0.0.0.0:5000", "app:app"]