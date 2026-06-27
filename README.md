# Obras Patrísticas (Completas)

## Visão Geral

Este repositório contém uma coleção de 4.307 obras patrísticas ou textos cristãos antigos em português, organizada em um arquivo JSON único `dados.json`.

Os registros incluem comentários, cartas, sermões e tratados de autores cristãos primitivos, estruturados para leitura, pesquisa e integração em aplicações ou bases de estudo histórico-teológico.

## Estrutura do Dataset

Cada item em `dados.json` possui:

- `id`: identificador numérico único.
- `referencia`: título da obra ou seção em português.
- `texto_pt`: conteúdo textual completo, muitas vezes com marcação HTML básica preservada.

### Observação sobre o campo `texto_pt`

- O texto pode incluir tags HTML simples como `<br/>`, scripts ou marcação de realce extraída da fonte original.
- Isso permite renderização direta em páginas web ou limpeza para uso em texto puro.

## Fonte Original

Os dados foram extraídos a partir do portal:

- [historicalchristian.faith](https://historicalchristian.faith)

A tradução para o português e o processamento dos textos foram realizados no contexto do Projeto Papiros da Verdade.

## Exemplo de uso

### Python

```python
import json
with open('patristicas/dados.json', 'r', encoding='utf-8') as f:
    obras = json.load(f)

# Encontrar uma obra por título
titulo = 'Comentário Sobre Romanos - Capítulo 12'
obra = next((item for item in obras if item['referencia'] == titulo), None)
print(obra['texto_pt'][:400])
```

### JavaScript / Node.js

```js
import fs from 'fs';
const obras = JSON.parse(fs.readFileSync('patristicas/dados.json', 'utf-8'));
const titulo = 'Comentário Sobre Romanos - Capítulo 12';
const obra = obras.find(item => item.referencia === titulo);
console.log(obra.texto_pt.slice(0, 400));
```

## Boas práticas

- Se for exibir `texto_pt` em um navegador, faça uma sanitização adequada do HTML.
- Para uso em análise textual, converta as quebras de linha HTML em texto normal.
- Verifique as referências antes de usar como parte de estudos formais.

## Contribuições

Correções de tradução, melhorias de formatação e refinamento de títulos são bem-vindas. Abra uma issue ou envie um Pull Request se quiser colaborar.

## Licença

Consulte os termos da fonte original e do repositório principal antes de redistribuir ou publicar o conteúdo.
