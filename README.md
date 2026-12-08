# Product Brand in Sale (uso na SoHome)

Módulo de terceiros, da **Cybrosys** (versão `18.0.1.0.0`, licença AGPL-3), trazido sem alterações em um único commit. O `README.rst` deste repositório é o original do fornecedor; este arquivo explica por que o módulo existe na SoHome.

## O que ele faz

- Cria o modelo **`product.brand`** (Marca): nome, imagem, produtos da marca (`member_ids`) e a contagem de produtos.
- Acrescenta o campo **`brand_id`** (Marca) em `product.template`, no formulário e na busca de produtos.
- Acrescenta `brand_id` ao relatório de vendas (`sale.report`), para filtrar e agrupar vendas por marca.
- Menu: **Product Brands**, dentro do catálogo de produtos de Vendas (`sale.product_menu_catalog`).

Depende de `sale_management`.

## Por que a SoHome precisa dele

A marca de produto é a chave que outros módulos da SoHome usam. Os dois abaixo têm `product_brand_sale` no `depends` e não instalam sem ele:

- **`contratos_comerciais`**: a linha do contrato mostra a marca do produto (`product_brand_id`, relacionado a `product_id.product_tmpl_id.brand_id`).
- **`calculadora_sohome`**: a tabela de preço da calculadora é por marca (`calculadora.price.table.brand_id`, obrigatório), e a marca aparece nas respostas da calculadora.

Por isso, desinstalar este módulo arrasta os dois junto.

## Permissões

O `ir.model.access.csv` dá leitura, escrita, criação e exclusão de `product.brand` **sem grupo**, ou seja, para qualquer usuário. Não há regra de registro.

## Branches e deploy

O repositório está na organização GitHub `gruposohome` (desde 03/12/2026). A imagem do Odoo é montada pelo `docker-odoo` (GitLab `gitlab.gruposohome.com`, projeto `sohome/odoo-sohome`), cujo `clone-addons.sh` clona a branch `dev` para o teste (8071) e a `main` para a produção (8070). Mudança aqui só chega ao Odoo no próximo build/deploy de lá.

## Manutenção

Por ser código de fornecedor, evite editar o módulo: personalizações da SoHome ficam nos módulos que dependem dele. Se for preciso atualizar para uma versão nova da Cybrosys, confira antes se `product.brand` e `brand_id` continuam com o mesmo nome, porque `contratos_comerciais` e `calculadora_sohome` dependem deles.
