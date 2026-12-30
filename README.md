# Lição dos Jovens — Escola Sabatina (PWA)

Versão do app para a lição dos jovens: leitura bíblica ao toque, grifos, respostas salvas, tirinha da semana, quiz com ranking e uso offline.

## Publicar no GitHub Pages
1. Crie um repositório **novo e separado** do app dos adultos (ex.: `licao-jovens`).
2. Envie **todos** os arquivos, inclusive `data/`, `tools/`, `apps-script/`, `push/` e `.github/`.
3. Settings → Pages → *Deploy from a branch* → `main` / `(root)`.
4. Settings → Actions → General → *Workflow permissions* → **Read and write**.
5. Abra `https://SEU-USUARIO.github.io/licao-jovens/` e use "Adicionar à tela inicial".

## De onde vem a lição
Do repositório Adventech/sabbath-school-lessons, pastas `src/pt/AAAA-0T-cq` (Lição dos Jovens). A semana vai de **domingo a sábado**. O app busca sozinho o trimestre novo quando ele é publicado; até lá continua mostrando o último.

## Vídeos
O vídeo da semana aparece no topo de todos os dias daquela lição. A lista automática fica em `data/videos.json`, atualizada pelo workflow quando a Adventech publica os vídeos. Semana sem vídeo mostra a capa no domingo. Vídeos precisam de internet.

Para colocar um vídeo à mão (YouTube ou `.mp4`), edite `data/videos-manual.json`; ele tem prioridade e o workflow não o apaga:

```json
{
 "2027-01-cq": {
  "1": "https://youtu.be/CODIGO_DO_VIDEO",
  "2": "https://www.youtube.com/watch?v=CODIGO_DO_VIDEO"
 }
}
```

## Ranking (planilha própria dos jovens)
1. Crie uma planilha nova em sheets.google.com.
2. Extensões → Apps Script, cole `apps-script/Code.gs` e salve.
3. Implantar → Nova implantação → App da Web. Executar como: **Eu**. Acesso: **Qualquer pessoa**.
4. Cole a URL `/exec` em `config.js`, no campo `apiUrl`.

A nota é calculada no aparelho; serve para grupos de confiança.

## Quiz com IA (opcional)
Settings → Secrets and variables → Actions → New secret `GROQ_API_KEY` (a mesma chave do outro app serve). Sem ela, o app monta um quiz automático.

## Diferenças para o app dos adultos
- Não há áudio nem capas da CPB: a página dos jovens do CPB mais informa que a versão on-line gratuita não está disponível.
- A capa é a do trimestre (Adventech) e cada lição usa sua tirinha.

## Aviso
O texto e as imagens pertencem à Associação Geral e à CPB. Verifique as condições de uso antes de divulgar publicamente.
