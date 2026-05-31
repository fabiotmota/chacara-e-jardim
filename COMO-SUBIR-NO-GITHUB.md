# Como subir o site no GitHub Pages (Passo a Passo)

## 1. Instalar o Git (se ainda não tiver)

Baixe e instale o Git para Windows:
→ https://git-scm.com/download/win

Depois de instalar, reinicie o computador ou abra um novo PowerShell.

---

## 2. Criar o repositório no GitHub

1. Acesse: https://github.com/new
2. Repository name: `chacara-e-jardim`
3. Deixe como **Public**
4. **NÃO** marque "Add a README file" (porque já temos um)
5. Clique em **Create repository**

---

## 3. Subir o código do seu computador

Abra o PowerShell e execute os comandos abaixo (um por um):

```powershell
# Entre na pasta do projeto
cd "C:\Users\DELL\Documents\chacara-e-jardim"

# Inicialize o Git
git init

# Adicione todos os arquivos
git add .

# Faça o primeiro commit
git commit -m "Primeira versão do site institucional"

# Adicione o repositório remoto do GitHub (troque SEU-USUARIO pelo seu)
git remote add origin https://github.com/fabiotmota/chacara-e-jardim.git
# (Se der erro de "remote origin already exists", rode primeiro: git remote remove origin)

# Mude para a branch main
git branch -M main

# Envie o código para o GitHub
git push -u origin main
```

> Quando pedir login, use seu usuário e senha do GitHub (ou Personal Access Token).

---

## 4. Ativar o GitHub Pages

1. Depois que o push terminar, volte no GitHub no navegador
2. Vá na aba **Settings** do repositório
3. No menu esquerdo, clique em **Pages**
4. Em "Source", selecione:
   - **Deploy from a branch**
   - Branch: `main`
   - Folder: `/ (root)`
5. Clique em **Save**

Aguarde uns 1~2 minutos. O site vai ficar disponível em:

**https://fabiotmota.github.io/chacara-e-jardim**

---

## Dicas

- Depois de ativar, você pode atualizar o README.md com o link real do site.
- Se quiser usar um domínio personalizado depois, é possível configurar nas Settings > Pages.

Qualquer dúvida, me chama!