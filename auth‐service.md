O auth-service é um microsserviço dedicado exclusivamente ao controle de acesso e identidade do sistema. Sua função é isolar toda a lógica de autenticação e autorização em um componente autônomo e escalável.

## Responsabilidades principais

- Registrar novos usuários
  - Receber dados de cadastro (e-mail, senha, perfil)
  - Validar entradas e armazenar no banco

- Autenticar credenciais
  - Verificar usuário e senha
  - Gerar e assinar token JWT

- Gerenciar sessões via JWT
  - Emitir tokens de acesso e refresh, se aplicável
  - Validar e decodificar tokens em cada requisição

- Proteger endpoints downstream
  - Injetar filtros de segurança no Spring Security
  - Rejeitar requisições sem token válido ou com permissões insuficientes

## Por que isolar em um microsserviço?

- Desacoplamento: muda a responsabilidade de autenticar do app principal, facilitando manutenção.
- Escalabilidade: pode aumentar só as réplicas do auth-service quando o volume de login crescer.
- Segurança: concentra regras de autorização, reduzindo superfície de ataque em outros serviços.
- Reuso: diferentes clients (frontend web, mobile, APIs) podem consumir o mesmo serviço de auth

## Padrões e práticas adotadas

- Comunicação via HTTP REST
- Tokens JWT stateless para não precisar de sessão no servidor
- Configuração de CORS e rate-limit para proteger endpoints
- Container Docker para deploy uniforme
