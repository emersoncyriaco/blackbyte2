# 🚀 Fórum BlackByte

Um fórum moderno e completo para discussões sobre BlackByte e Marketing Digital, construído com React, TypeScript, Express e PostgreSQL.

## ✨ Características

- 🔐 **Autenticação Local**: Sistema de login/cadastro simples e seguro
- 💬 **Fóruns e Posts**: Criação e gerenciamento de discussões
- 👥 **Sistema de Usuários**: Roles (membro, vip, moderador, admin)
- 📎 **Anexos**: Upload de imagens e vídeos
- 🎨 **UI Moderna**: Interface responsiva com Tailwind CSS
- 🚀 **Deploy Ready**: Configurado para Vercel e Neon

## 🛠️ Tecnologias

### Frontend
- **React 18** com TypeScript
- **Vite** para build
- **Tailwind CSS** para estilização
- **Radix UI** para componentes
- **React Query** para gerenciamento de estado
- **Wouter** para roteamento

### Backend
- **Express.js** com TypeScript
- **Drizzle ORM** para banco de dados
- **PostgreSQL** (Neon)
- **bcryptjs** para hash de senhas
- **express-session** para sessões

## 🚀 Deploy Rápido

### 1. Clone o repositório
```bash
git clone https://github.com/seu-usuario/forum-blackbyte.git
cd forum-blackbyte
```

### 2. Instale as dependências
```bash
npm install
```

### 3. Configure as variáveis de ambiente
Crie um arquivo `.env` na raiz do projeto:
```env
DATABASE_URL=postgresql://usuario:senha@host:porta/database
SESSION_SECRET=sua-chave-super-secreta-64-caracteres
NODE_ENV=development
```

### 4. Configure o banco de dados
```bash
npm run db:setup
```

### 5. Execute em desenvolvimento
```bash
npm run dev
```

## 🌐 Deploy no Vercel

### 1. Configure as variáveis de ambiente no Vercel:
- `DATABASE_URL`: String de conexão do PostgreSQL (Neon)
- `SESSION_SECRET`: Chave secreta para sessões (mínimo 32 caracteres)

### 2. Deploy
```bash
npm run vercel-build
vercel --prod
```

### 3. Configure o banco de dados
Após o deploy, execute:
```bash
npm run db:setup
```

## 📁 Estrutura do Projeto

```
blackbyte/
├── client/                 # Frontend React
│   ├── src/
│   │   ├── components/     # Componentes reutilizáveis
│   │   ├── pages/          # Páginas da aplicação
│   │   ├── hooks/          # Hooks customizados
│   │   └── lib/            # Utilitários
├── server/                 # Backend Express
│   ├── routes.ts           # Rotas da API
│   ├── localAuth.ts        # Autenticação local
│   ├── storage.ts          # Camada de dados
│   └── session.ts          # Configuração de sessões
├── shared/                 # Código compartilhado
│   └── schema.ts           # Schemas do banco
└── api/                    # Handler do Vercel
    └── handler.ts          # Função serverless
```

## 🔧 Scripts Disponíveis

- `npm run dev` - Executa em modo desenvolvimento
- `npm run build` - Build para produção
- `npm run db:setup` - Configura o banco de dados
- `npm run db:push` - Executa migrações do banco

## 🎯 Funcionalidades

### Autenticação
- ✅ Login com email/senha
- ✅ Cadastro de novos usuários
- ✅ Sessões seguras
- ✅ Logout

### Fóruns
- ✅ Criação de fóruns (admin/moderador)
- ✅ Posts com anexos
- ✅ Sistema de respostas
- ✅ Busca de conteúdo

### Usuários
- ✅ Perfis de usuário
- ✅ Sistema de roles
- ✅ Moderação de usuários
- ✅ Upload de avatar

## 🔒 Segurança

- Senhas criptografadas com bcrypt
- Sessões seguras com cookies httpOnly
- Validação de dados com Zod
- Proteção contra SQL injection (Drizzle ORM)
- CORS configurado

## 📝 Licença

MIT License - veja o arquivo [LICENSE](LICENSE) para detalhes.

## 🤝 Contribuição

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📞 Suporte

Se você encontrar algum problema ou tiver dúvidas, abra uma [issue](https://github.com/seu-usuario/forum-blackbyte/issues).

---

Feito com ❤️ para a comunidade BlackByte

