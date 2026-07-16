# Plataforma de Planejamento Físico — Cury (V44)

Pacote estático preparado para publicação e validação no Netlify.

## Arquivos

- `index.html`: aplicação completa em arquivo standalone, com CSS, JavaScript, imagens e recursos incorporados.
- `netlify.toml`: configuração de publicação e redirecionamento para a aplicação.
- `.nojekyll`: impede processamento Jekyll em hospedagens compatíveis.
- `nojekyll`: cópia sem ponto, mantida para compatibilidade com o padrão visual do repositório solicitado.

## Publicar pelo Netlify Drop

1. Acesse o Netlify.
2. Abra **Sites** e escolha **Add new site** → **Deploy manually**.
3. Arraste a pasta completa ou o arquivo ZIP deste pacote.
4. Aguarde a publicação e abra o endereço gerado.

## Publicar pelo GitHub

1. Envie todos os arquivos para a raiz do repositório.
2. No Netlify, escolha **Import an existing project**.
3. Conecte o repositório.
4. Defina:
   - Build command: deixe em branco.
   - Publish directory: `.`
5. Publique o site.

## Validação rápida

Depois de abrir o site, valide:

- tela inicial e login;
- seleção e cadastro de obra;
- macrofluxo;
- cronograma de medição;
- medição de campo;
- relatório de avanço;
- evolução de medição;
- exportação Excel e impressão;
- tema claro/escuro;
- responsividade em notebook, tablet e celular.

Este pacote não exige `npm install` ou comando de build, pois o `index.html` já está compilado.
