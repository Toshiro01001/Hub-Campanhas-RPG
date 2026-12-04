# Menu de Campanhas de RPG

O menu principal das minhas campanhas de RPG: cada campanha é uma carta numa sala escura, com a música dela. Escolheu, entrou.

![A Sala das Campanhas no computador](docs/sala.jpg)

| Abertura | Celular |
|---|---|
| ![Abertura em tela de tubo](docs/abertura.jpg) | ![A sala no celular](docs/celular.jpg) |

## Como funciona

- **Abertura.** O navegador só libera som depois de um gesto, então o site abre numa tela de tubo com "Pressione qualquer tecla" (no celular, "Toque para começar"). "Entrar sem som" desliga o som e isso fica lembrado neste aparelho; com o som desligado a abertura não aparece.
- **A sala.** As cartas ficam em roda sobre um espelho d'água, com brasas no ar. A carta da frente é a campanha escolhida: a sala pega a cor dela, a música dela toca e o painel mostra sistema, lugar e ano.
  - Para trocar de campanha: arraste a roda, use as setas do teclado, os pontos ou as setas da tela, ou clique numa carta do lado.
  - Para entrar: clique na carta da frente, no botão "Jogar" (ou "Votar") ou aperte Enter. Campanha "Em breve" ou "Finalizada" sem site não leva a lugar nenhum: o painel só balança.
- **A lista.** É a versão parada, com as campanhas em quadros. Ela entra sozinha quando o aparelho não tem WebGL, quando "reduzir movimento" está ligado ou quando a sala fica lenta (a escolha fica guardada por 7 dias). O botão "Lista" / "Sala" no topo troca na hora. Na lista, pelo celular, o 1º toque escolhe a campanha e toca a música e o 2º toque entra.
- **Som.** O botão do topo liga e desliga música e efeitos (lembrado neste aparelho, chave `hub-som`). Cada música volta de onde parou. O site lembra a última campanha escolhida (chave `hub-ultima`).

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `dados.js` | A lista das campanhas. Para trocar nome, cor, link, estado, música ou as linhas de informação, edite só ele. A ordem das cartas é a ordem da lista |
| `index.html`, `assets/` | O menu, já compilado (React e three.js). Não edite à mão |
| `fonts/` | A letra Archivo, servida do próprio site |
| `img/` | Os símbolos das campanhas em SVG e, em `img/marca/`, a assinatura M1L! e RTJ |
| `musica/` | Uma faixa por campanha (MP3). Trocar a música = substituir o arquivo com o mesmo nome |
| `enquete.html`, `enquete.js`, `style.css`, `config.js` | A página das enquetes. O `?e=` do endereço escolhe qual abre |
| `vendor/firebase/` | Cópia local do Firebase, usada só pela enquete |
| `assinatura.js` | O RTJ vivo da assinatura na página da enquete |
| `licencas/` | As licenças das bibliotecas e da fonte |

Campos do `dados.js`: `estado: 'jogar'` abre `url`; `'enquete'` abre a página da enquete; `'breve'` e `'finalizada'` não têm link. `emBreve: true` põe o selo "Em breve" numa campanha que já tem site, sem tirar o link. `selo`, `estadoTexto`, `botao`, `subtitulo` e `descricao` são opcionais.

## De onde vem o menu compilado

A fonte do menu fica no meu repositório privado `mil-e-uma-linhas-conteudo`, em `vitrines-fonte/hub-campanhas/`. Lá, `node publicar.mjs` compila e copia `index.html`, `assets/`, `fonts/`, `img/marca/` e `og.jpg` para cá. O comando não mexe em `dados.js`, nas músicas, nos símbolos nem na enquete.

A sala parte da seção Mirror Hall, do GetLayers, e o brilho da carta da frente vem da Holo Trading Card, do ProfitizeBuild. A abertura em tela de tubo e as brasas são programas meus.

Para testar a sala num computador lento, abra o site com `?sala=1` no endereço: ela fica ligada mesmo que o fiscal de fluidez quisesse passar para a lista.

## Enquetes

- `enquete.html?e=ecos-horror`: Ecos do Horror (sistema de RPG e reboot). Sem `?e=`, abre esta.
- `enquete.html?e=os-outros`: Os Outros, campanha finalizada (querem uma continuação?).
- Nova enquete: um item em `ENQUETES` (enquete.js) e o bloco dela nas regras do Realtime Database, no console do Firebase.
- Com Firebase configurado: login anônimo, um voto por navegador, dá para mudar o voto, resultado ao vivo depois de votar.
- Sem Firebase (`config.js` com `null`): modo local, o voto fica só no aparelho de quem votou.

Para zerar uma enquete: Realtime Database, apagar o nó `hub/enquetes/ecosDoHorror/votos` ou `hub/enquetes/osOutros/votos`.

## Segurança

- As duas páginas têm política de segurança (CSP): só carregam programa, estilo, fonte e imagem do próprio site. A enquete conversa só com o Firebase.
- A chave do Firebase em `config.js` é pública por natureza. Quem protege os votos são as regras do Realtime Database e o login anônimo.
- Nenhuma fonte ou biblioteca vem de outro endereço.

## Limites conhecidos

- "Um voto por navegador": quem abrir em aba anônima ou em outro aparelho vota de novo. O nome é declarado pela própria pessoa.
- As regras do Firebase publicadas não estão guardadas neste repositório.

---

Desenvolvido por Rodrigo Terroso Junior. O Claude, da Anthropic, foi usado como ferramenta durante o desenvolvimento.
