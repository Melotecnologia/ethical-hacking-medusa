# Guia Completo: Como Postar seu Projeto no GitHub

## 📋 Índice
1. [Preparação Inicial](#preparação-inicial)
2. [Criar Repositório no GitHub](#criar-repositório-no-github)
3. [Configurar Git Localmente](#configurar-git-localmente)
4. [Enviar Projeto para GitHub](#enviar-projeto-para-github)
5. [Verificar e Compartilhar](#verificar-e-compartilhar)
6. [Gerenciamento Contínuo](#gerenciamento-contínuo)

---

## 1️⃣ Preparação Inicial

### Passo 1.1: Verificar se Git está instalado

```bash
# No terminal do Kali Linux, verifique:
git --version

# Saída esperada:
# git version 2.34.1 (ou superior)

# Se não tiver instalado, execute:
sudo apt update
sudo apt install git -y
```

### Passo 1.2: Criar pasta do projeto

```bash
# Criar diretório para seu projeto
mkdir ~/projetos/ethical-hacking-medusa
cd ~/projetos/ethical-hacking-medusa

# Ou, se você já tem uma pasta com os arquivos:
cd /caminho/para/seu/projeto

# Listar arquivos
ls -la

# Você deve ter:
# README.md
# medusa_parametros.csv
# medusa_modulos.csv
# medusa_exemplos.csv
# medusa_http_opcoes.csv
# medusa_smbnt_opcoes.csv
# medusa_troubleshooting.csv
```

### Passo 1.3: Organizar estrutura de pastas (Opcional)

```bash
# Criar estrutura profissional
mkdir -p docs screenshots wordlists scripts

# Estrutura final:
# ├── README.md (principal)
# ├── LICENSE
# ├── docs/
# │   ├── ATAQUES.md
# │   ├── FERRAMENTAS.md
# │   └── DEFESA.md
# ├── scripts/
# │   ├── ataque_ftp.sh
# │   ├── ataque_http.sh
# │   └── ataque_smb.sh
# ├── wordlists/
# │   ├── users.txt
# │   └── passwords.txt
# ├── screenshots/
# │   ├── resultado_ftp.png
# │   └── resultado_http.png
# └── *.csv (arquivos de dados)
```

---

## 2️⃣ Criar Repositório no GitHub

### Passo 2.1: Criar conta no GitHub (se não tiver)

```
1. Acesse: https://github.com/signup
2. Preencha os dados:
   - Username: seu-usuario
   - Email: seu-email@example.com
   - Password: senha-forte
3. Confirme seu email
4. Pronto! Conta criada
```

### Passo 2.2: Criar novo repositório

```
1. Faça login em github.com
2. Clique no ícone + (canto superior direito)
3. Selecione "New repository"
4. Preencha os dados:

   Repository name: ethical-hacking-medusa
   (ou outro nome de sua escolha)

   Description: 
   "Documentação completa de testes de segurança com Medusa, 
   Kali Linux e Metasploitable2. Inclui passo-a-passo de ataques, 
   análise de vulnerabilidades e técnicas de defesa."

   Visibility: Public (público, para todos ver)
   
   ✅ Add a README file: NÃO marque (você já tem)
   ✅ Add .gitignore: Python (opcional)
   ✅ Choose a license: MIT License

5. Clique em "Create repository"
```

### Passo 2.3: Copiar URL do repositório

```
Após criar, você verá uma página com a URL:

HTTPS (recomendado para iniciantes):
https://github.com/seu-usuario/ethical-hacking-medusa.git

SSH (mais seguro, requer configuração):
git@github.com:seu-usuario/ethical-hacking-medusa.git

Copie e guarde a URL HTTPS
```

---

## 3️⃣ Configurar Git Localmente

### Passo 3.1: Configurar identidade do Git

```bash
# Abra o terminal no Kali Linux

# Configurar nome
git config --global user.name "Seu Nome"

# Configurar email (DEVE ser o mesmo do GitHub)
git config --global user.email "seu-email@github.com"

# Verificar configuração
git config --list | grep user

# Saída esperada:
# user.name=Seu Nome
# user.email=seu-email@github.com
```

### Passo 3.2: Inicializar repositório local

```bash
# Entre na pasta do projeto
cd ~/projetos/ethical-hacking-medusa

# Inicializar Git
git init

# Saída esperada:
# Initialized empty Git repository in /home/usuario/projetos/ethical-hacking-medusa/.git/

# Verificar status
git status

# Saída esperada:
# On branch master
# No commits yet
# Untracked files:
#   (use "git add <file>..." to include in what will be committed)
#         README.md
#         medusa_parametros.csv
#         medusa_modulos.csv
#         ...
```

### Passo 3.3: Criar arquivo .gitignore (Opcional)

```bash
# Criar arquivo para ignorar certos arquivos
cat > .gitignore << EOF
# Arquivos do sistema
.DS_Store
*.swp
*.swo
*~

# Arquivos de log
*.log

# Diretórios de cache
__pycache__/
.cache/

# Arquivos temporários
*.tmp
*.temp

# Senhas e credenciais (NUNCA envie senhas reais!)
credentials.txt
secrets.txt
.env

# IDE
.vscode/
.idea/
*.pyc
EOF

# Verificar arquivo criado
cat .gitignore
```

---

## 4️⃣ Enviar Projeto para GitHub

### Passo 4.1: Adicionar todos os arquivos

```bash
# Adicionar todos os arquivos ao staging area
git add .

# Verificar o que será enviado
git status

# Saída esperada (tudo verde/adicionado):
# On branch master
# Initial commit
# Changes to be committed:
#   new file:   README.md
#   new file:   medusa_parametros.csv
#   ...
```

### Passo 4.2: Fazer primeiro commit

```bash
# Criar commit com mensagem descritiva
git commit -m "Documentação completa: Testes Medusa com Kali e Metasploitable2"

# Saída esperada:
# [master (root-commit) abc1234] Documentação completa: Testes Medusa com Kali e Metasploitable2
#  7 files changed, 1087 insertions(+)
#  create mode 100644 README.md
#  create mode 100644 medusa_parametros.csv
#  ...
```

### Passo 4.3: Conectar repositório remoto

```bash
# Substituir SEU-USUARIO pelo seu usuário do GitHub
git remote add origin https://github.com/SEU-USUARIO/ethical-hacking-medusa.git

# Exemplo (não execute, apenas para referência):
# git remote add origin https://github.com/melotecnologia/ethical-hacking-medusa.git

# Verificar conexão
git remote -v

# Saída esperada:
# origin  https://github.com/SEU-USUARIO/ethical-hacking-medusa.git (fetch)
# origin  https://github.com/SEU-USUARIO/ethical-hacking-medusa.git (push)
```

### Passo 4.4: Enviar (Push) para GitHub

```bash
# Definir branch principal como 'main'
git branch -M main

# Enviar arquivos para GitHub
git push -u origin main

# Primeira vez será pedida autenticação:
# - Username: seu-usuario-github
# - Password: seu-token-github (ver passo 4.5)
```

### Passo 4.5: Criar Token de Autenticação (IMPORTANTE)

Se receber erro de autenticação, crie um token:

```
1. Acesse: https://github.com/settings/tokens
2. Clique em "Generate new token" → "Generate new token (classic)"
3. Preencha:
   - Note: "Token para CLI"
   - Expiration: 90 dias (ou seu preferido)
   - Selecione escopos:
     ✅ repo (full control of private repositories)
     ✅ workflow (Update GitHub Actions and workflows)
4. Clique em "Generate token"
5. COPIE O TOKEN (aparece uma única vez!)
```

```bash
# Usar o token no lugar de password
# Quando pedir senha, cole o token

git push -u origin main

# Saída esperada:
# Enumerating objects: 7, done.
# Counting objects: 100% (7/7), done.
# Delta compression using up to 8 threads
# Compressing objects: 100% (6/6), done.
# Writing objects: 100% (7/7), 45.23 KiB | 5.65 MiB/s, done.
# Total 7 (delta 0), reused 0 (delta 0), reused pack 0
# To https://github.com/seu-usuario/ethical-hacking-medusa.git
#  * [new branch]      main -> main
# Branch 'main' set up to track remote branch 'main' from 'origin'.
```

---

## 5️⃣ Verificar e Compartilhar

### Passo 5.1: Verificar no GitHub

```
1. Acesse seu repositório: https://github.com/SEU-USUARIO/ethical-hacking-medusa
2. Você deve ver:
   ✅ README.md exibido
   ✅ Todos os arquivos .csv listados
   ✅ Número de commits (1)
   ✅ Informações do repositório
```

### Passo 5.2: Adicionar Badges no README

Edite o README.md para adicionar badges:

```bash
# Abrir arquivo para editar
nano README.md

# Adicionar após o título:
# ![Badge Stars](https://img.shields.io/github/stars/seu-usuario/ethical-hacking-medusa?style=social)
# ![Badge Forks](https://img.shields.io/github/forks/seu-usuario/ethical-hacking-medusa?style=social)
# ![Badge Watchers](https://img.shields.io/github/watchers/seu-usuario/ethical-hacking-medusa?style=social)
# ![Badge License](https://img.shields.io/badge/license-MIT-blue)

# Salvar: Ctrl+O → Enter → Ctrl+X
```

### Passo 5.3: Compartilhar repositório

Após publicar, você pode compartilhar:

```
📱 LinkedIn:
"Publicado guia completo de Ethical Hacking com Medusa! 
Documentação detalhada de testes de segurança em ambiente 
controlado com Kali Linux e Metasploitable2.
👉 https://github.com/seu-usuario/ethical-hacking-medusa"

🐦 Twitter:
"Novo repositório: Testes de Segurança com Medusa e Kali Linux
Inclui documentação, exemplos de ataques e técnicas de defesa
GitHub: https://github.com/seu-usuario/ethical-hacking-medusa"

💼 E-mail para contatos:
"Gostaria de compartilhar um projeto educacional que documenta
técnicas de testes de penetração com ferramentas como Medusa...
Repositório: https://github.com/seu-usuario/ethical-hacking-medusa"
```

---

## 6️⃣ Gerenciamento Contínuo

### Passo 6.1: Fazer mudanças no projeto

Após publicar, se precisar atualizar:

```bash
# 1. Fazer alterações nos arquivos
nano README.md
# (fazer suas edições)

# 2. Verificar o que mudou
git status

# Saída:
# On branch main
# Changes not staged for commit:
#   modified:   README.md

# 3. Adicionar mudanças
git add README.md

# 4. Fazer commit
git commit -m "Atualização: Corrigido typo no Ataque 2"

# 5. Enviar para GitHub
git push origin main

# Saída:
# Updating abc1234..def5678
# Fast-forward
#  README.md | 2 +-
#  1 file changed, 1 insertion(+), 1 deletion(-)
```

### Passo 6.2: Adicionar novos arquivos

```bash
# Se criar novos scripts ou documentos
# Por exemplo, criar script de ataque automatizado

cat > scripts/ataque_ftp.sh << 'EOF'
#!/bin/bash
# Script para automatizar ataque FTP com Medusa

TARGET=$1
USERS_FILE=$2
PASS_FILE=$3

if [ -z "$TARGET" ] || [ -z "$USERS_FILE" ] || [ -z "$PASS_FILE" ]; then
    echo "Uso: $0 <target_ip> <users_file> <passwords_file>"
    exit 1
fi

echo "[*] Iniciando ataque FTP contra $TARGET..."
medusa -h $TARGET -U $USERS_FILE -P $PASS_FILE -M ftp -t 6 -O ftp_results.log

echo "[+] Ataque concluído. Resultados em ftp_results.log"
EOF

# Permissão de execução
chmod +x scripts/ataque_ftp.sh

# Adicionar e fazer commit
git add scripts/ataque_ftp.sh
git commit -m "Adicionado: Script automatizado para ataque FTP"
git push origin main
```

### Passo 6.3: Criar branches para diferentes features

```bash
# Criar branch para nova funcionalidade
git checkout -b feature/documentacao-defesa

# Fazer alterações e commits neste branch
nano docs/DEFESA.md
git add docs/DEFESA.md
git commit -m "Adicionado: Guia completo de defesa contra brute-force"

# Quando pronto, fazer merge para main
git checkout main
git merge feature/documentacao-defesa

# Enviar
git push origin main
```

### Passo 6.4: Visualizar histórico

```bash
# Ver todos os commits
git log

# Saída:
# commit abc1234def5678 (HEAD -> main, origin/main)
# Author: Seu Nome <seu-email@github.com>
# Date:   Thu Nov 20 22:15:00 2025 -0300
#     Documentação completa: Testes Medusa com Kali e Metasploitable2

# Ver commits em formato resumido
git log --oneline

# Saída:
# abc1234 Documentação completa: Testes Medusa com Kali e Metasploitable2

# Ver quem alterou cada linha
git blame README.md

# Ver diferenças
git diff
```

---

## 🎯 Checklist Final

Antes de considerar o projeto "publicado":

```
☑ Git instalado e configurado
☑ Repositório criado no GitHub
☑ Arquivos locais inicializados com git init
☑ README.md criado e bem formatado
☑ Todos os arquivos adicionados (git add .)
☑ Primeiro commit feito (git commit)
☑ Repositório remoto conectado (git remote add)
☑ Push realizado para GitHub (git push)
☑ Verificado no site github.com
☑ Projeto compartilhado em redes sociais
```

---

## ⚠️ Erros Comuns e Soluções

### Erro: "Permission denied (publickey)"

```bash
# Solução: Usar HTTPS ao invés de SSH
git remote set-url origin https://github.com/seu-usuario/seu-repo.git
git push -u origin main
```

### Erro: "fatal: remote origin already exists"

```bash
# Solução: Remover origin antigo
git remote remove origin
git remote add origin https://github.com/seu-usuario/seu-repo.git
```

### Erro: "Please tell me who you are"

```bash
# Solução: Configurar usuário
git config --global user.email "seu-email@github.com"
git config --global user.name "Seu Nome"
```

### Erro: Arquivo muito grande (> 100 MB)

```bash
# Solução: Não enviar binários, apenas código e documentos
# Se absolutamente necessário, usar GitHub LFS

git lfs install
git lfs track "*.zip"
git add .gitattributes seu-arquivo-grande.zip
git commit -m "Adicionado arquivo grande com LFS"
git push origin main
```

---

## 📚 Referências Rápidas

### Comandos Git Essenciais

```bash
git init                           # Inicializar repo local
git add .                          # Adicionar todos os arquivos
git commit -m "mensagem"           # Fazer commit
git push origin main               # Enviar para GitHub
git pull origin main               # Baixar mudanças
git status                         # Ver status atual
git log                            # Ver histórico
git branch -M main                 # Renomear branch
git remote add origin <url>        # Conectar repo remoto
git clone <url>                    # Clonar repositório
```

### Estrutura Profissional de Repositório

```
meu-projeto/
├── README.md                      # Documentação principal
├── LICENSE                        # MIT, GPL, Apache, etc
├── .gitignore                     # Arquivos a ignorar
├── docs/                          # Documentação adicional
│   ├── ATAQUES.md
│   ├── FERRAMENTAS.md
│   └── DEFESA.md
├── scripts/                       # Scripts executáveis
│   ├── ataque_ftp.sh
│   ├── ataque_http.sh
│   └── ataque_smb.sh
├── wordlists/                     # Dicionários
│   ├── users.txt
│   └── passwords.txt
├── results/                       # Resultados dos testes
│   └── .gitkeep
└── *.csv                          # Dados tabulares
```

---

## 🎓 Próximas Etapas

Após publicar:

1. ✅ Solicitar avaliações de outros profissionais (Pull Requests)
2. ✅ Adicionar Issues para melhorias futuras
3. ✅ Criar uma página GitHub Pages com `_config.yml`
4. ✅ Adicionar GitHub Actions para CI/CD
5. ✅ Procurar por "awesome" lists relacionadas
6. ✅ Participar de comunidades open-source

---

**Parabéns! Seu projeto agora está publicado e acessível para o mundo! 🚀**
