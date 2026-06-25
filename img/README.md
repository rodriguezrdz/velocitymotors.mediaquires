# Pasta de Imagens — Velocity Motors

## Como adicionar imagens reais dos veículos

O site carrega as imagens dinamicamente via JavaScript a partir do objeto `CATALOGO` 
no arquivo `js/script.js`. Para substituir os placeholders por fotos reais:

### 1. Nomes de arquivo recomendados

Salve suas imagens nesta pasta com os nomes:

| Veículo              | Card (800×500) | Detalhe (1200×700) |
|----------------------|----------------|--------------------|
| Lamborghini Huracán  | huracan-card.jpg | huracan-detalhe.jpg |
| Ferrari 488 GTB      | ferrari488-card.jpg | ferrari488-detalhe.jpg |
| Porsche 911 Turbo S  | porsche911-card.jpg | porsche911-detalhe.jpg |
| McLaren 720S         | mclaren720s-card.jpg | mclaren720s-detalhe.jpg |
| Audi R8              | audir8-card.jpg | audir8-detalhe.jpg |
| Mercedes AMG GT      | mercedesamg-card.jpg | mercedesamg-detalhe.jpg |

### 2. Atualizar o script.js

No arquivo `js/script.js`, dentro do objeto `CATALOGO`, atualize os campos
`imgCard` e `imgDetalhe` de cada veículo:

```javascript
huracan: {
  // ...
  imgCard:    'img/huracan-card.jpg',
  imgDetalhe: 'img/huracan-detalhe.jpg',
  // ...
},
```

### 3. Formatos recomendados

- **Formato**: JPG ou WebP
- **Card**: 800×500px (proporção 16:10)
- **Detalhe**: 1200×700px (proporção ~17:10 ou 16:9)
- **Qualidade**: 80–85% (bom equilíbrio entre qualidade e tamanho)

### 4. Imagens via URL (alternativa)

Você também pode usar URLs de imagens hospedadas externamente:

```javascript
imgCard: 'https://meusite.com/fotos/huracan.jpg',
```

---

Enquanto as imagens locais não estão disponíveis, o site usa placeholders 
coloridos do serviço placehold.co, que funcionam sem necessidade de internet local
(apenas conexão com a CDN).
