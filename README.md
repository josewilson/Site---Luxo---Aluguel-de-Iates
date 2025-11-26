# Luxo - Aluguel de Iates

Site estático para apresentação de frota, destinos e tripulação de iates de luxo.

## Páginas
- `index.html` — landing page com destaques, destinos e frota.
- `aluguel.html` — tipos de iates com descrições.
- `destinos.html` — roteiros e destinos.
- `tripulacao.html` — equipe, serviços e acomodações.
- `contato.html` — formulário de contato.
- `admin.html` / `mensagens.html` — páginas administrativas (mock).

## Stack e Ferramentas
- HTML5, CSS3 (arquivo `css/default.css`), imagens locais.
- Sem dependências de build; roda direto no navegador.
- Fonte: Google Fonts (Open Sans).

## Execução local
1. Clone o repositório:
   ```bash
   git clone https://github.com/josewilson/Site---Luxo---Aluguel-de-Iates.git
   cd <nome-repo>
Abra index.html no navegador ou sirva com um servidor simples:
Python: python -m http.server 8000
Node: npx serve .
Powershell: Start-Process http://localhost (line 8000)
Estrutura
css/default.css — estilos globais.
images/ — assets de imagens.
js/ — scripts (se adicionados futuramente).
Páginas HTML na raiz.
Ajustes e APIs
Projeto não consome APIs externas atualmente.
Caso inclua envio de formulários, configure endpoint ou serviço (ex.: Formspree/Backend próprio) e atualize action/method no contato.html.
Notas de UX/UI
Laterais com degradê suave azul, mantendo cores internas originais.
Textos personalizados para seções de Tripulação, Aluguel de Iates, Destinos e Nossa Frota.
Scripts úteis
Servir localmente (Python): python -m http.server 8000
Verificar encoding/acentos (Windows): garanta salvar arquivos em UTF-8.
Próximos passos
Ajustar encoding para UTF-8 e revisar acentuação nos arquivos.
Opcional: adicionar favicon correto e otimizar imagens.
Implementar integração real para formulário de contato.



