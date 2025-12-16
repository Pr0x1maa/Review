FROM python:3.10-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

COPY requirements.txt /app/
RUN pip install --no-cache-dir -r requirements.txt

COPY . /app/

RUN echo "flag{test_flag_for_local_docker_123}" > /flag

RUN mkdir -p /tmp/django_cache

RUN mkdir -p /app/static/uploads

RUN useradd -m ctfer

RUN chown -R ctfer:ctfer /tmp/django_cache
RUN chown -R ctfer:ctfer /app/static/uploads
RUN chown -R ctfer:ctfer /app

USER ctfer

EXPOSE 8000

CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]