# Registro de Treino

App simples e gratuito para anotar seus treinos de academia direto no celular (iPhone e Android).  
Não precisa criar conta, não tem anúncios e funciona **100% sem internet**.

> **Acesse o app por este link:**  
> **https://heitorreis55.github.io/site-treino/**

---

## Como instalar no celular

Você não precisa baixar nada na App Store nem na Play Store. Basta abrir o link acima no navegador do celular uma única vez:

### No iPhone (use o Safari)
1. Abra **https://heitorreis55.github.io/site-treino/** no **Safari** (não funciona se abrir pelo Chrome ou por dentro do WhatsApp/Instagram).
2. Toque no botão de **Compartilhar** na parte de baixo da tela (ícone de quadrado com uma seta para cima).
3. Role as opções para baixo e toque em **Adicionar à Tela de Início**.
4. Confirme tocando em **Adicionar** no canto superior direito.

### No Android (use o Google Chrome)
1. Abra **https://heitorreis55.github.io/site-treino/** no **Google Chrome**.
2. Toque nos **três pontinhos (⋮)** no canto superior direito.
3. Toque em **Adicionar à tela inicial** (ou **Instalar aplicativo**).
4. Confirme tocando em **Adicionar**.

Pronto! O app vai aparecer como um ícone normal na sua tela inicial, abre em tela cheia e já funciona offline na academia.

---

## Como usar passo a passo

### 1. Organize suas fichas (Tela inicial)
O app já começa com **Treino A, B, C e D**, mas você pode personalizar tudo:
- **Criar mais treinos:** toque em **+ Novo treino** (ex: *Peito e Tríceps*, *Pernas*, *Cardio*).
- **Mudar nome, ordem ou apagar:** toque em **Editar** (canto superior direito) e, quando terminar, toque em **Concluir**.
- **Saber qual treino fazer hoje:** cada card mostra **há quantos dias** você fez aquele treino pela última vez.
- **Observações gerais:** espaço livre para anotar metas, peso corporal, lesões ou lembretes.

### 2. Monte sua lista de exercícios
1. Toque no treino que deseja configurar (ex: **Treino A**).
2. Toque em **+ Adicionar exercício** e digite o nome (ex: *Supino reto*).
3. Toque em **Editar** (canto superior direito) se quiser subir/descer a ordem, renomear ou remover algum exercício.
4. Na lista, os exercícios que você já anotou no dia ficam marcados com um **`✓` verde**.

### 3. Registre suas séries na academia
1. Toque no exercício que você vai fazer.
2. No topo da tela aparece o card **Último treino**, mostrando exatamente o peso e as repetições da sua última sessão.
3. Nos campos de **Treino de hoje**, preencha o **Peso (kg)** e as **Reps**:
   - **Atalho rápido:** toque em **Repetir último** para copiar automaticamente todas as séries do treino anterior e ajustar só o que mudou.
   - **Mais ou menos séries:** use **+ Série** para adicionar uma linha ou **×** ao lado da série para remover.
   - **Acompanhamento automático:** o app calcula sua **carga máxima** e o **volume total** (peso × repetições) e mostra se você evoluiu em relação ao treino anterior.
   - **Anotação:** campo opcional para registrar altura do banco, pegada ou sensação da carga.
4. **Não existe botão de salvar:** tudo é gravado automaticamente enquanto você digita.

### 4. Cronômetro de descanso
Na parte inferior da tela do exercício há uma barra de **Descanso**:
- Acabou a série? Toque em **60s**, **90s**, **2m** ou **3m**.
- Precisa de mais tempo? Toque em **+15s** enquanto o relógio corre.
- O cronômetro continua contando com precisão mesmo se você bloquear a tela do celular e avisa quando o tempo termina.

### 5. Histórico e correção de datas antigas
- Dentro de qualquer exercício, toque em **Histórico** (canto superior direito).
- Todos os treinos anteriores aparecem do mais recente para o mais antigo.
- Precisa corrigir algo de outro dia? **Toque em cima do registro** para abrir aquela data e editar normalmente.

---

## Como fazer backup (não perca seus dados)

Todas as suas informações ficam salvas **somente dentro do seu celular**. Ninguém tem acesso aos seus treinos.

> **Atenção:** se você trocar de aparelho, formatar o celular ou limpar os dados do navegador (Safari/Chrome), os treinos salvos serão apagados. Faça um backup de vez em quando.

### Para salvar uma cópia:
1. Na tela inicial, toque em **Backup dos dados**.
2. Toque em **Baixar arquivo** e guarde o arquivo `.json` no seu iCloud, Google Drive ou envie para você mesmo no WhatsApp/e-mail. *(Se preferir, use **Copiar texto** e cole no app de Notas.)*

### Para restaurar em um celular novo:
1. Abra o app no novo aparelho e vá em **Backup dos dados**.
2. Toque em **Carregar arquivo** e selecione o arquivo `.json` salvo *(ou cole o texto copiado e toque em **Importar texto**)*.
3. Confirme a importação.

---

## Dúvidas rápidas

- **Precisa de internet para usar na academia?**  
  Não. Só precisa de internet na primeira vez para instalar. Depois disso funciona 100% offline.
- **Posso mandar o link para amigos? Eles vão ver meus treinos?**  
  Pode mandar à vontade! Cada pessoa tem os próprios dados salvos apenas no próprio celular.
- **E exercícios sem peso (barra fixa, flexão, abdominal)?**  
  Deixe o campo **Peso (kg)** vazio e preencha apenas as **Reps**.
- **Como recebo atualizações do app?**  
  Automaticamente. Sempre que houver melhorias e você abrir o app com internet, ele baixa a versão nova sozinho sem apagar seus treinos.

---

## Para desenvolvedores (como criar sua própria cópia)

Projeto feito em **HTML, CSS e JavaScript puros**, sem frameworks, sem build e sem servidor.

- **Repositório:** [github.com/heitorreis55/site-treino](https://github.com/heitorreis55/site-treino)
- **Arquivos principais:**
  - `index.html` — interface, estilos, lógica de treino, cronômetro e backup
  - `manifest.json` — configuração de instalação PWA
  - `sw.js` — Service Worker para funcionamento offline e atualização automática (*Network-First* para HTML)

Para hospedar sua própria versão:
1. Faça um **Fork** deste repositório no GitHub.
2. Vá em **Settings → Pages**.
3. Em **Branch**, selecione `main` (pasta `/root`) e clique em **Save**.
4. Em poucos minutos sua cópia estará no ar em `https://seu-usuario.github.io/site-treino/`.
