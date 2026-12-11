FROM python:3.13-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

RUN useradd -m -u 10001 appuser
COPY . .
USER appuser

EXPOSE 3005
CMD ["gunicorn", "--bind", "0.0.0.0:3005", "--workers", "2", "--threads", "4", "app.main:app"]