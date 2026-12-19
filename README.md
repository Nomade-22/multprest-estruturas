# Multprest Estruturas

Aplicação estática experimental, original, sem servidor e sem dependências externas. Abra o `index.html` ou utilize o GitHub Pages publicado a partir da branch `main`.

## Funcionalidades v0.1
- Tesouras (meia água, duas águas, arco circular aproximado por segmentos, múltiplas águas e plana), pórticos, vigas e pilares treliçados e convencionais.
- Visualização ortográfica interativa 3D de eixos; elevação e planta.
- Análise elástica linear 2D por rigidez matricial (treliça articulada ou pórtico Euler–Bernoulli), cargas informadas, reações, diagramas N/V/M e deslocamentos nodais.
- Catálogo de seções demonstrativas e perfis personalizados.
- Quantitativos teóricos e corte first-fit decreasing; orçamento editável com mão de obra e logística.
- Estimativas geométricas de fundações e pressão linear simplificada de sapata com dados geotécnicos fornecidos pelo usuário.
- Projetos locais, importação/exportação JSON, CSV, DXF e GLB de linhas, impressão via navegador.

## Validação e limites
**Não é software de dimensionamento estrutural liberado para obra.** A seção "Normas e validação" indica referências a implementar. Não são calculados coeficientes de vento, combinações normativas automáticas, resistência conforme normas, ligações, torção, segunda ordem, flambagem local/lateral, análise global 3D, armadura executiva ou capacidade geotécnica de estacas. Colunas auxiliares, terças e contraventamentos da tesoura são apenas geométricos. O motor não foi validado por profissional habilitado. Dez testes analíticos de referência verificam casos simples (viga biapoiada, engaste e treliça). Testes não equivalem à conformidade normativa. Valores comerciais e perfis iniciais são ilustrativos.

Os projetos são armazenados localmente no navegador; faça backup JSON. O código deste repositório é público; não grave dados privados de clientes no código.
