ATIVIDADE: DESEMPENHO WEB (preload, prefetch e dns-prefetch)

PASTAS
- sem-otimizacao/  site sem nenhuma dica de carregamento.
- com-otimizacao/  o mesmo site com:
    preload       style.css, script.js e a fonte Roboto (fonts/roboto-latin-400-normal.woff2)
    prefetch      saibamais.html (somente na pagina inicial)
    dns-prefetch  fonts.googleapis.com e fonts.gstatic.com (Google Fonts)

Entre as duas pastas, so index.html e saibamais.html sao diferentes.
style.css, script.js e fonts/ sao iguais.

COMO ABRIR
1. Dentro desta pasta, rode:  python -m http.server 8000
2. Acesse:
   http://localhost:8000/sem-otimizacao/
   http://localhost:8000/com-otimizacao/

COMO MEDIR
Siga a secao "Como medir" do relatorio:
F12 > aba Network > Disable cache > Throttling (Fast 4G ou Slow 4G) > Ctrl+Shift+R.
O rodape de cada pagina tambem mostra DOMContentLoaded, Load e o download da
fonte Roboto, e o Console lista os arquivos na ordem em que comecaram.

OBSERVACAO
As paginas carregam a fonte Poppins (titulos) do Google Fonts, entao precisam de
internet. Sem internet, o site abre normalmente com a fonte de reserva.
