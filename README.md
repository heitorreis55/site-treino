# Registro de Treino

App pessoal para registrar treinos de academia direto no celular (iPhone e Android).  
Sem login. Sem internet para usar. Sem App Store. Gratuito.

---

## Como instalar

**Você só precisa hospedar uma vez.**

### 1. Hospede no GitHub Pages (gratuito)

1. Crie uma conta em [github.com](https://github.com) se não tiver.
2. Clique em **New repository** (botão verde no canto superior direito).
3. Dê o nome `registro-de-treino` ao repositório.
4. Marque como **Public** e clique em **Create repository**.
5. Clique em **uploading an existing file** e arraste estes 3 arquivos:
   - `index.html`
   - `manifest.json`
   - `sw.js`
6. Clique em **Commit changes**.

**Ativar o GitHub Pages:**

1. No repositório, clique em **Settings** (menu superior).
2. No menu lateral esquerdo, clique em **Pages**.
3. Em **Branch**, selecione `main` e clique em **Save**.
4. Aguarde 1 a 3 minutos. Seu app estará disponível em: https://seu-usuario.github.io/registro-de-treino/

---

### 2. Instale no celular

**No iPhone (Safari):**
1. Abra o link no **Safari** (não no Chrome).
2. Toque no ícone de **Compartilhar** (quadrado com seta para cima).
3. Role para baixo e toque em **Adicionar à Tela de Início**.
4. Confirme em **Adicionar**.

**No Android (Chrome):**
1. Abra o link no **Chrome**.
2. Toque no menu **⋮** (canto superior direito).
3. Toque em **Adicionar à tela inicial** / **Instalar aplicativo**.

Pronto. O app abre em tela cheia, sem barra de navegador, e funciona totalmente offline.

---

### 3. Compartilhe com amigos

Envie o link `https://seu-usuario.github.io/registro-de-treino/`.  
Cada pessoa instala no próprio celular e mantém os próprios dados salvos localmente.

---

## Como usar o app

### Tela inicial

- Os **cards** representam seus treinos (A, B, C...) e mostram há quantos dias cada treino foi feito.
- Toque em **Editar** para reordenar, renomear ou excluir treinos.
- Toque em **+ Novo treino** para criar novos treinos.
- **Observações gerais** é um bloco de notas livre.

### Dentro de um treino

- Lista todos os exercícios cadastrados, indicando o último registro e um **`✓`** nos exercícios já feitos hoje.
- Toque em **+ Adicionar exercício** para incluir novos movimentos.
- Toque em **Editar** para reordenar, renomear ou remover exercícios.

### Registrando um exercício

1. Toque no exercício na lista.
2. O app exibe o **último treino** como referência e sugere peso e repetições anteriores dentro dos campos.
3. Toque em **Repetir último** para copiar todas as séries anteriores com um toque, ou preencha manualmente.
4. O app calcula automaticamente a **carga máxima** e o **volume total** (comparando com o treino anterior).
5. Use a barra inferior de **Descanso** (`60s`, `90s`, `2m`, `3m`) para cronometrar intervalos entre séries — continua preciso mesmo bloqueando a tela.
6. Tudo é **salvo automaticamente** enquanto você digita.

### Histórico

- Dentro de qualquer exercício, toque em **Histórico** (canto superior direito).
- Toque em qualquer registro anterior para abri-lo e editá-lo diretamente.

### Backup

- Na tela inicial, toque em **Backup dos dados**.
- Toque em **Baixar arquivo** para salvar um `.json` no iCloud, Drive ou arquivos do celular (ou use **Copiar texto**).
- Para restaurar em outro aparelho, toque em **Carregar arquivo** (ou cole o texto e toque em **Importar texto**).

---

## Funcionamento offline e atualizações

Depois da primeira abertura com internet, o app funciona completamente offline.  
Quando você atualizar os arquivos no GitHub, o app baixa a versão nova automaticamente na próxima abertura com internet.

> **Atenção:** se você limpar os dados do navegador ou reinstalar o app, os dados locais podem ser apagados. Faça backup periodicamente.

---

## Tecnologia

HTML + CSS + JavaScript puros. Sem framework. Sem dependências. Sem servidor. Sem banco de dados remoto.  
Os dados ficam 100% no seu aparelho.