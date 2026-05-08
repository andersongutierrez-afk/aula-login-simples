# Iniciando o alembic
no terminal:
```bash
python -m alembic initmigrations
```

# Apagar o valor da linha 89 - no arquivo alembic.init
deixe assim:

sqalchemy.url = 

# Edite o arquivo migrations/env.py:
 
from dotenv import load_dotenv
import os
import database
from database import Base

load_dotenv()

config.set_main_option("sqlalchemy.url", os.getenv("DATABASE_URL"))

target_metadata = Base.metadata

# Gere a migrations com autogenerate
```bash
python -m alembic revision --autogenerate -m "Cria tabela usuario"
```

# Aplicar a migrations

```bash
python -m alembic upgrade head
