# Com quem se parece? Segundo a Inteligência Artificial

Arquivos:
- `index.html`: página do gerente (escolher as fotos e enviar pelo WhatsApp)
- `previa.html`: prévia dos slides (só para ver)
- `img/`: as fotos

## Antes de subir (opcional, recomendado)
Abra `index.html` num editor de texto, procure `const WHATSAPP=''` e coloque o seu número
com DDI e DDD, só números. Ex.: `const WHATSAPP='5561999998888';`
Assim o botão já abre a conversa com você, e o gerente só aperta "enviar".

## Publicar no GitHub Pages
1. Crie um repositório novo no GitHub (pode ser público; o Pages gratuito exige público).
2. Clique em "Add file" > "Upload files" e arraste TODO o conteúdo desta pasta
   (index.html, previa.html e a pasta img). Clique em "Commit changes".
3. Vá em Settings > Pages. Em "Branch", escolha `main` e a pasta `/ (root)`. Salve.
4. Em 1 ou 2 minutos aparece o link, no formato
   `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`
   - Escolha: esse link
   - Prévia: o mesmo link + `previa.html`

## Como a resposta chega
O gerente toca nas fotos e aperta "Enviar escolhas pelo WhatsApp". O WhatsApp abre com o
texto pronto, com o nome de cada pessoa e o arquivo escolhido.

Atenção: repositório público deixa as fotos acessíveis a quem tiver o link.
