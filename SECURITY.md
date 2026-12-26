# Política de Segurança e Privacidade — INSS Extractor by FonCK

Este projeto é **open source (licença MIT)** e foi construído sob o princípio de **privacidade local por padrão (*local-first*)**.

## Garantias de Arquitetura

1. **Execução 100% local no navegador**
   - A extensão não possui backend, servidor de coleta, banco de dados ou telemetria/analytics.
   - Todas as bibliotecas (incluindo `vendor/pdf-lib.min.js`) são empacotadas localmente dentro do próprio `.zip`, sem carregamento de código remoto próprio. A única exceção é o script oficial do reCAPTCHA do Google, que o próprio Meu INSS usa e que a extensão carrega caso a página ainda não o tenha carregado.

2. **Permissões mínimas (`manifest.json`)**
   - `permissions`: apenas `downloads` (para salvar PDFs, imagens e planilhas na pasta `Downloads/Contratos INSS/`) e `storage` (apenas para lembrar a preferência de tema Claro/Escuro).
   - `host_permissions`: estritamente restrito aos domínios oficiais do INSS:
     - `https://meu.inss.gov.br/*`
     - `https://vip-pmeuinss-api.inss.gov.br/*`
     - `https://vip-pmeuinss-arq.inss.gov.br/*`
   - Nenhuma permissão ampla (`<all_urls>`, `tabs`, `cookies`, `history` ou `clipboardRead`) é solicitada.

3. **Zero captura de senhas ou burla de autenticação**
   - A extensão **nunca** solicita, lê, grava ou transmite senhas do `gov.br`.
   - O login e a autenticação em dois fatores (2FA) são feitos exclusivamente pelo próprio usuário na interface oficial do `meu.inss.gov.br`.
   - **reCAPTCHA invisível:** na consulta do Extrato de Pagamento, o Meu INSS pode exigir um token do reCAPTCHA invisível, que não mostra desafio nem pede clique. A extensão solicita esse token pelo script oficial da página, de forma automática, a cada consulta.
   - **reCAPTCHA com desafio visível:** a extensão não tenta resolver. Ela interrompe o extrato e pede que o usuário conclua a verificação no site.
   - A comunicação entre os mundos `MAIN` (`page-bridge.js`) e `ISOLATED` (`content.js`) valida estritamente `event.source === window` e `event.origin === window.location.origin`.

4. **Uso responsável e LGPD**
   - Os arquivos extraídos contêm dados pessoais/previdenciários do titular e ficam salvos apenas localmente na pasta `Downloads` do computador em uso.
   - Quem utiliza a extensão em escritório deve contar com autorização/procuração do cliente e cumprir a Lei Geral de Proteção de Dados (Lei nº 13.709/2018).

5. **Uso da sessão do usuário**
   - Depois do login, a extensão usa o token de sessão que o próprio Meu INSS mantém no navegador para consultar, em nome do usuário, os mesmos serviços que o site consulta.
   - Esse token fica apenas no navegador: é enviado somente aos servidores do INSS e não é gravado em arquivo, exibido nem compartilhado com terceiros.
   - A extensão acessa só os dados da conta que o usuário abriu. Quando a sessão expira, é preciso fazer login de novo.
   - Projeto independente, sem vínculo com o INSS ou a Dataprev.

## Reportar vulnerabilidades

Encontrou qualquer problema de segurança? Abra uma issue ou entre em contato diretamente via GitHub (`https://github.com/Gabriel-FonCK/inss-extractor-by-fonck`) ou LinkedIn (`https://www.linkedin.com/in/fonck`).
