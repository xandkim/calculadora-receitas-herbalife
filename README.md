# Calculadora de Receitas Herbalife — Hype Point Club

Calculadora de receitas, custos, lucro, margem, markup e PV dos produtos do Hype Point Club (Av. Paulista, 1159, cj. 201, São Paulo).

- **Site ao vivo:** https://calculadorahbl.xandkim.workers.dev
- **3 receitas:** SHAKE + HYPE, ACESSO SIMPLES, CR7 HYPE DRINK
- **78 insumos** (Herbalife / Mercado / Embalagens), preços por faixa de desconto (25%, 35%, 42%, 50%) e por estado (27 UFs, tabelas sincronizadas do HerbaSis)
- **Nutrição** refeita a partir dos rótulos oficiais (planilha "Base Nutricional de Rótulos", padrão ANVISA RDC 429)
- **Sincronização com o HerbaSis** em um clique, pela tabela de fracionados (https://herbasis.com.br/tabela_fracionados/)
- **Simulador de vendas** na aba Calcular (vendas/dia, dias, lucro, receita e PV projetados)
- **Nutrição:** adicione tabelas por foto do rótulo (OCR com confirmação), descrição simples ou consulta à tabela TACO
- **Receitas editáveis:** editar, duplicar, excluir e compartilhar no WhatsApp já formatado
- **PWA instalável** (ícone: calculadora com as três folhas, laranja #ff5406 / verde #00b33f)

## Arquivos

- `index.html` — aplicativo completo (página única autocontida)
- `icon-192.png` / `icon-512.png` — ícones do aplicativo
- `manifest.webmanifest` — manifesto PWA

## Deploy

O site ao vivo é um Worker de Static Assets no Cloudflare (`calculadorahbl`). Para atualizar, suba os arquivos via Direct Upload de assets (sessão de upload + PUT no Worker) — não há build.
