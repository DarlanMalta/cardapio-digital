# Guia do cardápio digital — Na Brasa

## Objetivo

Cardápio digital expositivo desenvolvido com Expo, React Native Web e TypeScript, com foco em celulares. A aplicação apresenta produtos e detalhes; pedidos, carrinho e pagamento não fazem parte do projeto.

Os dados são mantidos localmente. Fotos e informações devem ser revisadas com o cliente antes da publicação. A logo e eventuais materiais provisórios também dependem de validação.

## Estrutura e fluxo

- `src/data/products.ts`: categorias e produtos, incluindo nome, descrição, ingredientes, preço e imagem.
- `src/data/campaigns.ts`: configuração textual e produto selecionado para o destaque.
- `src/app/index.tsx`: monta a página e coordena a categoria ativa, a rolagem e o produto selecionado.
- `src/components/BrandHero.tsx`: apresentação inicial da marca.
- `src/components/navigation/CategoryNavigation.tsx`: navegação horizontal entre categorias.
- `src/components/menu/MenuSection.tsx`: cabeçalho de uma categoria e lista de produtos.
- `src/components/ProductCard.tsx`: apresentação resumida de cada produto.
- `src/components/menu/ProductDetailsModal.tsx`: detalhes do produto selecionado e navegação entre produtos.
- `src/components/menu/IngredientChip.tsx` e `PriceBadge.tsx`: peças reutilizáveis para ingredientes e preço.
- `src/components/promotional/FeaturedCampaign.tsx`: card de destaque.
- `src/components/TableInfoFooter.tsx`: área com link para o Instagram.
- `src/theme/`: cores, medidas, pontos de quebra e tipografia compartilhados.
- `src/utils/`: formatação de preço e numeração.

`index.tsx` lê os produtos e as categorias, passa os dados para as seções e recebe a seleção de um produto. O modal usa essa seleção para apresentar os detalhes. Bebidas não exibem a seção de ingredientes no modal.

## Atualizar o cardápio

Edite `src/data/products.ts`. Cada produto deve ter um `id` único e uma `category` correspondente ao identificador de uma categoria existente. Confira nome, descrição, ingredientes e preço com o cliente.

Para trocar uma foto, adicione o arquivo em `assets/images`, importe-o em `products.ts` e atribua-o ao campo `image` do produto. Os cards e o modal usam `cover`, portanto o enquadramento pode cortar parte da imagem: confira o resultado no celular antes de finalizar.

O destaque é configurado em `src/data/campaigns.ts`: `productId` escolhe o produto, `badge`, `description` e `ctaLabel` controlam os textos e `active` controla sua exibição. **A imagem do destaque é um PNG importado separadamente em `FeaturedCampaign.tsx`.** Ao mudar o produto destacado, confira também a imagem e os textos para que correspondam ao produto escolhido.

## Executar e validar

```powershell
npm install
npm run web
npm run typecheck
npm run export:web
```

`npm run web` abre a prévia local; `typecheck` verifica o TypeScript; `export:web` gera a versão estática na pasta `dist`. Confira visualmente navegação, detalhes, imagens e layout, inclusive em uma tela de 320 px.

## Publicação futura

Após validar os dados, as imagens e o layout com o cliente, a versão web poderá ser publicada em uma hospedagem estática, como Cloudflare Pages, conectada ao GitHub. Configure o build conforme a plataforma e valide a exportação antes de publicar. Depois da publicação, teste a URL em celulares e gere o QR Code para as mesas.

Com a integração configurada, atualizações seguem o fluxo: alterar e testar localmente, criar um commit, enviar ao GitHub e conferir a publicação. Confirme o domínio, o plano e as configurações de hospedagem no momento da implantação.
