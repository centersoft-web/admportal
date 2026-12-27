# Editor Gráfico do Portal

Editor em HTML, CSS e JavaScript para cadastrar e atualizar informações de imóveis e inquilinos, organizar lançamentos de aluguel, condomínio e IPTU e exportar os dados em arquivos JSON criptografados.

## Funcionalidades

- Cadastro de inquilino ou empresa, descrição do imóvel, ano, situação contratual, data de atualização e observações.
- Registro de várias unidades do imóvel.
- Geração de 12 lançamentos mensais de aluguel, em conjunto para as unidades informadas.
- Geração de lançamentos mensais de condomínio por unidade.
- Geração de IPTU mensal ou em cota única, separado por unidade.
- Edição, adição e exclusão de lançamentos, incluindo valores, vencimentos, pagamentos e situação.
- Campo de IR retido na fonte nos lançamentos de aluguel.
- Cálculo de totais por categoria e total consolidado.
- Importação de arquivos `.json` e `.enc.json` e exportação de `.enc.json`.

## Utilização

1. Abra o editor no navegador, preferencialmente por HTTPS quando estiver publicado.
2. Preencha os dados cadastrais e as unidades do imóvel (uma por linha).
3. Escolha entre IPTU mensal e cota única.
4. Clique em **Gerar relações do ano**. Atenção: essa ação substitui os lançamentos existentes após confirmação.
5. Revise os valores, vencimentos, pagamentos e situações nas abas **Aluguel**, **Condomínio** e **IPTU**.
6. Informe um identificador usando apenas letras sem acento, números, hífen ou sublinhado.
7. Clique em **Baixar JSON criptografado**. Informe o nome e a descrição do imóvel, crie uma senha de pelo menos 8 caracteres e confirme-a.
8. Guarde o arquivo `.enc.json` baixado e a senha em lugares seguros. Para reabrir o cadastro, selecione o JSON no campo de arquivo e informe a senha correspondente.

### Abertura por link com identificador

Se o site estiver publicado em servidor estático, o editor também consegue buscar um JSON criptografado em `dados/IDENTIFICADOR.enc.json` quando a página é aberta com o parâmetro `?id=IDENTIFICADOR`.

Exemplo: `https://seu-dominio.exemplo/index.html?id=inquilino-01`

O arquivo precisa existir no caminho indicado. A senha do JSON ainda será solicitada.

## Publicação no GitHub Pages

O GitHub Pages usa normalmente um arquivo chamado `index.html` como entrada do site.

**Atenção:** o arquivo original `index.html` anexado está em texto HTML/JavaScript legível e **não exige senha para abrir o editor**. A senha implementada nele protege os arquivos JSON exportados, não o código nem a interface do programa.

Se você pretende exigir senha antes de exibir o programa, use o **preparador de senha** fornecido separadamente:

1. Abra localmente `Preparador.html` (a versão do preparador com mínimo de 8 caracteres).
2. Digite e confirme sua senha.
3. Use o botão para gerar o `index.html` com o editor criptografado.
4. Teste o arquivo gerado em ambiente HTTPS antes de substituí-lo no seu site.
5. Publique no GitHub Pages **somente o `index.html` criptografado**, além dos arquivos de dados que você decidiu distribuir. Não publique o preparador nem o HTML original sem criptografia.

O preparador gera um `index.html` criptografado com AES-256-GCM e chave derivada por PBKDF2-SHA-256: a senha de abertura não fica gravada no arquivo gerado. Essa proteção não substitui a autenticação por servidor. Senhas fracas podem ser alvo de tentativas de adivinhação offline. Ao publicar JSONs, lembre que os arquivos podem ser baixados por quem conhecer os endereços; a confidencialidade depende da criptografia e da força das senhas.

## Senhas e armazenamento

- A **senha de abertura do programa** (na versão criptografada) é independente das **senhas dos arquivos JSON**.
- As senhas não podem ser recuperadas a partir do sistema caso sejam esquecidas. Guarde cópias seguras dos arquivos e das credenciais.
- O editor processa os cadastros no navegador e gera downloads. Ele não funciona como banco de dados com salvamento automático no GitHub: é preciso guardar e publicar os JSONs atualizados quando necessário.
- A criptografia do editor e dos JSONs utiliza a Web Crypto API, que requer um contexto seguro compatível, como HTTPS.
- Se o HTML original já foi publicado em um repositório público, remover apenas a versão atual não elimina cópias anteriores do histórico.

## Tecnologias

- HTML5 e CSS3
- JavaScript no navegador
- Web Crypto API: AES-GCM e PBKDF2 com SHA-256
- JSON para importar e exportar cadastros

## Estrutura sugerida

```text
/
├── index.html        # Versão protegida gerada pelo preparador
├── README.md
└── dados/            # Opcional: arquivos criptografados publicados
    └── inquilino-01.enc.json
```

## Observações

O editor é uma ferramenta auxiliar de controle de lançamentos. Verifique valores e informações antes de utilizá-los em relatórios oficiais, financeiros ou contábeis.

<!-- IA-README:INICIO -->
<!-- codigo-sha256: f4e8d870c7ee0697 -->
## Documentacao automatica

### Resumo
O arquivo `index.html` implementa uma interface de autenticação em página única para um editor gráfico protegido
. O código utiliza criptografia no navegador para descriptografar conteúdo restrito mediante fornecimento de senha. A amostra fornecida pode estar incompleta.

### Funcionalidades
- **Tela de Login:** Interface centralizada para inserção de senha de acesso.
- **Descriptografia Local:** Processo de decodificação executado diretamente no cliente após validação da senha.
- **Gerenciamento de Sessão:** Inclusão dinâmica de um botão para encerrar a sessão e recarregar o estado protegido.
- **Tratamento de Erros:** Exibição de mensagens de erro para senhas incorretas ou incompatibilidade de ambiente.

### Tecnologias
- **HTML5 e CSS3:** Estruturação e estilização do painel de acesso.
- **JavaScript (ES6+):** Manipulação do DOM e lógica de eventos.
- **Web Crypto API:** Utilizada para operações criptográficas nativas no navegador.
<!-- IA-README:FIM -->
