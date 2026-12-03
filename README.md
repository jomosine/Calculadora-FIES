# Calculadora Inteligente FIES — Mota Neto Sistemas Inteligentes

Aplicação web *single-file* voltada à simulação preliminar de revisão contratual do FIES, enquadramento no **Desenrola FIES**, restituição de **Seguro Prestamista** e readequação pela **Lei do Superendividamento (Lei nº 14.181/2021)**.

## Módulos

1. **Revisão & Desenrola FIES** — Substituição da Tabela Price por Juros Simples (Método Gauss / expurgo de anatocismo), cálculo de descontos conforme Resolução CG-FIES nº 55/2023, memória de cálculo mês a mês e exportação em `.csv`.
2. **Seguro Prestamista** — Apuração de cobrança indevida (venda casada, art. 39, I do CDC) com devolução em dobro (art. 42 do CDC) e atualização monetária (IPCA + juros).
3. **Superendividamento** — Análise de comprometimento de renda, preservação do mínimo existencial (Decreto nº 11.567/2023) e apuração de valores pagos em excesso nos últimos 5 anos.
4. **Resumo & Gráficos** — Painel consolidado com gráficos comparativos em SVG, resumo formatado para WhatsApp e parecer técnico preliminar para impressão/PDF.

## Recursos

- **Modo Escuro e Modo Claro** com alternância rápida.
- **Casos Salvos locais** armazenados no navegador (`localStorage`), com busca e backup `.json`.
- **Exportação** para Parecer Técnico (PDF/impressão), WhatsApp e planilha `.csv`.

## Como executar localmente

Você pode abrir o arquivo [`index.html`](./index.html) diretamente no navegador ou iniciar um servidor HTTP local na pasta do projeto:

```bash
npx serve .
```

Ou com Node.js nativo:

```bash
node -e "const http=require('http'),fs=require('fs'),path=require('path');http.createServer((req,res)=>{res.writeHead(200,{'Content-Type':'text/html; charset=utf-8'});fs.createReadStream(path.join(process.cwd(),'index.html')).pipe(res);}).listen(8080,()=>console.log('http://localhost:8080'));"
```
