# Menu de Campanhas de RPG

Site estático em GitHub Pages que funciona como menu principal das campanhas de RPG. Tem também uma página de enquetes.

## Como este projeto funciona

- Leia o `README.md`. O menu é feito em React com three.js e chega aqui já compilado: `index.html` carrega o programa e o estilo de `assets/` (arquivos compilados, não edite à mão). A fonte fica no repositório privado `mil-e-uma-linhas-conteudo`, em `vitrines-fonte/hub-campanhas/`, e `node publicar.mjs` compila e copia para cá.
- Para trocar nome, cor, link, música ou estado de uma campanha, edite só `dados.js`. Ele fica fora do programa compilado de propósito.
- `enquete.html`, `enquete.js` e `style.css` atendem todas as enquetes pelo `?e=`. Uma enquete nova também exige o bloco dela nas regras do Firebase. O Firebase vem de `vendor/firebase/`, não de outro endereço.
- A música depende de um gesto do usuário, por isso existe a tela de abertura. Mantenha os comportamentos de computador, celular e teclado.
- Sem CDN, sem fonte externa, sem script ou estilo inline: a Content-Security-Policy das duas páginas é restritiva e deve continuar assim.
- A sala usa WebGL. Todo efeito precisa ter versão parada: a lista funciona inteira sem WebGL, no celular fraco e com "reduzir movimento".
- O rodapé leva a assinatura M1L! | RTJ com o RTJ vivo (`img/marca/`). Não redesenhe as duas marcas.

## Regras de trabalho

- Responda em português do Brasil, sem travessões, e chame o dono de Rodrigo Jr.
- Altere só o que foi pedido. Publicar ou fazer merge no `main` depende de pedido dele.
- Toda função criada ou alterada precisa funcionar também no celular. Teste a versão mobile, não só a de computador.
- Ao criar ou alterar o site, explique como ele funciona.
- Ao terminar uma alteração, entregue a mensagem de commit em dois blocos rotulados: "Título" (até 50 caracteres) e "Descrição" (estendida, com exatamente o que foi feito).
- Entregue arquivos soltos, nunca em `.zip`.
- O repositório é público: não coloque senhas, chaves secretas nem dados pessoais em arquivos versionados.
