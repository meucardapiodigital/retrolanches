# Retrô Lanches · no padrão Top Lanche (17/12/2026)

Feito a partir do Top Lanche **que está no ar** (GitHub `meucardapiodigital/toplanche`, 15/12/2026, com mapa de entrega e carteira dos motoboys), seguindo o `MODELO - como criar um projeto novo.md`. A versão antiga (05/12) continua em `..\retrolanches\`, sem mudança.

Mesmo funcionamento do Top Lanche; muda só a identidade e os dados:
- **Visual Retrô:** creme, vermelho, amarelo e preto da tampinha. Letreiro em Lobster, preços em Anton, faixa quadriculada no lugar das listras, logo com raios de sol, fotos girando dentro de "tampinhas". Abertura: tampinha rolando, comidas chegando e a Kombi passando. A Kombi atravessa a tela ao adicionar item e ao enviar o pedido. Estrelinhas no toque.
- **Cardápio do Anota Aí (05/12):** 9 artesanais, 10 sanduíches, 12 combos, 3 pizzas, 3 hot dogs, 4 batatas, 16 bebidas e 7 sobremesas, com os mesmos preços. Adicionais pagos (turbinar, adicionais do sanduíche, bebida) viraram "Adicional"; sabores da pizza viraram escolha de até 2 (meio a meio). Combos 3 e 4: escolha separada para a 1ª e a 2ª pizza.
- **51 bairros** com as taxas do Anota. O mapa de entrega (`area.js`) chega **desligado**: liga em Dados da loja › Área de entrega e taxas, quando o dono passar a área.
- **Plaquinha da mesa** redesenhada com a cara do Retrô.

`LOJA_ID = "retrolanches"` · **Online** desde 17/12/2026 (`MODO_DEMO = false`): pedidos no Firebase `meucardapiodigital-ce935`, em `lojas/retrolanches` (`admins: ["retrolanche@gmail.com"]`). A senha do login é do Lucas.

## Publicar
Repositório `meucardapiodigital/retrolanches` (o mesmo nome do antigo): enviar tudo desta pasta, inclusive `img\` e `lib\leaflet\`. Cardápio: https://meucardapiodigital.github.io/retrolanches/ · Painel: …/painel.html

## Confirmar com o dono
- **Instagram:** não achei. Preencher `INSTA` no fim do `index.html` (o ícone só aparece quando tiver).
- **Ponto da loja no mapa:** aproximado (Cidade Nova). Arrastar o 🍔 no painel antes de ligar o mapa.
- Horário "Ter a dom, 18h às 23h", taxa de cartão zerada e chave Pix (Dados da loja).
- **Fotos** ainda vêm do servidor do Anota. Se ele sair do Anota, subir as fotos pelo Editar cardápio. Hot Dog de Isca de Carne sem foto (mostra a logo).

## Loja real
Publicado em 17/12/2026 no GitHub `meucardapiodigital/retrolanches` (Pages em `main` / root). Falta cadastrar no CRM. Excluir pedido continua liberado só para toplanche e vickburger.

## Testado aqui (17/12)
Pedido delivery: Pizza Especial ½ Bacon + ½ Atum com Coca lata, Nostalgia com bacon, picolé de açaí, Núcleo 9 = R$ 118,00. Chegou no painel com os detalhes certos. Plaquinha da mesa gerada. As fotos do Anota e as letras do Google não carregam no meu ambiente, então o visual final precisa ser conferido no seu navegador.
