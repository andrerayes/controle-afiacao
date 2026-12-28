# Sincronizar com a planilha do SharePoint

O app envia os dados do tablet para a planilha (só nesse sentido). Funciona na versão HTML (navegador / app instalado pelo Chrome). Na versão APK esta função fica oculta.

## 1. Preparar a planilha (uma vez)
1. Abra o "Controle de perfuração.xlsx" e deixe uma aba para os bits e outra para as hastes.
2. Em cada aba, selecione os dados (com a linha de títulos) e use **Inserir > Tabela** (Ctrl+T), marcando "Minha tabela tem cabeçalhos".
3. Dê um nome a cada tabela em **Design da Tabela > Nome da Tabela** (ex.: TabBits e TabHastes).
4. A tabela dos bits precisa ter **22 colunas** e a das hastes **23 colunas**, na mesma ordem dos CSVs exportados pelo app.
5. O app só escreve nas colunas que ele preenche. As demais (Meta, Aproveitamento, Preço, Custo/m, Custo/h etc.) e as fórmulas delas não são alteradas.
6. Faça os primeiros testes numa **cópia** da planilha.

## 2. Registrar o app no Microsoft Entra (uma vez)
1. Entre em https://entra.microsoft.com (ou portal.azure.com) com a conta da empresa.
2. **Identidade > Aplicativos > Registros de aplicativo > Novo registro**.
3. Nome: Controle de Afiação. Tipo de conta: "Somente este diretório organizacional".
4. URI de redirecionamento: plataforma **Aplicativo de página única (SPA)** e o endereço que aparece no app, em Histórico > "Sincronizar com planilha do SharePoint" > "Endereço de retorno".
   Cadastre também a versão com `index.html` no fim e a sem (por exemplo `https://seunome.github.io/controle-afiacao/` e `https://seunome.github.io/controle-afiacao/index.html`), porque o endereço muda se o app for aberto pelo ícone instalado.
5. **Permissões de API > Adicionar uma permissão > Microsoft Graph > Permissões delegadas**: `Files.ReadWrite` e `offline_access` (não precisa de administrador para arquivos do seu próprio OneDrive). Se o login pedir aprovação de administrador, mude no app o campo "Permissão" para "Ampla" e adicione também `Files.ReadWrite.All` no registro; se ainda assim pedir administrador, essa via depende da TI.
6. Copie o **ID do aplicativo (cliente)**. O ID do diretório (locatário) é opcional.

## 3. Configurar no tablet
1. Abra o app > Histórico (dos bits) > "Sincronizar com planilha do SharePoint".
2. Preencha: Client ID, link da planilha (o link de compartilhamento do SharePoint) e o nome das duas tabelas.
3. Toque em **Entrar na Microsoft** e faça o login. O app volta sozinho.
4. Toque em **Testar conexão**: o app lista as abas e as tabelas encontradas.
5. Toque em **Sincronizar com a planilha**.
Depois disso o envio é automático, alguns segundos depois de cada registro, quando houver internet. Se ficar sem internet, o app guarda o que falta e reenvia quando a conexão voltar.

## Como as linhas são encontradas
- Bits: pela coluna 3 (identificação do bit, ex.: 257F). Se já existe, a linha é atualizada; se não, entra uma linha nova.
- Hastes: pelas colunas 3 e 4 (Jogo + ID, ex.: 1226-S-A e 7).
- As colunas preenchidas pelo app são sobrescritas a cada envio. Se alguém corrigir à mão uma dessas colunas na planilha, o próximo envio volta ao valor do app.

## Observações
- O login Microsoft expira depois de cerca de um dia sem uso; é preciso tocar em "Entrar na Microsoft" de novo.
- Todos que forem sincronizar precisam ter acesso de edição ao arquivo no SharePoint.
- As datas são enviadas como aaaa-mm-dd e o Excel as converte. Confira a formatação da coluna na primeira vez.
