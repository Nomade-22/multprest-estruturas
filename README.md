# Multprest Estruturas

Aplicação estática experimental, original, sem servidor e sem dependências externas. Abra o `index.html` ou utilize o [GitHub Pages](https://nomade-22.github.io/multprest-estruturas/).

## Funcionalidades v0.2
- Tesouras (meia água, duas águas, arco circular aproximado por segmentos, múltiplas águas e plana), pórticos, vigas e pilares treliçados e convencionais.
- Visualização ortográfica interativa 3D de eixos; elevação e planta.
- Análise elástica linear 2D por rigidez matricial (treliça articulada ou pórtico Euler–Bernoulli), reações, diagramas N/V/M e deslocamentos nodais.
- Biblioteca de 2.426 seções de referência, selecionadas por família, dimensão e espessura, incluindo U simples, U enrijecido, cantoneiras iguais/desiguais, tubos, W, I/H, Z, cartola, barras e perfis legados. Seções personalizadas. Propriedades brutas, idealizadas, não equivalentes a catálogo certificado de fabricante.
- Cargas permanentes, sobrecarga manual ou referência condicionada para cobertura inclinada de manutenção, cargas solares por área ou número/peso de painéis; vento com V0 informado, terreno I–V, classe A/B/C, altura, S1, S2 estimado, S3 e coeficientes informados. Ações uniformizadas no modelo plano.
- Quantitativos teóricos e corte first-fit decreasing; orçamento editável com mão de obra e logística.
- Estimativas geométricas de fundações e pressão linear simplificada de sapata com dados geotécnicos fornecidos pelo usuário.
- Projetos locais, importação/exportação JSON, CSV, DXF e GLB de linhas, impressão via navegador.

## Validação e limites
**Não é software de dimensionamento estrutural liberado para obra.** Os cálculos de cargas não abrangem todas as disposições das normas: não há mapa automático de isopletas, determinação automática de coeficientes de pressão, zonas locais, análise espacial ou combinações normativas automáticas. Não calcula seção efetiva, resistência normativa, ligações, torção, segunda ordem, flambagem local/lateral, armadura executiva ou capacidade geotécnica de estacas. Colunas auxiliares, terças e contraventamentos da tesoura são apenas geométricos. Perfis têm dimensões nominais e cantos idealizados; confirme características e disponibilidade com fabricante. O motor não foi validado por profissional habilitado. Dez testes analíticos de referência verificam casos simples; testes adicionais de consistência de cargas e equilíbrio foram realizados durante o desenvolvimento. Testes não equivalem à conformidade normativa.

Os projetos são armazenados localmente no navegador; faça backup JSON. O código deste repositório é público; não grave dados privados de clientes no código.
