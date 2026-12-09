# Crohn's disease questionnaire

A web questionnaire for a Crohn's disease study at Tel Aviv University. Participants fill in a series of forms (personal details, medical history, health and lifestyle, depression, trauma, social support, leisure activity and more), and the answers are stored in a MySQL database.

- **Frontend:** React (`crohns-questionnaire/`)
- **Backend:** Flask + SQLAlchemy (`app.py`), MySQL on AWS RDS

Started by [noam3008](https://github.com/noam3008/formfill). This fork adds updated medical-form questions, the submission data structure and API fixes.

## Running the backend

The database URL, including its password, is **not** in the code. `app.py` reads it from the `DATABASE_URL` environment variable and stops with a clear message if it is missing.

### On the server

Do this **before** pulling this version onto the server, or the API will not start:

1. In the folder with `app.py`, create a file named `.env` (copy `.env.example`):
   ```
   DATABASE_URL=mysql://USER:PASSWORD@HOST:3306/DATABASE
   ```
2. Install `python-dotenv` so `app.py` loads the file by itself:
   ```
   pip install python-dotenv
   ```
   Without `python-dotenv`, set `DATABASE_URL` in the server's environment instead, for example in the systemd service (`Environment=DATABASE_URL=...`) or in the shell that starts the app (`export DATABASE_URL=...`).
3. Restart the API (`python app.py`, port 3002).

`.env` is in `.gitignore`. Never commit it, and never put the password back into the code.

### Locally

```
pip install flask flask-sqlalchemy flask-cors pymysql boto3 python-dotenv
cp .env.example .env    # then fill in DATABASE_URL
python app.py
```

Use a test database with made-up answers, never the real participants' data.

## Running the frontend

```
cd crohns-questionnaire
npm install
npm start
```
