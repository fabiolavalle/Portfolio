# Portfólio · Fabíola Valle

Site estático do meu portfólio de Product Design. Não precisa de build: é só HTML, CSS e JavaScript.

## Estrutura

- `index.html`: o site inteiro (home, cases e chat)
- `404.html`: página de erro
- `assets/img/`: imagens em WebP
- `favicon.ico`, `favicon.png`, `apple-touch-icon.png`: ícones
- `og-image.png`: imagem que aparece ao compartilhar o link
- `vercel.json`: configuração da Vercel

## Rodar no computador

Abra a pasta num servidor local, por exemplo `npx serve .`, e acesse o endereço que aparecer.

## Publicar

Importe este repositório na Vercel. Cada atualização na branch principal vai para o ar sozinha.

## Pendências

- Trocar `SITE_URL` no `index.html` pelo endereço final, para a imagem de compartilhamento funcionar
- Adicionar o PDF do currículo em `assets/` e ligar os botões "Baixar currículo"
