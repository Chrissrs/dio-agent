# Fundamentos de Segurança (Knowledge Base)

Base de conhecimento usada pelo DIO Agent para apoiar análises de vulnerabilidades e revisões de código seguro.

## SQL Injection (OWASP A03 - Injection)

- **O que é:** ocorre quando entradas do usuário são concatenadas diretamente em consultas SQL, permitindo alterar a lógica da query.
- **Risco:** bypass de autenticação, leitura indevida de dados, alteração ou exclusão de registros no banco.
- **Como corrigir:** usar sempre **consultas parametrizadas** (*prepared statements*) ou ORMs seguros. Nunca concatenar strings com dados vindos do usuário.

## Boas Práticas Essenciais

- **Validação de entrada:** tratar todo dado vindo do usuário como não confiável.
- **Princípio do menor privilégio:** a conta do banco de dados usada pela aplicação deve ter apenas as permissões mínimas necessárias.
- **Tratamento de erros:** não expor mensagens técnicas ou stack traces do banco para o usuário final.
- **Monitoramento e logs:** registrar falhas repetidas de login e erros inesperados de consulta para detecção rápida (Blue Team).
