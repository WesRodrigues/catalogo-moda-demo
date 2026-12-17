# Oliva — Catálogo virtual de moda feminina
Projeto demonstrativo, marca fictícia, seis fotografias ilustrativas geradas por IA. Site estático sem banco de dados, checkout real ou armazenamento de dados de clientes.

## Publicação
Cloudflare Workers: vincule este repositório, branch main, use npx wrangler deploy (configuração wrangler.jsonc incluída).
Cloudflare Pages: framework None, build vazio ou exit 0, diretório de saída ".".

## Personalização
Edite o array PRODUCTS em index.html para alterar produtos, imagens, preços, tamanhos, categorias, códigos e descrições. Configure CONFIG.whatsapp com o DDI, DDD e número comercial em dígitos. A demonstração não utiliza número comercial: permite escolher o destinatário no WhatsApp. Alterações podem ser integradas a Google Sheets futuramente, mas este protótipo usa os dados locais do código.

A sacola funciona na sessão atual, permite alterar quantidades, retirar peças e gerar uma mensagem com o subtotal. Não processa pagamentos nem confirma estoque. O cliente confirma disponibilidade, entrega e pagamento na conversa.
