# Web Denúncia SP: redesign acessível
Protótipo acadêmico (UC Acessibilidade Digital, UNIFESP), de Laura T. Barbosa e Lidyane P. Küster. Não é o serviço oficial e não envia dados.

## Telas
T1 entrada, T2A e T2B triagem, T3 tipos de crime, T4 local da ocorrência. A etapa 2 é só estrutura.

## Correções do relatório E3
- A01, A04, A14, A15: botões nativos, foco de 3 px e grade que quebra linha.
- A02: endereços da ocorrência como botões de opção (a lista do denunciado ainda não existe).
- A03: barra com aria-expanded.
- A05, A06, A11, A13: erros no campo e em resumo, colar liberado, obrigatórios e dicas visíveis.
- A07 a A10, A12: contraste, texto alternativo, um h1 por tela, tudo em pt-BR.

Pendente: testar com teclado, leitor de tela, zoom 200% e 400% e pessoas com deficiência. Não há certificação de conformidade.

## Rodar e publicar
`npm install`, `npm run dev`, `npm run build`. Na Vercel: preset Vite, saída `dist`. Rotas por hash dispensam vercel.json.
