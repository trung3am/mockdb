yeu cau: da~ cai docker/python
cli:

python -m venv .venv 

pip install -r requirements.txt

chay lenh docker database.txt 

chay docker compose up -d   // de start adminer

vao localhost:8080 => login id: root, password: abc123 => sql command => paste kgp vibe database seed vao => execute

chay  uvicorn main:app --reload // de start endpoint localhost:8000/query


