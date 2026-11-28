# Bosque — Cronograma de Estudos

App instalável pelo navegador (PWA), que funciona sem internet depois do primeiro carregamento.

## Publicar no GitHub Pages

1. Crie um repositório (ex.: `bosque`). No GitHub Free, o Pages exige repositório **público**.
2. Descompacte o `.zip`. Em **Add file → Upload files**, envie **os arquivos de dentro da pasta `bosque`** (o `Codigo.gs` não precisa ir: ele é colado na planilha) (o `index.html` deve ficar na raiz do repositório). Confirme em **Commit changes**.
3. Em **Settings → Pages → Build and deployment**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
4. Aguarde a publicação. O endereço aparece na mesma tela, em geral `https://SEU-USUARIO.github.io/bosque/`.

## Instalar no celular

- **Android (Chrome):** abra o endereço → menu ⋮ → **Instalar app** (ou **Adicionar à tela inicial**).
- **iPhone (Safari):** abra o endereço → **Compartilhar** → **Adicionar à Tela de Início**.

Instale **antes** de começar a marcar metas e use sempre o ícone instalado. No iPhone, o app instalado pode não enxergar os dados gravados no Safari.

Abra o app uma vez com internet antes de usá-lo offline.

## Sincronização com planilha do Google

### 1. Preparar a planilha
1. No computador, crie uma planilha em branco no Google Drive (ex.: `Bosque — dados`). **Não a compartilhe.**
2. Na planilha: **Extensões → Apps Script**. Apague o conteúdo do editor, cole todo o arquivo `Codigo.gs` e salve.
3. No alto do editor, escolha a função **`configurar`** e clique em **Executar**. Autorize o acesso quando solicitado (o script é seu e pede acesso a esta planilha).
4. No **Registro de execução**, copie a chave exibida e guarde-a em um gerenciador de senhas.

### 2. Publicar o script
1. **Implantar → Nova implantação** → tipo **App da Web**.
2. **Executar como:** Eu. **Quem pode acessar:** Qualquer pessoa (a opção que não exige login).
3. Clique em **Implantar** e copie o endereço do app da Web, terminado em **`/exec`**.

### 3. Conectar os aparelhos
No app: **Ajustes → Sincronização com planilha do Google** → cole o endereço e a chave → **Conectar**.
Conecte primeiro o aparelho que tem o seu progresso. Depois, os demais.

### Como funciona
- O app sincroniza ao abrir, ao alternar para ele, poucos segundos depois de uma alteração, quando a internet volta e a cada minuto enquanto está visível. Fechado, não sincroniza.
- Antes de trocar de aparelho, espere aparecer **Sincronizado às HH:MM**.
- Alterações independentes são combinadas. Quando não é seguro combinar, o app pede que você escolha uma versão e guarda a outra no aparelho (somente a do último conflito).
- A aba **Bosque_dados** guarda os dados do app: **não a edite, ordene ou exclua**. A coluna A é a versão atual; a B, a imediatamente anterior.
- A aba **Concluídas** é só para consulta e é reescrita a cada gravação. **Alterações feitas na planilha não são levadas para o app.** Não guarde anotações suas nessa aba.

### Segurança
- "Qualquer pessoa" permite chamar o endereço sem login; o script só entrega ou grava dados para quem informar a chave. Quem tiver **o endereço e a chave** consegue ler e alterar o cronograma. Trate os dois como sigilosos.
- Quem puder editar a planilha ou o projeto do script pode ver ou alterar os dados. Não dê esse acesso a terceiros.
- Endereço e chave ficam gravados, sem criptografia própria do app, no navegador de cada aparelho. Não entram nos backups. Páginas publicadas no mesmo endereço `SEU-USUARIO.github.io` compartilham esse armazenamento.
- Perdeu um aparelho ou vazou a chave? No editor, execute **`trocarChave`**, copie a nova chave e reconecte os aparelhos. A troca vale de imediato.
- Para desligar o acesso: **Implantar → Gerenciar implantações → Arquivar**.

### Se mudar o `Codigo.gs`
**Implantar → Gerenciar implantações → editar → Versão: Nova versão → Implantar**. Assim o endereço é mantido.

## Backup
**Ajustes → Baixar backup**. Restaurar **substitui** os dados; com a sincronização ligada, a substituição alcança os outros aparelhos. Limpar os dados do navegador ou desinstalar o app pode apagar os dados locais, o endereço e a chave. Não envie backups ao repositório do app.

## Atualizar o app
Faça um backup, substitua os arquivos no repositório do app e reabra o app com internet. Não mude o nome do repositório nem o endereço sem backup.
