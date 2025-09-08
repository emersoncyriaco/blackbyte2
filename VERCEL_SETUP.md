# Configuração do Vercel

## Variáveis de Ambiente Necessárias

Configure as seguintes variáveis de ambiente no painel do Vercel:

### Obrigatórias:
```
DATABASE_URL=postgresql://neondb_owner:npg_R7GZwki5DJWe@ep-ancient-firefly-adsqomiy-pooler.c-2.us-east-1.aws.neon.tech/neondb?sslmode=require&channel_binding=require
SESSION_SECRET=sua-chave-super-secreta-64-caracteres-aqui
```

### Opcionais:
```
NODE_ENV=production
```

## ⚠️ IMPORTANTE: SESSION_SECRET

A variável `SESSION_SECRET` é **OBRIGATÓRIA** e deve ser uma string de pelo menos 32 caracteres. Exemplo:
```
SESSION_SECRET=minha-chave-super-secreta-para-sessoes-64-caracteres
```

## Como configurar no Vercel:

1. Acesse o painel do Vercel
2. Vá para o seu projeto
3. Clique em "Settings"
4. Clique em "Environment Variables"
5. Adicione cada variável com o valor correspondente
6. Faça o redeploy do projeto

## Problemas Comuns:

### Erro 500: INTERNAL_SERVER_ERROR
- Verifique se todas as variáveis de ambiente estão configuradas
- Verifique se a `DATABASE_URL` está correta
- Verifique se a `SESSION_SECRET` está definida

### Problemas de Sessão
- As sessões são armazenadas no banco de dados PostgreSQL
- Certifique-se de que a tabela `sessions` existe no banco
- Para desenvolvimento local, use um `SESSION_SECRET` diferente

## Testando a API:

1. Acesse `/api/health` para verificar se a API está funcionando
2. Teste o login em `/api/auth/login`
3. Verifique os logs no painel do Vercel para erros específicos
