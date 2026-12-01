FROM python:3.11-slim

WORKDIR /app

# iputils-ping so the admin "test the server" tool can actually ping a host.
RUN apt-get update && apt-get install -y --no-install-recommends iputils-ping \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . /app

RUN groupadd --gid 10001 notesapp \
    && useradd --uid 10001 --gid notesapp --home-dir /app --shell /bin/false notesapp \
    && mkdir -p /var/log/notesapp /app/backups \
    && printf '%s\n' '-- nightly dump of users table' \
        'admin:admin123:admin' 'prof.turing:teach123:teacher' > /app/backups/users_backup.sql \
    && touch /var/log/notesapp/app.log \
    && chown -R notesapp:notesapp /app /var/log/notesapp \
    && chmod 0750 /var/log/notesapp /app/backups \
    && chmod 0640 /var/log/notesapp/app.log /app/backups/users_backup.sql

USER notesapp

EXPOSE 5000

CMD ["python", "app.py"]
