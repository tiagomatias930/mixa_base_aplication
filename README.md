# mixa_base_aplication

Aplicação bancária mobile-first (PWA) para gerir saldo, pagamentos, transferências, cartões e suporte via assistente IA.  
## Funcionalidades 
- Dashboard de início com saldo e ações rápidas
- Pagamentos e Transferências (formularios + histórico)
- Assistente IA integrado via endpoint seguro (/api/gemini)
- Gestão de Cartões com visualização de cartões e adicionar novo cartão
- Perfil, suporte e logout na tela "Mais"
## Tech stack 
- Frontend: React-native + Vite, Tailwind CSS, Heroicons
- API IA: função serverless (Vercel) usando @google/genai
- Package manager: pnpm
