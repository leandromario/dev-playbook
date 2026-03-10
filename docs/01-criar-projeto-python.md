### Guia de configuração inicial para projetos Python

0) Premissas

* Trabalhar sempre no WSL (filesystem Linux: ~/workspace/...)
* Python vem do pyenv (ex.: 3.11.11)
* Dependências por projeto via Poetry
* Qualidade automática via pre-commit + ruff
* Git configurado e com SSH funcionando

1) Estrutura de diretórios

Projetos precisam ser criados em sua área tematica, ou seja, projetos de Engenharia de dados em `~/workspace/data-engineering`, projetos de AI em `~/workspace/ai` e assim por diante.

```bash
cd ~/workspace/data-engineering
# ou: ~/workspace/iot, ~/workspace/ml, ~/workspace/labs
``` 

2) Criar diretório do projeto com padrão de nome. 

Recomendação é usar nomes *kebab-case* para respositório, por exemplo:

* mqtt-data-bridge
* dbt-finance-lab
* etl-roacle-ro-postgres

Exemplo:

```bash
PROJECT="meu-projeto"
mkdir -p "$PROJECT"
cd "$PROJECT"
```

3) Estrutura mínima de pastas e arquivos

Para projetos Python padrão:

```bash
mkdir -p src/"$PROJECT" tests docs scripts
touch README.md .gitignore .env.example
```
modelo de .gitignore inicial:

```bash
cat > .gitignore <<'EOF'
# Python
__pycache__/
*.pyc
.venv/
.pytest_cache/
.mypy_cache/
.ruff_cache/

# Env
.env

# OS/Editor
.DS_Store
.vscode/
EOF
```

modelo de .env.example:

```bash
cat > .env.example <<'EOF'
# Exemplo - copie para .env
# cp .env.example .env
EOF
```

modelo de README.md: 

```bash
cat > README.md <<'EOF'
# meu-projeto

## Setup
1) cp .env.example .env
2) poetry install
3) poetry run python -m meu-projeto

....

EOF
```

## Observação: docs/ é para runbooks e decisões técnicas. scripts/ para utilitários. src/ e tests/ para código de verdade.

4) Python do projeto (pyenv)

A recomendação é fixar a versão do python por projeto, por exemplo:

```bash
pyenv local 3.11.11
python --version
```

Isso cria `.python-version` no diretório e evita confusão de versão. 

5) inicializar poetry (ambiente e dependências)

Dentro do projeto: 

```bash
poetry init -n
poetry config virtualenvs.in-project true
poetry env use "$(pyenv which python)"
poetry install
```

Adicionar dependências

```bash
poetry add requests
poetry add -G dev ruff pytest
```

