# Flask TOTP Authentication

Aplicação web demonstrativa de autenticação multifator (MFA), desenvolvida com Python e Flask.

O projeto implementa autenticação por senha combinada com códigos temporários TOTP (*Time-based One-Time Password*), utilizando aplicativos autenticadores compatíveis.

**Status: protótipo educacional. Não recomendado para uso em produção.**

## Sobre o projeto

O objetivo é explorar a implementação de uma segunda etapa de autenticação em aplicações web.

O sistema permite cadastrar usuários, gerar códigos QR para configuração do autenticador, validar códigos temporários e acessar uma área protegida após a conclusão do login.

Também inclui um painel com estatísticas demonstrativas sobre usuários e acessos.

## Tecnologias

| Tecnologia | Aplicação |
|---|---|
| Python | Desenvolvimento back-end |
| Flask | Rotas, sessões e autenticação |
| PyOTP | Geração e validação TOTP |
| Werkzeug | Hash e verificação de senhas |
| qrcode | Provisionamento por QR Code |
| HTML e CSS | Interface web |
| Gunicorn | Servidor WSGI |
| Render | Configuração de implantação |

## Funcionalidades

- Cadastro de usuários com senhas armazenadas por hash.
- Geração de segredo TOTP individual.
- Configuração de autenticador via QR Code.
- Login com usuário e senha.
- Validação de código temporário como segunda etapa.
- Proteção de acesso à rota do dashboard.
- Encerramento de sessão.
- Estatísticas básicas de autenticação.
- Endpoint demonstrativo `/api/stats`.

## Estrutura

```text
mfa-test/
├── app.py
├── requirements.txt
├── render.yaml
├── static/
│   └── styles.css
├── templates/
└── README.md
```

## Como executar

Clone o repositório:

```bash
git clone https://github.com/Biieru/mfa-test.git
cd mfa-test
```

Crie um ambiente virtual:

```bash
python -m venv .venv
```

Ative o ambiente no Windows:

```bash
.venv\Scripts\activate
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

Configure uma chave secreta para a sessão Flask.

Exemplo com PowerShell:

```powershell
$env:APP_SECRET = python -c "import secrets; print(secrets.token_hex(32))"
```

Execute:

```bash
python app.py
```

A aplicação utiliza a porta 5000 por padrão.

Acesse `http://localhost:5000`.

## Fluxo de autenticação

1. O usuário realiza seu cadastro.
2. A aplicação gera um segredo TOTP.
3. Um QR Code permite configurar o aplicativo autenticador.
4. O usuário informa suas credenciais na tela de login.
5. A aplicação solicita um código temporário.
6. Após a validação do TOTP, a sessão recebe autorização para acessar o dashboard.

## Limitações de segurança

Este projeto foi desenvolvido como exercício de implementação de MFA e ainda apresenta limitações importantes.

**Armazenamento temporário:** os usuários, segredos TOTP e estatísticas são mantidos em memória e perdidos quando o processo é reiniciado.

**Ambiente de demonstração:** o código contém uma conta de exemplo e configurações que precisam ser removidas ou protegidas antes de qualquer implantação pública.

**Proteções ausentes:** não há limitação de tentativas de login, persistência segura de usuários ou controle de acesso adequado para todas as informações estatísticas.

**Configuração de desenvolvimento:** a execução direta utiliza o depurador Flask.

Por esses motivos, a aplicação não deve ser utilizada para autenticar usuários reais nem armazenar informações sensíveis.

## Melhorias planejadas

- Persistência de usuários em banco de dados.
- Proteção dos segredos TOTP em armazenamento seguro.
- Limitação de tentativas de autenticação.
- Remoção das credenciais demonstrativas.
- Desativação do modo debug.
- Proteção do endpoint de estatísticas.
- Implementação de testes automatizados.
- Revisão do controle de acesso ao dashboard.

## Aprendizados

- Autenticação multifator baseada em TOTP.
- Gerenciamento de sessões Flask.
- Armazenamento de senhas por hash.
- Integração com aplicativos autenticadores.
- Desenvolvimento de rotas protegidas.
- Identificação de riscos em aplicações de autenticação.

## Autor

**Gabriel Coelho de Araújo**

[GitHub](https://github.com/Biieru)

**Python · Flask · TOTP · Authentication · Web Security**
