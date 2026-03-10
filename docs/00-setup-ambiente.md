Documentação — Ambiente de Desenvolvimento Pessoal (WSL + Python)
1) Base: WSL2 com limites de recursos
O que foi feito

Criamos o arquivo do Windows:

C:\Users\leandro_mario\.wslconfig

Com:

[wsl2]
memory=8GB
processors=6
swap=4GB
localhostForwarding=true

Aplicamos com:

wsl --shutdown
Por que fizemos isso

16GB RAM é suficiente, mas sem limite o WSL pode “crescer” e competir com o Windows, causando travamentos e instabilidade.

Com limite explícito, seu ambiente fica previsível (mais “produção” e menos “máquina que faz o que quer”).

Como validar

No WSL:

free -h
nproc

Você validou:

~8GB RAM

6 CPUs

4GB swap

Como desfazer

Remover/editar .wslconfig e rodar wsl --shutdown.

2) Pacotes base do Ubuntu (higiene e utilitários)
O que foi feito

Atualizamos o sistema:

sudo apt update
sudo apt upgrade -y
sudo apt autoremove -y

Instalamos utilitários essenciais (git/curl/jq/make etc.) e dependências de build para compilar Python.

Por que fizemos isso

Evita erros futuros em compilações (pyenv compila Python).

Garante TLS e ferramentas básicas de devops (curl/jq/git).

Como validar

Comandos básicos existem:

git --version
curl --version
jq --version
make --version
3) Workspace no filesystem Linux (não usar /mnt/c)
O que foi feito

Criamos:

mkdir -p ~/workspace/{labs,data-engineering,iot,ml}
Por que fizemos isso

O filesystem do WSL (/home/...) é bem mais rápido e mais compatível.

/mnt/c (Windows) costuma causar lentidão, problemas com permissões e watchers (Python/Node).

Como validar

Seu pwd durante desenvolvimento deve estar em:

/home/leandro_mario/...

4) pyenv: controle da versão do Python
O que foi feito

Instalamos pyenv e configuramos no .bashrc, depois instalamos e ativamos:

Python 3.11.11

Validado por:

pyenv versions
python --version
pip --version
Por que fizemos isso (conceito)

Existem 3 níveis:

Sistema: Ubuntu tem um Python “do sistema” (usado por ferramentas do OS). Não mexemos nele.

Versão de runtime: você precisa controlar qual Python seus projetos usam (3.10/3.11/3.12).

Ambiente por projeto: cada projeto tem suas dependências.

pyenv resolve o nível runtime:

instala múltiplas versões de Python

seleciona a versão por máquina/projeto (pyenv global, pyenv local)

Como usar (essencial)

Ver versões:

pyenv versions

Instalar outra:

pyenv install 3.12.2

Definir versão global:

pyenv global 3.11.11

Definir versão por projeto (cria .python-version no diretório):

cd ~/workspace/data-engineering/meu-projeto
pyenv local 3.11.11
Por que escolhemos 3.11 agora

Compatibilidade alta com tooling (incluindo stacks de dados).
[Inferência] Em geral 3.11 é um “sweet spot” hoje: moderno e com menos incompatibilidades que 3.12 em algumas libs.

5) pipx: CLIs globais sem “sujar” projetos
O que foi feito

Instalamos pipx e usamos para instalar ferramentas globais, como:

Poetry

pre-commit

Por que fizemos isso

Ferramenta global (CLI) ≠ dependência de projeto.

Se você instala CLIs via pip no Python global, você cria:

conflitos entre ferramentas

upgrades quebrando ambiente

“funciona na minha máquina” permanente

pipx instala cada CLI em um venv separado e expõe no PATH.

Como validar
pipx list
6) Poetry: dependências por projeto + venv por projeto
O que foi feito

Instalamos Poetry via pipx e configuramos:

poetry config virtualenvs.in-project true

Criamos um projeto de teste e instalamos requests.

Por que fizemos isso

Poetry resolve o nível dependências do projeto:

pyproject.toml = declaração do projeto

poetry.lock = travamento exato das versões

.venv/ dentro do projeto = ambiente isolado visível e portátil

Como usar (essencial)

Novo projeto:

poetry init
poetry add pandas
poetry run python script.py

Ativar shell do venv:

poetry shell
7) pre-commit + ruff: padrão de qualidade automático
O que foi feito

Instalamos pre-commit via pipx

Inicializamos git no projeto

Criamos .pre-commit-config.yaml com ruff + ruff-format

Instalamos hooks

Por que fizemos isso

pre-commit roda checks automaticamente antes de commits.

Isso cria padrão consistente entre projetos e reduz débito técnico:

lint e formatação automáticos

menos “discussão de estilo” em consultorias

mais foco em arquitetura

Como usar

Instalar hooks no repo:

pre-commit install

Rodar manualmente:

pre-commit run --all-files
O que eu recomendo como “política” daqui pra frente

Todo projeto começa com: git init + poetry init

Todo projeto tem: .venv/ local + poetry.lock

Todo projeto tem: pre-commit rodando com ruff
